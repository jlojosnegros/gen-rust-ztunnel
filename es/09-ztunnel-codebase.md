# Módulo 09: Tour Guiado del Código de ztunnel

[← Anterior: ztunnel Development](./08-ztunnel-development.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Capstone →](./10-capstone.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Navegar** la estructura de directorios y módulos de ztunnel
2. **Identificar** puntos de entrada y flujo de ejecución
3. **Comprender** módulos core: proxy, state, xds, identity
4. **Rastrear** un request end-to-end a través del código
5. **Reconocer** patrones idiomáticos de Rust en ztunnel
6. **Leer** y entender PRs e issues del proyecto

**Duración estimada**: 8-10 horas

**Prerequisito**: Módulos 01-08

---

## 1. Mapa de Directorios

### 1.1 Estructura General

```
ztunnel/
├── src/                    # Código fuente principal
│   ├── main.rs            # Entry point del binario
│   ├── lib.rs             # Entry point de la librería
│   ├── app.rs             # Setup de la aplicación
│   │
│   ├── proxy/             # Core de proxying
│   │   ├── inbound.rs     # Proxy inbound (HBONE termination)
│   │   ├── outbound.rs    # Proxy outbound (HBONE origination)
│   │   ├── connection_manager.rs  # Lifecycle de conexiones
│   │   ├── h2/            # HTTP/2 handling
│   │   └── ...
│   │
│   ├── state/             # Gestión de estado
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

**Fuente**: [ztunnel repository](https://github.com/istio/ztunnel/tree/master)

### 1.2 Archivos Clave

| Archivo        | Propósito              | LOC\*  |
| -------------- | ---------------------- | ------ |
| `src/main.rs`  | Entry point binario    | ~100   |
| `src/app.rs`   | Setup de application   | ~600   |
| `src/proxy.rs` | Módulo proxy principal | ~700   |
| `src/state.rs` | State management       | ~1,800 |
| `src/xds.rs`   | XDS integration        | ~600   |
| `src/rbac.rs`  | RBAC logic             | ~900   |

\*Líneas aproximadas de código

---

## 2. Puntos de Entrada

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
// src/app.rs (simplificado)
pub fn run(config: Config) -> Result<()> {
    // 1. Setup telemetry
    telemetry::setup_logging();

    // 2. Crear admin runtime (single-threaded)
    let admin_runtime = tokio::runtime::Builder::new_current_thread()
        .enable_all()
        .build()?;

    // 3. Crear worker runtime (multi-threaded)
    let worker_runtime = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(config.num_worker_threads)
        .enable_all()
        .build()?;

    // 4. Spawn admin servers en admin runtime
    admin_runtime.spawn(admin_server());
    admin_runtime.spawn(metrics_server());

    // 5. Spawn proxy en worker runtime
    worker_runtime.block_on(async {
        let proxy = Proxy::new(config).await?;
        proxy.run().await
    })
}
```

**Flujo**:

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

## 3. Módulo Proxy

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

**Responsabilidades**:

- Gestionar listeners (15001, 15006, 15008)
- Routing de conexiones a handlers
- Coordinar state y certificates

### 3.2 proxy/inbound.rs

```rust,ignore
// Inbound handler (simplificado)
pub async fn handle_inbound(
    stream: TcpStream,
    source_addr: SocketAddr,
    state: Arc<ProxyState>,
) -> Result<()> {
    // 1. Determinar si es HBONE o plaintext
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

**Archivo**: [ztunnel/src/proxy/inbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/inbound.rs)

### 3.3 proxy/outbound.rs

```rust,ignore
// Outbound handler (simplificado)
pub async fn handle_outbound(
    mut stream: TcpStream,
    destination: SocketAddr,
    state: Arc<ProxyState>,
) -> Result<()> {
    // 1. Lookup destination en state
    let upstream = state.fetch_upstream(&destination).await?;

    // 2. Determinar si necesita HBONE
    if upstream.needs_hbone() {
        // 3. Get certificate para source workload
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

**Archivo**: [ztunnel/src/proxy/outbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/outbound.rs)

---

## 4. Módulo State

### 4.1 state.rs

```rust,ignore
// ProxyState gestiona workloads, services y policies
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,
    services: Arc<RwLock<ServiceStore>>,
    policies: Arc<RwLock<PolicyStore>>,
}

impl ProxyState {
    pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
        // 1. Buscar service por VIP
        let services = self.services.read().await;
        if let Some(service) = services.get_by_vip(addr.ip()) {
            // 2. Seleccionar endpoint
            let endpoint = service.pick_endpoint()?;

            // 3. Lookup workload del endpoint
            drop(services);
            let workloads = self.workloads.read().await;
            let workload = workloads.find_address(&endpoint.address)?;

            return Some(Upstream {
                workload: workload.clone(),
                port: addr.port(),
                ...
            });
        }

        // Fallback: lookup directo por IP
        let workloads = self.workloads.read().await;
        workloads.find_address(addr).map(|wl| Upstream {
            workload: wl.clone(),
            ...
        })
    }
}
```

**Características**:

- `Arc<RwLock<>>` para lectura concurrente, escritura exclusiva
- Poblado por XDS updates
- Query path optimizado (lecturas frecuentes)

**Archivo**: [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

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

**Patrón**: Índices múltiples (by UID, by address) para lookup eficiente.

---

## 5. Módulo XDS

### 5.1 xds/client.rs

```rust,ignore
pub struct AdsClient {
    client: AggregatedDiscoveryServiceClient<Channel>,
    state: Arc<ProxyState>,
}

impl AdsClient {
    pub async fn run(mut self) -> Result<()> {
        // 1. Subscribe a tipos de recursos
        let request_stream = self.build_requests();

        // 2. Iniciar stream bidireccional
        let mut response_stream = self.client
            .delta_aggregated_resources(request_stream)
            .await?
            .into_inner();

        // 3. Procesar responses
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

**Archivo**: [ztunnel/src/xds/client.rs](https://github.com/istio/ztunnel/blob/master/src/xds/client.rs)

---

## 6. Flujo End-to-End: Outbound Request

### 6.1 Diagrama de Secuencia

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

### 6.2 Código Trace

1. **App hace TCP connect**: `connect(10.96.0.1:80)` (ClusterIP de service)

2. **iptables redirect**: `REDIRECT → 127.0.0.1:15001`

3. **outbound.rs recibe** (`src/proxy/outbound.rs:150`):

   ```rust,ignore
   async fn handle_outbound(stream: TcpStream, orig_dst: SocketAddr) {
       // orig_dst = 10.96.0.1:80
   }
   ```

4. **Lookup en state** (`src/state.rs:200`):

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

7. **Remote ztunnel recibe** (`src/proxy/inbound.rs:100`):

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

## 7. Patrones Idiomáticos en ztunnel

### 7.1 Arc para Estado Compartido

```rust,ignore
// Estado compartido entre tasks
pub struct Proxy {
    state: Arc<ProxyState>,  // Clonar Arc es barato
    cert_manager: Arc<SecretManager>,
}

// En cada connection handler
tokio::spawn(async move {
    let state = proxy.state.clone();  // Incrementa ref count
    handle_connection(state).await;
});
```

### 7.2 RwLock para Read-Heavy

```rust,ignore
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // Lecturas frecuentes
}

// Lecturas concurrentes
let workloads = self.workloads.read().await;
let wl = workloads.find_address(&addr);

// Escrituras exclusivas (raras, solo en XDS updates)
let mut workloads = self.workloads.write().await;
workloads.insert(new_workload);
```

### 7.3 thiserror para Custom Errors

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

### 7.4 Instrumentación con tracing

```rust,ignore
use tracing::{info, debug, instrument};

#[instrument(skip(stream))]
async fn handle_connection(
    stream: TcpStream,
    addr: SocketAddr,
) -> Result<()> {
    info!(peer = %addr, "New connection");

    debug!("Processing connection");

    // Todos los logs incluirán addr automáticamente
}
```

---

## 8. Leer PRs e Issues

### 8.1 Anatomía de un PR

**Ejemplo**: [PR #1234 - Add support for dual-stack](https://github.com/istio/ztunnel/pull/1234)

1. **Título**: Descriptivo y conciso
2. **Descripción**: Qué cambia y por qué
3. **Commits**: Lógicos y bien nombrados
4. **Tests**: Nuevos tests para nuevas funcionalidades
5. **CI checks**: Todos deben pasar (presubmit, tests, lint)

### 8.2 Áreas de Código por PR Type

| Tipo de PR    | Archivos Comunes                   |
| ------------- | ---------------------------------- |
| Nueva feature | `src/proxy/`, `src/state/`, tests  |
| Bug fix       | Archivo específico + test          |
| Performance   | Benchmark, código específico       |
| Observability | `src/telemetry.rs`, `src/metrics/` |
| Dependencies  | `Cargo.toml`, `Cargo.lock`         |

### 8.3 Good First Issues

Buscar en: [github.com/istio/ztunnel/issues?q=label:"good+first+issue"](https://github.com/istio/ztunnel/issues?q=label:"good+first+issue")

**Tipos comunes**:

- Agregar tests
- Mejorar documentación
- Agregar nuevas métricas
- Refactors pequeños

---

## Ejercicio Práctico

### Rastrear un Workload Update

1. **Configurar breakpoint** en `xds/client.rs::handle_workload`

2. **Trigger XDS update** (agregar workload vía XDS)

3. **Observar flujo**:
   - XDS response recibida
   - Protobuf deserializado
   - ProxyState.workloads updated
   - Índices reconstruidos

4. **Verificar** que outbound usa nuevo workload

---

## Autoevaluación

- [ ] Navegar estructura de directorios
- [ ] Identificar entry points (main → app → proxy)
- [ ] Comprender módulos core (proxy, state, xds)
- [ ] Rastrear request end-to-end
- [ ] Reconocer patrones (Arc, RwLock, thiserror)
- [ ] Leer y entender PRs

---

## Fuentes Citadas

1. **ztunnel Repository**. [github.com/istio/ztunnel](https://github.com/istio/ztunnel)
2. **ztunnel/src/proxy**. [github.com/istio/ztunnel/tree/master/src/proxy](https://github.com/istio/ztunnel/tree/master/src/proxy)
3. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)
4. **ztunnel/src/xds**. [github.com/istio/ztunnel/tree/master/src/xds](https://github.com/istio/ztunnel/tree/master/src/xds)

---

[← Anterior: ztunnel Development](./08-ztunnel-development.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Capstone →](./10-capstone.md)
