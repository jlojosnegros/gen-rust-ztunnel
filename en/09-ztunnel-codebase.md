# Module 09: Guided Tour of the ztunnel Codebase

[← Previous: ztunnel Development](./08-ztunnel-development.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Capstone →](./10-capstone.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Navigate** the directory and module structure of ztunnel
2. **Identify** entry points and execution flow
3. **Understand** core modules: proxy, state, xds, identity
4. **Trace** a request end-to-end through the code
5. **Recognize** idiomatic Rust patterns in ztunnel
6. **Read** and understand PRs and project issues

**Estimated duration**: 8-10 hours

**Prerequisite**: Modules 01-08

---

## 1. Directory Map

### 1.1 General Structure

```
ztunnel/
├── src/                    # Main source code
│   ├── main.rs            # Binary entry point
│   ├── lib.rs             # Library entry point
│   ├── app.rs             # Application setup
│   │
│   ├── proxy/             # Core proxying
│   │   ├── inbound.rs     # Inbound proxy (HBONE termination)
│   │   ├── outbound.rs    # Outbound proxy (HBONE origination)
│   │   ├── connection_manager.rs  # Connection lifecycle
│   │   ├── h2/            # HTTP/2 handling
│   │   └── ...
│   │
│   ├── state/             # State management
│   │   ├── workload.rs    # Workload definitions
│   │   ├── service.rs     # Service definitions
│   │   └── policy.rs      # Authorization policies
│   │
│   ├── xds/               # XDS client (Istiod communication)
│   │   ├── client.rs      # ADS client
│   │   └── types.rs       # Type conversions
│   │
│   ├── identity/          # Certificate management
│   ├── dns/               # DNS proxy
│   ├── rbac.rs            # RBAC enforcement
│   ├── telemetry.rs       # Logging setup
│   ├── metrics/           # Prometheus metrics
│   └── ...
│
├── proto/                 # Protocol Buffer definitions
├── tests/                 # Integration tests
├── benches/               # Benchmarks
├── examples/              # Example configs
└── scripts/               # Development scripts
```

**Source**: [ztunnel repository](https://github.com/istio/ztunnel/tree/master)

### 1.2 Key Files

| File           | Purpose            | LOC\*  |
| -------------- | ------------------ | ------ |
| `src/main.rs`  | Binary entry point | ~100   |
| `src/app.rs`   | Application setup  | ~600   |
| `src/proxy.rs` | Main proxy module  | ~700   |
| `src/state.rs` | State management   | ~1,800 |
| `src/xds.rs`   | XDS integration    | ~600   |
| `src/rbac.rs`  | RBAC logic         | ~900   |

\*Approximate lines of code

---

## 2. Entry Points

### 2.1 main.rs → app.rs

```rust,ignore
// src/main.rs
fn main() -> Result<(), ApplicationError> {
    // Parse args
    let cli = cli::Args::parse();

    // Run application
    app::run(cli.config)?;

    Ok(())
}
```

```rust,ignore
// src/app.rs (simplified)
pub fn run(config: Config) -> Result<()> {
    // 1. Setup telemetry
    telemetry::setup_logging();

    // 2. Create admin runtime (single-threaded)
    let admin_runtime = tokio::runtime::Builder::new_current_thread()
        .enable_all()
        .build()?;

    // 3. Create worker runtime (multi-threaded)
    let worker_runtime = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(config.num_worker_threads)
        .enable_all()
        .build()?;

    // 4. Spawn admin servers on admin runtime
    admin_runtime.spawn(admin_server());
    admin_runtime.spawn(metrics_server());

    // 5. Spawn proxy on worker runtime
    worker_runtime.block_on(async {
        let proxy = Proxy::new(config).await?;
        proxy.run().await
    })
}
```

**Flow**:

```
main.rs
  ↓ parse args
app.rs::run()
  ↓ setup logging
  ↓ create runtimes (admin + worker)
  ↓ spawn servers
Proxy::run()
  ↓ listen on ports
  ↓ accept connections
  ↓ route to inbound/outbound
```

---

## 3. Proxy Module

### 3.1 proxy.rs

```rust,ignore
// src/proxy.rs
pub struct Proxy {
    state: ProxyState,           // Workloads, services, policies
    cert_manager: SecretManager,  // Certificates
    config: Config,
}

impl Proxy {
    pub async fn run(&self) -> Result<()> {
        // Listeners
        let inbound = self.start_inbound().await?;
        let outbound = self.start_outbound().await?;
        let socks5 = self.start_socks5().await?;

        // Wait for shutdown
        tokio::select! {
            _ = inbound => {},
            _ = outbound => {},
            _ = socks5 => {},
        }

        Ok(())
    }
}
```

**Responsibilities**:

- Manage listeners (15001, 15006, 15008)
- Route connections to handlers
- Coordinate state and certificates

### 3.2 proxy/inbound.rs

```rust,ignore
// Inbound handler (simplified)
pub async fn handle_inbound(
    stream: TcpStream,
    source_addr: SocketAddr,
    state: Arc<ProxyState>,
) -> Result<()> {
    // 1. Determine if HBONE or plaintext
    if is_hbone(&stream) {
        // HBONE: HTTP/2 CONNECT
        let upgraded = upgrade_to_h2(stream).await?;

        // 2. Extract client identity (mTLS)
        let client_identity = extract_identity(&upgraded)?;

        // 3. RBAC check
        authorize(&client_identity, &destination)?;

        // 4. Connect to local workload
        let workload_stream = TcpStream::connect(destination).await?;

        // 5. Bidirectional copy
        tokio::io::copy_bidirectional(&mut upgraded, &mut workload_stream).await?;
    } else {
        // Plaintext passthrough
        forward_plaintext(stream).await?;
    }

    Ok(())
}
```

**File**: [ztunnel/src/proxy/inbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/inbound.rs)

### 3.3 proxy/outbound.rs

```rust,ignore
// Outbound handler (simplified)
pub async fn handle_outbound(
    mut stream: TcpStream,
    destination: SocketAddr,
    state: Arc<ProxyState>,
) -> Result<()> {
    // 1. Lookup destination in state
    let upstream = state.fetch_upstream(&destination).await?;

    // 2. Determine if needs HBONE
    if upstream.needs_hbone() {
        // 3. Get certificate for source workload
        let cert = cert_manager.fetch_certificate(&source_identity).await?;

        // 4. Originate HBONE connection
        let hbone_stream = connect_hbone(
            &upstream.address,
            cert,
            &upstream.identity,
        ).await?;

        // 5. Bidirectional copy
        tokio::io::copy_bidirectional(&mut stream, &mut hbone_stream).await?;
    } else {
        // Plaintext passthrough
        let mut target = TcpStream::connect(&upstream.address).await?;
        tokio::io::copy_bidirectional(&mut stream, &mut target).await?;
    }

    Ok(())
}
```

**File**: [ztunnel/src/proxy/outbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/outbound.rs)

---

## 4. State Module

### 4.1 state.rs

```rust,ignore
// ProxyState manages workloads, services and policies
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,
    services: Arc<RwLock<ServiceStore>>,
    policies: Arc<RwLock<PolicyStore>>,
}

impl ProxyState {
    pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
        // 1. Search service by VIP
        let services = self.services.read().await;
        if let Some(service) = services.get_by_vip(addr.ip()) {
            // 2. Select endpoint
            let endpoint = service.pick_endpoint()?;

            // 3. Lookup workload for endpoint
            drop(services);
            let workloads = self.workloads.read().await;
            let workload = workloads.find_address(&endpoint.address)?;

            return Some(Upstream {
                workload: workload.clone(),
                port: addr.port(),
                ...
            });
        }

        // Fallback: direct lookup by IP
        let workloads = self.workloads.read().await;
        workloads.find_address(addr).map(|wl| Upstream {
            workload: wl.clone(),
            ...
        })
    }
}
```

**Characteristics**:

- `Arc<RwLock<>>` for concurrent reading, exclusive writing
- Populated by XDS updates
- Optimized query path (frequent reads)

**File**: [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

### 4.2 state/workload.rs

```rust,ignore
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct Workload {
    pub uid: String,
    pub name: String,
    pub namespace: String,
    pub addresses: Vec<IpAddr>,
    pub identity: Identity,  // SPIFFE identity
    pub protocol: Protocol,
    // ...
}

pub struct WorkloadStore {
    by_uid: HashMap<String, Arc<Workload>>,
    by_addr: HashMap<NetworkAddress, Arc<Workload>>,
}

impl WorkloadStore {
    pub fn insert(&mut self, workload: Workload) {
        let wl = Arc::new(workload);

        self.by_uid.insert(wl.uid.clone(), wl.clone());

        for addr in &wl.addresses {
            self.by_addr.insert((*addr).into(), wl.clone());
        }
    }

    pub fn find_address(&self, addr: &NetworkAddress) -> Option<&Arc<Workload>> {
        self.by_addr.get(addr)
    }
}
```

**Pattern**: Multiple indices (by UID, by address) for efficient lookup.

---

## 5. XDS Module

### 5.1 xds/client.rs

```rust,ignore
pub struct AdsClient {
    client: AggregatedDiscoveryServiceClient<Channel>,
    state: Arc<ProxyState>,
}

impl AdsClient {
    pub async fn run(mut self) -> Result<()> {
        // 1. Subscribe to resource types
        let request_stream = self.build_requests();

        // 2. Start bidirectional stream
        let mut response_stream = self.client
            .delta_aggregated_resources(request_stream)
            .await?
            .into_inner();

        // 3. Process responses
        while let Some(response) = response_stream.next().await {
            let response = response?;

            for resource in response.resources {
                match resource.type_url.as_str() {
                    WORKLOAD_TYPE => self.handle_workload(resource)?,
                    SERVICE_TYPE => self.handle_service(resource)?,
                    AUTHZ_TYPE => self.handle_authz(resource)?,
                    _ => warn!("Unknown type: {}", resource.type_url),
                }
            }
        }

        Ok(())
    }

    fn handle_workload(&mut self, resource: Resource) -> Result<()> {
        let workload: Workload = decode_protobuf(&resource.value)?;

        // Update state
        let mut workloads = self.state.workloads.write().await;
        workloads.insert(workload);

        Ok(())
    }
}
```

**XDS flow**:

```
Istiod (XDS server)
     ↓ gRPC stream
AdsClient
     ↓ parse proto
     ↓ update ProxyState
ProxyState (workloads/services updated)
```

**File**: [ztunnel/src/xds/client.rs](https://github.com/istio/ztunnel/blob/master/src/xds/client.rs)

---

## 6. End-to-End Flow: Outbound Request

### 6.1 Sequence Diagram

```
App                  ztunnel (local)           ztunnel (remote)          Server
 │                        │                          │                      │
 │─TCP connect(VIP:80)───>│                          │                      │
 │                        │                          │                      │
 │                   [Redirect via                   │                      │
 │                    iptables → 15001]              │                      │
 │                        │                          │                      │
 │                   [outbound.rs::                  │                      │
 │                    handle_outbound]               │                      │
 │                        │                          │                      │
 │                   [state.fetch_upstream(VIP)]     │                      │
 │                        │                          │                      │
 │                   [Lookup: VIP → Service          │                      │
 │                    → Endpoint → Workload]         │                      │
 │                        │                          │                      │
 │                   [identity::fetch_certificate]   │                      │
 │                        │                          │                      │
 │                   [connect_hbone(remote:15008)]   │                      │
 │                        │───HTTP/2 CONNECT (mTLS)─>│                      │
 │                        │                          │                      │
 │                        │                     [inbound.rs::               │
 │                        │                      handle_inbound]            │
 │                        │                          │                      │
 │                        │                     [Validate cert]             │
 │                        │                          │                      │
 │                        │                     [RBAC check]                │
 │                        │                          │                      │
 │                        │                          │──TCP connect──────>  │
 │                        │                          │                      │
 │<───────────────────────┼──────────────────────────┼──────────────────────│
 │                        │      Data flow over HBONE tunnel                │
 │────────────────────────┼──────────────────────────┼─────────────────────>│
```

### 6.2 Code Trace

1. **App makes TCP connect**: `connect(10.96.0.1:80)` (Service ClusterIP)

2. **iptables redirect**: `REDIRECT → 127.0.0.1:15001`

3. **outbound.rs receives** (`src/proxy/outbound.rs:150`):

   ```rust,ignore
   async fn handle_outbound(stream: TcpStream, orig_dst: SocketAddr) {
       // orig_dst = 10.96.0.1:80
   }
   ```

4. **Lookup in state** (`src/state.rs:200`):

   ```rust,ignore
   let upstream = self.state.fetch_upstream(&orig_dst).await?;
   // upstream.workload.identity = spiffe://cluster.local/ns/default/sa/backend
   // upstream.workload.address = 10.244.0.5
   ```

5. **Fetch certificate** (`src/identity.rs:100`):

   ```rust,ignore
   let cert = self.cert_manager
       .fetch_certificate(&source_workload.identity)
       .await?;
   ```

6. **Originate HBONE** (`src/proxy/h2/client.rs:50`):

   ```rust,ignore
   let mut hbone_conn = connect_hbone(
       "10.244.0.5:15008",  // Remote ztunnel
       cert,
       &upstream.workload.identity,
   ).await?;
   ```

7. **Remote ztunnel receives** (`src/proxy/inbound.rs:100`):

   ```rust,ignore
   async fn handle_hbone_connect(req: Request) {
       // Validate client cert
       // RBAC check
       // Connect to 10.244.0.5:80 (real server)
   }
   ```

8. **Bidirectional copy**:
   ```rust,ignore
   tokio::io::copy_bidirectional(&mut app_stream, &mut hbone_stream).await?;
   ```

---

## 7. Idiomatic Patterns in ztunnel

### 7.1 Arc for Shared State

```rust,ignore
// Shared state between tasks
pub struct Proxy {
    state: Arc<ProxyState>,  // Cloning Arc is cheap
    cert_manager: Arc<SecretManager>,
}

// In each connection handler
tokio::spawn(async move {
    let state = proxy.state.clone();  // Increments ref count
    handle_connection(state).await;
});
```

### 7.2 RwLock for Read-Heavy

```rust,ignore
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // Frequent reads
}

// Concurrent reads
let workloads = self.workloads.read().await;
let wl = workloads.find_address(&addr);

// Exclusive writes (rare, only on XDS updates)
let mut workloads = self.workloads.write().await;
workloads.insert(new_workload);
```

### 7.3 thiserror for Custom Errors

```rust,ignore
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ProxyError {
    #[error("Workload not found: {0}")]
    WorkloadNotFound(String),

    #[error("RBAC denied: {source} → {dest}")]
    RbacDenied { source: String, dest: String },

    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
}
```

### 7.4 Instrumentation with tracing

```rust,ignore
use tracing::{info, debug, instrument};

#[instrument(skip(stream))]
async fn handle_connection(
    stream: TcpStream,
    addr: SocketAddr,
) -> Result<()> {
    info!(peer = %addr, "New connection");

    debug!("Processing connection");

    // All logs will include addr automatically
}
```

---

## 8. Reading PRs and Issues

### 8.1 Anatomy of a PR

**Example**: [PR #1234 - Add support for dual-stack](https://github.com/istio/ztunnel/pull/1234)

1. **Title**: Descriptive and concise
2. **Description**: What changes and why
3. **Commits**: Logical and well-named
4. **Tests**: New tests for new functionality
5. **CI checks**: All must pass (presubmit, tests, lint)

### 8.2 Code Areas by PR Type

| PR Type       | Common Files                       |
| ------------- | ---------------------------------- |
| New feature   | `src/proxy/`, `src/state/`, tests  |
| Bug fix       | Specific file + test               |
| Performance   | Benchmark, specific code           |
| Observability | `src/telemetry.rs`, `src/metrics/` |
| Dependencies  | `Cargo.toml`, `Cargo.lock`         |

### 8.3 Good First Issues

Search at: [github.com/istio/ztunnel/issues?q=label:"good+first+issue"](https://github.com/istio/ztunnel/issues?q=label:"good+first+issue")

**Common types**:

- Add tests
- Improve documentation
- Add new metrics
- Small refactors

---

## Practical Exercise

### Trace a Workload Update

1. **Set breakpoint** in `xds/client.rs::handle_workload`

2. **Trigger XDS update** (add workload via XDS)

3. **Observe flow**:
   - XDS response received
   - Protobuf deserialized
   - ProxyState.workloads updated
   - Indices rebuilt

4. **Verify** that outbound uses new workload

---

## Self-Assessment

- [ ] Navigate directory structure
- [ ] Identify entry points (main → app → proxy)
- [ ] Understand core modules (proxy, state, xds)
- [ ] Trace request end-to-end
- [ ] Recognize patterns (Arc, RwLock, thiserror)
- [ ] Read and understand PRs

---

## Cited Sources

1. **ztunnel Repository**. [github.com/istio/ztunnel](https://github.com/istio/ztunnel)
2. **ztunnel/src/proxy**. [github.com/istio/ztunnel/tree/master/src/proxy](https://github.com/istio/ztunnel/tree/master/src/proxy)
3. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)
4. **ztunnel/src/xds**. [github.com/istio/ztunnel/tree/master/src/xds](https://github.com/istio/ztunnel/tree/master/src/xds)

---

[← Previous: ztunnel Development](./08-ztunnel-development.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Capstone →](./10-capstone.md)
