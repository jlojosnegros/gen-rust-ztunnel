# Module 07: ztunnel and Istio Ambient Architecture

[← Previous: Performance & Security](./06-performance-security.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Development →](./08-ztunnel-development.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Understand** what Istio Ambient Mesh solves and its general architecture
2. **Explain** the role of ztunnel as Layer 4 node proxy
3. **Describe** HBONE and how tunneling works
4. **Map** traffic flows through ztunnel
5. **Understand** the threading model and admin/worker separation
6. **Identify** integration points with Istiod, waypoints and CNI

**Estimated duration**: 4-6 hours

**Prerequisite**: Networking knowledge (TCP/IP, TLS, HTTP/2), Modules 01-03

---

## 1. Istio Ambient Mesh: Context and Motivation

### 1.1 Service Mesh: The Problem

In microservices architectures, you need:

- **mTLS** between services
- **Observability**: metrics, logs, distributed tracing
- **Traffic control**: routing, retries, timeouts
- **Security policies**: RBAC, authentication/authorization

**Traditional Istio solution** (sidecar model):

- Each pod has an Envoy proxy injected as sidecar
- The sidecar intercepts ALL pod traffic

**Source**: [Istio Sidecar Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)

### 1.2 Sidecar Model Limitations

```mermaid
graph LR
    A[App Container] --> B[Envoy Sidecar]
    B --> C[Network]
    C --> D[Envoy Sidecar]
    D --> E[App Container]
```

**Problems**:

1. **Resource overhead**: each pod +50-200MB (Envoy + config)
2. **Operational complexity**: updating sidecars requires pod restarts
3. **Security**: sidecar shares network namespace with app (pod-level privilege escalation)
4. **Slow bootstrap**: Envoy takes ~5-10s to start

**Source**: [Introducing Ambient Mesh - Istio Blog](https://istio.io/latest/blog/2022/introducing-ambient-mesh/)

### 1.3 Ambient Mesh: An Alternative Architecture

Ambient separates functionality into **two layers**:

```mermaid
graph TB
    subgraph "Data Plane"
        App1[App Pod] -.-> ztunnel1[ztunnel<br/>Layer 4]
        App2[App Pod] -.-> ztunnel2[ztunnel<br/>Layer 4]
        ztunnel1 --> Waypoint[Waypoint Proxy<br/>Layer 7<br/>Optional]
        ztunnel2 --> Waypoint
    end
    subgraph "Control Plane"
        Istiod[Istiod<br/>XDS Server]
    end
    ztunnel1 -.XDS.-> Istiod
    ztunnel2 -.XDS.-> Istiod
    Waypoint -.XDS.-> Istiod
```

**Layer 4 (ztunnel)**:

- **One ztunnel per node** (DaemonSet in Kubernetes)
- Handles: mTLS, basic telemetry (L4), simple RBAC
- **No HTTP termination**: only TCP tunneling

**Layer 7 (Waypoint - optional)**:

- Envoy proxy deployed separately
- Handles: HTTP routing, retries, fault injection, complex L7 policies
- **Only when L7 functionality is needed**

**Benefits**:

- ✅ Less overhead (ztunnel shared by all node pods)
- ✅ Upgrades without app restarts
- ✅ Better security isolation
- ✅ Fast boot

**Source**: [Istio Ambient Mesh Overview](https://istio.io/latest/docs/ambient/overview/)

---

## 2. Role of ztunnel: Layer 4 Node Proxy

### 2.1 What is ztunnel?

**ztunnel** = "**Z**ero **Tunnel**" (zero-trust tunnel proxy)

**Characteristics**:

- Implemented in **Rust** (performance + security)
- **Layer 4 only**: doesn't parse HTTP
- **Per-node**: one DaemonSet in Kubernetes
- **HBONE**: tunneling over HTTP/2 CONNECT

**Limited scope** (by design):

- ❌ Does NOT terminate user HTTP
- ❌ NOT extensible (no WASM, Lua, ext_authz)
- ✅ ONLY the minimum for Ambient L4

**Source**: [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md#feature-scope)

### 2.2 ztunnel Responsibilities

1. **mTLS Tunnel (HBONE)**:
   - Originate outbound HBONE connections
   - Terminate inbound HBONE connections

2. **Workload Identity**:
   - Obtain certificates from Istio CA (via CSR)
   - Validate SPIFFE identities in connections

3. **L4 Telemetry**:
   - Prometheus metrics: connections, bytes, duration
   - Structured access logs

4. **Basic RBAC**:
   - Apply L4 authorization policies
   - Allow/deny based on SPIFFE identities

5. **Traffic Redirection**:
   - Integration with iptables/eBPF (via CNI)
   - Transparent pod traffic capture

**Source**: [ztunnel ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)

---

## 3. HBONE: HTTP-Based Overlay Network Encapsulation

### 3.1 What is HBONE?

**HBONE** encapsulates TCP over HTTP/2 CONNECT with mTLS.

```
┌─────────────┐              ┌─────────────┐
│   Client    │              │   Server    │
│ (App Pod)   │              │ (App Pod)   │
└──────┬──────┘              └──────┬──────┘
       │ TCP                        │ TCP
┌──────▼──────────┐          ┌──────▼──────────┐
│ ztunnel (Node A)│          │ ztunnel (Node B)│
│  15001 (out)    │─────────▶│  15008 (in)     │
└─────────────────┘   HBONE  └─────────────────┘
                      mTLS
                      HTTP/2
```

**Complete flow**:

1. App on Node A makes TCP connect to `Service IP:Port`
2. iptables redirects to local ztunnel (port 15001)
3. ztunnel A:
   - Queries XDS: destination identity
   - Opens HTTP/2 CONNECT to ztunnel B:15008
   - mTLS tunnel with workload identity
4. ztunnel B:
   - Validates client certificate
   - Verifies RBAC
   - Forwards TCP to real app

### 3.2 HBONE Format

**HTTP/2 CONNECT request**:

```http
CONNECT 10.0.0.5:80 HTTP/2
Host: 10.0.0.5:80
Baggage: workload-name=server-v1, namespace=default
```

**Additional headers** (baggage):

- `workload-name`: destination workload name
- `namespace`: destination namespace
- `source-ip`: client IP (to preserve source)

**Why HTTP/2**:

- Multiplexing: multiple TCP streams over one connection
- Integrated TLS (mTLS)
- Widely supported (firewalls, load balancers)

**Source**: [HBONE Protocol - Istio Design Doc](https://docs.google.com/document/d/1LCZNScjXOGmRPSBPrkY_SRVDXL7EUZXnb5UcplSNyBc) (requires access to Istio public Google Doc)

---

## 4. ztunnel Threading Model

### 4.1 Two Separate Tokio Runtimes

```
┌────────────────────────────────────────┐
│          ztunnel Process               │
├────────────────────────────────────────┤
│  Main Thread (Admin)                   │
│  ┌──────────────────┐                  │
│  │ Single-threaded  │                  │
│  │ Tokio runtime    │                  │
│  │                  │                  │
│  │ • XDS client     │                  │
│  │ • Admin API      │                  │
│  │ • Metrics        │                  │
│  │ • Readiness      │                  │
│  └──────────────────┘                  │
├────────────────────────────────────────┤
│  Worker Threads (Data Plane)           │
│  ┌──────────────────┐                  │
│  │ Multi-threaded   │                  │
│  │ Tokio runtime    │                  │
│  │ (default: 2)     │                  │
│  │                  │                  │
│  │ • Inbound proxy  │                  │
│  │ • Outbound proxy │                  │
│  │ • DNS proxy      │                  │
│  └──────────────────┘                  │
└────────────────────────────────────────┘
```

**Reason for separation**:

- **Isolation**: admin problems don't affect data plane
- **Performance**: worker threads dedicated 100% to user traffic
- **Debugging**: metrics/admin always available even under load

**Code** (`src/app.rs`):

```rust,ignore
// Admin runtime (single-threaded)
let admin_runtime = tokio::runtime::Builder::new_current_thread()
    .enable_all()
    .build()?;

// Worker runtime (multi-threaded)
let worker_runtime = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(config.num_worker_threads)
    .enable_all()
    .build()?;
```

**Source**: [ztunnel ARCHITECTURE.md - Threading](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md#threadingruntimes)

### 4.2 Worker Threads Configuration

Default: **2 threads**

```bash
# Override with environment variable
NUM_WORKER_THREADS=4 cargo run
```

**Trade-off**:

- More threads = more concurrent throughput
- More threads = more context switching
- ztunnel optimizes for **low latency** (2 threads sufficient for most cases)

---

## 5. Ports and Traffic Flows

### 5.1 ztunnel Ports

| Port  | Purpose                   | Bind in Pod Netns | Protocol |
| ----- | ------------------------- | ----------------- | -------- |
| 15001 | Outbound traffic capture  | Yes               | TCP      |
| 15006 | Inbound plaintext capture | Yes               | TCP      |
| 15008 | Inbound HBONE (mTLS)      | Yes               | HTTP/2   |
| 15080 | SOCKS5 proxy              | Yes               | SOCKS5   |
| 15053 | DNS capture               | Yes               | DNS/UDP  |
| 15000 | Admin (localhost only)    | No                | HTTP     |
| 15020 | Metrics                   | No                | HTTP     |
| 15021 | Readiness                 | No                | HTTP     |

**Bind in Pod Netns**: ztunnel runs in node network namespace, but these ports are created in each pod's namespace via CNI.

**Source**: [ztunnel ARCHITECTURE.md - Ports](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md#ports)

### 5.2 Traffic Flows

#### Outbound (from app → remote service)

```mermaid
sequenceDiagram
    participant App
    participant iptables
    participant ztunnel_local as ztunnel (local)
    participant ztunnel_remote as ztunnel (remote)
    participant Server

    App->>iptables: TCP connect(service-ip:80)
    iptables->>ztunnel_local: Redirect to :15001
    ztunnel_local->>ztunnel_local: XDS lookup
    ztunnel_local->>ztunnel_remote: HBONE CONNECT (mTLS)
    ztunnel_remote->>Server: TCP connect
    Server-->>ztunnel_remote: Response
    ztunnel_remote-->>ztunnel_local: HBONE stream
    ztunnel_local-->>App: Response
```

**Step by step**:

1. App does `connect(10.96.0.1:80)` (Service ClusterIP)
2. iptables in pod netns: `REDIRECT → 127.0.0.1:15001`
3. ztunnel receives on outbound listener
4. ztunnel queries state (populated by XDS):
   - Which workload corresponds to 10.96.0.1:80?
   - What identity does it have?
   - Does it need HBONE?
5. If HBONE required:
   - Opens HTTP/2 CONNECT to remote ztunnel:15008
   - mTLS tunnel with workload certificate
6. Remote ztunnel validates identity, applies RBAC
7. Remote ztunnel connects to real pod
8. Data flows bidirectionally over HBONE

#### Inbound (from remote service → local app)

```mermaid
sequenceDiagram
    participant ztunnel_remote as ztunnel (remote)
    participant ztunnel_local as ztunnel (local)
    participant RBAC
    participant App

    ztunnel_remote->>ztunnel_local: HBONE CONNECT (mTLS) :15008
    ztunnel_local->>ztunnel_local: Validate mTLS cert
    ztunnel_local->>RBAC: Check authz policy
    alt Allowed
        ztunnel_local->>App: TCP connect
        App-->>ztunnel_local: Response
        ztunnel_local-->>ztunnel_remote: HBONE stream
    else Denied
        ztunnel_local-->>ztunnel_remote: 403 Forbidden
    end
```

**Validations**:

- Valid client certificate (Istio CA)
- SPIFFE identity matches policy
- RBAC: Does source identity have permission to access destination workload?

---

## 6. Integration with Istio Components

### 6.1 Istiod (Control Plane)

**Istiod** is Istio's control plane that exposes:

- **XDS API**: dynamic configuration (workloads, services, policies)
- **CA (Certificate Authority)**: signs workload certificates

```mermaid
graph LR
    ztunnel --> |XDS gRPC| Istiod
    ztunnel --> |CSR| Istiod
    Istiod --> |Workload config| ztunnel
    Istiod --> |Signed cert| ztunnel
```

**XDS in ztunnel**:

- Delta subscription: only incremental changes
- Resource types:
  - `Workload`: IP, identity, protocol
  - `Service`: endpoints, VIPs
  - `Authorization`: RBAC policies

**Code** (`src/xds/client.rs`):

```rust,ignore
pub struct AdsClient {
    client: DeltaAggregatedResourcesClient<Channel>,
    // ...
}

impl AdsClient {
    pub async fn run(self, state: ProxyState) {
        // Subscribe to workloads, services, authz
        // Update state on each delta
    }
}
```

**Source**: [ztunnel/src/xds/](https://github.com/istio/ztunnel/tree/master/src/xds)

### 6.2 Waypoint Proxy (Layer 7 - Optional)

When you need L7 functionality:

- Deploy waypoint proxy (Envoy)
- ztunnel redirects specific traffic to waypoint

```
App → ztunnel → Waypoint (L7 policies) → ztunnel → Server
```

**Configuration** (annotation on Service/Namespace):

```yaml
metadata:
  labels:
    istio.io/use-waypoint: waypoint-name
```

ztunnel detects via XDS that traffic must pass through waypoint.

**Source**: [Istio Waypoint Proxy Documentation](https://istio.io/latest/docs/ambient/usage/waypoint/)

### 6.3 CNI Plugin

Istio **CNI (Container Network Interface)** plugin configures:

- iptables rules in pod network namespace
- Traffic redirection to ztunnel

**Setup** (simplified):

```bash
# Outbound: redirect all TCP to :15001
iptables -t nat -A OUTPUT -p tcp -j REDIRECT --to-port 15001

# Inbound: redirect all TCP to :15006
iptables -t nat -A PREROUTING -p tcp -j REDIRECT --to-port 15006

# Exceptions: don't redirect ztunnel's own traffic
iptables -t nat -A OUTPUT -m owner --uid-owner $ZTUNNEL_UID -j RETURN
```

**ztunnel in-pod mode**: ztunnel runs in each pod netns via UDS communication with agent.

**Source**: [Istio CNI Plugin](https://istio.io/latest/docs/setup/additional-setup/cni/)

---

## 7. Identity and Certificate Management

### 7.1 SPIFFE Identity

Each workload has a **SPIFFE** identity:

```
spiffe://<trust-domain>/ns/<namespace>/sa/<service-account>
```

Example:

```
spiffe://cluster.local/ns/default/sa/my-app
```

**Source**: [SPIFFE Standard](https://spiffe.io/)

### 7.2 Certificate Lifecycle

```mermaid
sequenceDiagram
    participant ztunnel
    participant Istiod
    participant CA

    ztunnel->>Istiod: CSR (Certificate Signing Request)
    Note right of ztunnel: Includes workload info
    Istiod->>CA: Forward CSR
    CA->>CA: Sign certificate
    CA->>Istiod: Signed cert
    Istiod->>ztunnel: Certificate + key
    Note right of ztunnel: TTL ~24h, rotation ~8h
```

**SecretManager** (`src/identity/`):

- Manages certificates per workload
- Auto-rotation before expiry
- Certificate cache

**Code** (`src/identity.rs`):

```rust,ignore
pub struct SecretManager {
    cert_fetcher: Arc<dyn CertFetcher>,
    certs: Arc<RwLock<HashMap<Identity, Arc<Certificate>>>>,
}

impl SecretManager {
    pub async fn fetch_certificate(&self, id: &Identity) -> Result<Arc<Certificate>> {
        // Obtains cert from Istio CA via CSR
    }
}
```

### 7.3 mTLS in HBONE

When ztunnel originates HBONE:

1. Uses **source workload** certificate as client
2. Validates **destination ztunnel** certificate as server

When ztunnel terminates HBONE:

1. Presents **destination workload** certificate as server
2. Validates **source workload** certificate from client

**TLS 1.3 only**, cipher suites:

- `TLS13_AES_256_GCM_SHA384`
- `TLS13_AES_128_GCM_SHA256`

**TLS provider** (selectable at build):

- aws-lc (default)
- ring
- boring (FIPS)
- openssl

**Source**: [ztunnel README - TLS](https://github.com/istio/ztunnel/blob/master/README.md#tlscrypto-provider)

---

## 8. Use Cases and Complete Flows

### 8.1 Case: HTTP Service Call (without Waypoint)

**Setup**:

- `frontend` pod (namespace: default)
- `backend` service (ClusterIP: 10.96.0.5:8080, workload identity: `spiffe://cluster.local/ns/default/sa/backend`)

**Flow**:

1. `frontend` makes HTTP request:
   ```python
   requests.get("http://backend.default.svc.cluster.local:8080/api")
   ```
2. DNS resolves `backend.default.svc.cluster.local` → `10.96.0.5`
3. App does `connect(10.96.0.5:8080)`
4. iptables redirect → `127.0.0.1:15001` (outbound)
5. ztunnel (frontend node):
   - Lookup XDS: service `10.96.0.5:8080` → workload backend
   - Destination identity: `spiffe://cluster.local/ns/default/sa/backend`
   - HBONE connect to ztunnel (backend node):15008
   - mTLS handshake (frontend identity as client)
6. ztunnel (backend node):
   - Validates client certificate
   - RBAC check: can frontend access backend?
   - If allowed: connect to real backend pod (10.244.1.5:8080)
7. HTTP request flows over HBONE tunnel
8. Backend responds, response flows back

**Telemetry generated**:

- Access log on both ztunnels
- Metrics: `istio_tcp_connections_opened_total`, `istio_tcp_sent_bytes_total`, etc.

### 8.2 Case: Traffic with Waypoint (L7 routing)

**Setup**:

- Waypoint configured for namespace `backend`
- HTTP routing: `/v1/*` → backend-v1, `/v2/*` → backend-v2

**Modified flow**:

1-5. Same as previous case 6. ztunnel (frontend node) detects (via XDS) that backend uses waypoint 7. ztunnel redirects traffic to waypoint:

- HBONE connect to waypoint
- Waypoint does L7 parsing, applies routing
- Waypoint originates new connection to ztunnel (backend node)

8. Rest flows as previous case

---

## Exercises

### Exercise 1: Map Ports

Draw a diagram with:

- App pod
- ztunnel listeners
- Outbound request flow

<details>
<summary>Solution</summary>

```
┌─────────────────────┐
│      App Pod        │
│  (10.244.0.5:8080)  │
└──────────┬──────────┘
           │ connect(service-ip:80)
           ▼
    ┌──────────────┐
    │   iptables   │
    │   REDIRECT   │
    └──────┬───────┘
           │ 127.0.0.1:15001
           ▼
┌──────────────────────┐
│      ztunnel         │
│  Listener :15001     │
│  (outbound)          │
└──────────┬───────────┘
           │ HBONE
           │ mTLS
           ▼
     Remote ztunnel:15008
```

</details>

### Exercise 2: Identify Component

For each port, indicate which runtime (admin/worker) handles it:

- 15001
- 15020
- 15008
- 15000

<details>
<summary>Solution</summary>

- **15001**: Worker (outbound data plane)
- **15020**: Admin (metrics)
- **15008**: Worker (inbound HBONE)
- **15000**: Admin (admin API, localhost only)
</details>

---

## Self-Assessment

- [ ] Explain differences between sidecar model and Ambient
- [ ] Describe Ambient's two layers (L4/L7)
- [ ] Explain what HBONE is and why it uses HTTP/2
- [ ] Diagram complete outbound flow
- [ ] Identify roles of ztunnel vs waypoint
- [ ] Understand threading model (admin vs worker)
- [ ] List ztunnel's 8 ports and their purpose

---

## Cited Sources

1. **Istio Sidecar Architecture**. [istio.io/latest/docs/ops/deployment/architecture/](https://istio.io/latest/docs/ops/deployment/architecture/)
2. **Introducing Ambient Mesh**. [istio.io/latest/blog/2022/introducing-ambient-mesh/](https://istio.io/latest/blog/2022/introducing-ambient-mesh/) - "Ambient mesh splits Istio's functionality into two distinct layers"
3. **Istio Ambient Overview**. [istio.io/latest/docs/ambient/overview/](https://istio.io/latest/docs/ambient/overview/)
4. **ztunnel README - Feature Scope**. [github.com/istio/ztunnel#feature-scope](https://github.com/istio/ztunnel#feature-scope)
5. **ztunnel ARCHITECTURE.md**. [github.com/istio/ztunnel/blob/master/ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)
6. **SPIFFE Standard**. [spiffe.io](https://spiffe.io/) - "Secure Production Identity Framework For Everyone"
7. **Istio Waypoint Proxy**. [istio.io/latest/docs/ambient/usage/waypoint/](https://istio.io/latest/docs/ambient/usage/waypoint/)
8. **Istio CNI Plugin**. [istio.io/latest/docs/setup/additional-setup/cni/](https://istio.io/latest/docs/setup/additional-setup/cni/)

---

[← Previous: Performance & Security](./06-performance-security.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Development →](./08-ztunnel-development.md)
