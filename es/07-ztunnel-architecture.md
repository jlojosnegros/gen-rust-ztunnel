# Módulo 07: Arquitectura de ztunnel e Istio Ambient

[← Anterior: Performance & Security](./06-performance-security.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Development →](./08-ztunnel-development.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Comprender** qué resuelve Istio Ambient Mesh y su arquitectura general
2. **Explicar** el rol de ztunnel como Layer 4 node proxy
3. **Describir** HBONE y cómo funciona el tunneling
4. **Mapear** los flujos de tráfico a través de ztunnel
5. **Entender** el threading model y separación admin/worker
6. **Identificar** puntos de integración con Istiod, waypoints y CNI

**Duración estimada**: 4-6 horas

**Prerequisito**: Conocimientos de networking (TCP/IP, TLS, HTTP/2), Módulos 01-03

---

## 1. Istio Ambient Mesh: Contexto y Motivación

### 1.1 Service Mesh: El Problema

En arquitecturas de microservicios, necesitas:

- **mTLS** entre servicios
- **Observabilidad**: métricas, logs, tracing distribuido
- **Control de tráfico**: routing, retries, timeouts
- **Políticas de seguridad**: RBAC, autenticación/autorización

**Solución tradicional de Istio** (sidecar model):

- Cada pod tiene un proxy Envoy inyectado como sidecar
- El sidecar intercepta TODO el tráfico del pod

**Fuente**: [Istio Sidecar Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)

### 1.2 Limitaciones del Sidecar Model

```mermaid
graph LR
    A[App Container] --> B[Envoy Sidecar]
    B --> C[Network]
    C --> D[Envoy Sidecar]
    D --> E[App Container]
```

**Problemas**:

1. **Overhead de recursos**: cada pod +50-200MB (Envoy + config)
2. **Complejidad operativa**: actualizar sidecars requiere restart de pods
3. **Seguridad**: sidecar comparte namespace de red con app (pod-level privilege escalation)
4. **Bootstrap lento**: Envoy tarda ~5-10s en arrancar

**Fuente**: [Introducing Ambient Mesh - Istio Blog](https://istio.io/latest/blog/2022/introducing-ambient-mesh/)

### 1.3 Ambient Mesh: Una Arquitectura Alternativa

Ambient separa funcionalidad en **dos capas**:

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

- **Un ztunnel por nodo** (DaemonSet en Kubernetes)
- Maneja: mTLS, telemetría básica (L4), RBAC simple
- **Sin terminación HTTP**: solo TCP tunelling

**Layer 7 (Waypoint - opcional)**:

- Proxy Envoy desplegado separadamente
- Maneja: HTTP routing, retries, fault injection, policies L7 complejas
- **Solo cuando se necesita funcionalidad L7**

**Beneficios**:

- ✅ Menos overhead (ztunnel compartido por todos los pods del nodo)
- ✅ Upgrades sin restart de apps
- ✅ Mejor aislamiento de seguridad
- ✅ Boot rápido

**Fuente**: [Istio Ambient Mesh Overview](https://istio.io/latest/docs/ambient/overview/)

---

## 2. Rol de ztunnel: Node Proxy Layer 4

### 2.1 ¿Qué es ztunnel?

**ztunnel** = "**Z**ero **Tunnel**" (proxy zero-trust tunnel)

**Características**:

- Implementado en **Rust** (performance + seguridad)
- **Layer 4 only**: no parsea HTTP
- **Per-node**: un DaemonSet en Kubernetes
- **HBONE**: tunneling sobre HTTP/2 CONNECT

**Scope limitado** (por diseño):

- ❌ NO termina HTTP del usuario
- ❌ NO extensible (sin WASM, Lua, ext_authz)
- ✅ SOLO lo mínimo para Ambient L4

**Fuente**: [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md#feature-scope)

### 2.2 Responsabilidades de ztunnel

1. **mTLS Tunnel (HBONE)**:
   - Originar conexiones HBONE salientes
   - Terminar conexiones HBONE entrantes

2. **Identidad Workload**:
   - Obtener certificados de Istio CA (via CSR)
   - Validar identidades SPIFFE en conexiones

3. **Telemetría L4**:
   - Métricas Prometheus: conexiones, bytes, duración
   - Access logs estructurados

4. **RBAC básico**:
   - Aplicar políticas de autorización L4
   - Allow/deny basado en identidades SPIFFE

5. **Redirección de tráfico**:
   - Integración con iptables/eBPF (via CNI)
   - Captura transparente de tráfico del pod

**Fuente**: [ztunnel ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)

---

## 3. HBONE: HTTP-Based Overlay Network Encapsulation

### 3.1 ¿Qué es HBONE?

**HBONE** encapsula TCP sobre HTTP/2 CONNECT con mTLS.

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

**Flujo completo**:

1. App en Node A hace TCP connect a `Service IP:Port`
2. iptables redirige a ztunnel local (port 15001)
3. ztunnel A:
   - Consulta XDS: identidad de destino
   - Abre HTTP/2 CONNECT a ztunnel B:15008
   - Túnel mTLS con identidad workload
4. ztunnel B:
   - Valida certificado cliente
   - Verifica RBAC
   - Forwarda TCP a app real

### 3.2 Formato de HBONE

**HTTP/2 CONNECT request**:

```http
CONNECT 10.0.0.5:80 HTTP/2
Host: 10.0.0.5:80
Baggage: workload-name=server-v1, namespace=default
```

**Headers adicionales** (baggage):

- `workload-name`: nombre del workload destino
- `namespace`: namespace destino
- `source-ip`: IP del cliente (para preservar source)

**Por qué HTTP/2**:

- Multiplexación: múltiples streams TCP sobre una conexión
- TLS integrado (mTLS)
- Ampliamente soportado (firewalls, load balancers)

**Fuente**: [HBONE Protocol - Istio Design Doc](https://docs.google.com/document/d/1LCZNScjXOGmRPSBPrkY_SRVDXL7EUZXnb5UcplSNyBc) (requiere acceso Google Doc público de Istio)

---

## 4. Threading Model de ztunnel

### 4.1 Dos Runtimes Tokio Separados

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

**Razón de separación**:

- **Aislamiento**: problemas en admin no afectan data plane
- **Performance**: worker threads dedicados 100% a tráfico de usuario
- **Debugging**: métricas/admin siempre disponibles incluso bajo carga

**Código** (`src/app.rs`):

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

**Fuente**: [ztunnel ARCHITECTURE.md - Threading](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md#threadingruntimes)

### 4.2 Configuración de Worker Threads

Por defecto: **2 threads**

```bash
# Override con variable de entorno
NUM_WORKER_THREADS=4 cargo run
```

**Trade-off**:

- Más threads = más throughput concurrente
- Más threads = más context switching
- ztunnel optimiza para **baja latencia** (2 threads suficiente para mayoría de casos)

---

## 5. Puertos y Flujos de Tráfico

### 5.1 Puertos de ztunnel

| Puerto | Propósito                 | Bind en Pod Netns | Protocolo |
| ------ | ------------------------- | ----------------- | --------- |
| 15001  | Outbound traffic capture  | Sí                | TCP       |
| 15006  | Inbound plaintext capture | Sí                | TCP       |
| 15008  | Inbound HBONE (mTLS)      | Sí                | HTTP/2    |
| 15080  | SOCKS5 proxy              | Sí                | SOCKS5    |
| 15053  | DNS capture               | Sí                | DNS/UDP   |
| 15000  | Admin (localhost only)    | No                | HTTP      |
| 15020  | Metrics                   | No                | HTTP      |
| 15021  | Readiness                 | No                | HTTP      |

**Bind en Pod Netns**: ztunnel se ejecuta en el namespace de red del nodo, pero estos puertos se crean en el namespace de cada pod via CNI.

**Fuente**: [ztunnel ARCHITECTURE.md - Ports](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md#ports)

### 5.2 Flujos de Tráfico

#### Outbound (desde app → servicio remoto)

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

**Paso a paso**:

1. App hace `connect(10.96.0.1:80)` (ClusterIP de service)
2. iptables en pod netns: `REDIRECT → 127.0.0.1:15001`
3. ztunnel recibe en listener outbound
4. ztunnel consulta state (poblado por XDS):
   - ¿Qué workload corresponde a 10.96.0.1:80?
   - ¿Qué identidad tiene?
   - ¿Necesita HBONE?
5. Si requiere HBONE:
   - Abre HTTP/2 CONNECT a ztunnel remoto:15008
   - Túnel mTLS con certificado workload
6. ztunnel remoto valida identidad, aplica RBAC
7. ztunnel remoto connecta a pod real
8. Datos fluyen bidireccionalmente sobre HBONE

#### Inbound (desde servicio remoto → app local)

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

**Validaciones**:

- Certificado cliente válido (Istio CA)
- Identidad SPIFFE match con política
- RBAC: ¿Source identity tiene permiso para acceder destination workload?

---

## 6. Integración con Componentes de Istio

### 6.1 Istiod (Control Plane)

**Istiod** es el control plane de Istio que expone:

- **XDS API**: configuración dinámica (workloads, services, policies)
- **CA (Certificate Authority)**: firma certificados workload

```mermaid
graph LR
    ztunnel --> |XDS gRPC| Istiod
    ztunnel --> |CSR| Istiod
    Istiod --> |Workload config| ztunnel
    Istiod --> |Signed cert| ztunnel
```

**XDS en ztunnel**:

- Suscripción delta: solo cambios incrementales
- Tipos de recursos:
  - `Workload`: IP, identidad, protocolo
  - `Service`: endpoints, VIPs
  - `Authorization`: políticas RBAC

**Código** (`src/xds/client.rs`):

```rust,ignore
pub struct AdsClient {
    client: DeltaAggregatedResourcesClient<Channel>,
    // ...
}

impl AdsClient {
    pub async fn run(self, state: ProxyState) {
        // Suscribirse a workloads, services, authz
        // Actualizar state en cada delta
    }
}
```

**Fuente**: [ztunnel/src/xds/](https://github.com/istio/ztunnel/tree/master/src/xds)

### 6.2 Waypoint Proxy (Layer 7 - Opcional)

Cuando necesitas funcionalidad L7:

- Deploy waypoint proxy (Envoy)
- ztunnel redirectiona tráfico específico al waypoint

```
App → ztunnel → Waypoint (L7 policies) → ztunnel → Server
```

**Configuración** (annotation en Service/Namespace):

```yaml
metadata:
  labels:
    istio.io/use-waypoint: waypoint-name
```

ztunnel detecta vía XDS que traffic debe pasar por waypoint.

**Fuente**: [Istio Waypoint Proxy Documentation](https://istio.io/latest/docs/ambient/usage/waypoint/)

### 6.3 CNI Plugin

**CNI (Container Network Interface)** plugin de Istio configura:

- iptables rules en pod network namespace
- Redirección de tráfico a ztunnel

**Setup** (simplificado):

```bash
# Outbound: redirect todo TCP a :15001
iptables -t nat -A OUTPUT -p tcp -j REDIRECT --to-port 15001

# Inbound: redirect todo TCP a :15006
iptables -t nat -A PREROUTING -p tcp -j REDIRECT --to-port 15006

# Excepciones: no redirect traffic de ztunnel mismo
iptables -t nat -A OUTPUT -m owner --uid-owner $ZTUNNEL_UID -j RETURN
```

**ztunnel in-pod mode**: ztunnel corre en cada pod netns via comunicación UDS con agent.

**Fuente**: [Istio CNI Plugin](https://istio.io/latest/docs/setup/additional-setup/cni/)

---

## 7. Manejo de Identidades y Certificados

### 7.1 SPIFFE Identity

Cada workload tiene identidad **SPIFFE**:

```
spiffe://<trust-domain>/ns/<namespace>/sa/<service-account>
```

Ejemplo:

```
spiffe://cluster.local/ns/default/sa/my-app
```

**Fuente**: [SPIFFE Standard](https://spiffe.io/)

### 7.2 Ciclo de Vida de Certificados

```mermaid
sequenceDiagram
    participant ztunnel
    participant Istiod
    participant CA

    ztunnel->>Istiod: CSR (Certificate Signing Request)
    Note right of ztunnel: Incluye workload info
    Istiod->>CA: Forward CSR
    CA->>CA: Sign certificate
    CA->>Istiod: Signed cert
    Istiod->>ztunnel: Certificate + key
    Note right of ztunnel: TTL ~24h, rotation ~8h
```

**SecretManager** (`src/identity/`):

- Gestiona certificados por workload
- Auto-rotation antes de expiry
- Caché de certs

**Código** (`src/identity.rs`):

```rust,ignore
pub struct SecretManager {
    cert_fetcher: Arc<dyn CertFetcher>,
    certs: Arc<RwLock<HashMap<Identity, Arc<Certificate>>>>,
}

impl SecretManager {
    pub async fn fetch_certificate(&self, id: &Identity) -> Result<Arc<Certificate>> {
        // Obtiene cert de Istio CA via CSR
    }
}
```

### 7.3 mTLS en HBONE

Cuando ztunnel origina HBONE:

1. Usa certificado de **source workload** como cliente
2. Valida certificado de **destination ztunnel** como servidor

Cuando ztunnel termina HBONE:

1. Presenta certificado de **destination workload** como servidor
2. Valida certificado de **source workload** del cliente

**TLS 1.3 only**, cipher suites:

- `TLS13_AES_256_GCM_SHA384`
- `TLS13_AES_128_GCM_SHA256`

**TLS provider** (seleccionable en build):

- aws-lc (default)
- ring
- boring (FIPS)
- openssl

**Fuente**: [ztunnel README - TLS](https://github.com/istio/ztunnel/blob/master/README.md#tlscrypto-provider)

---

## 8. Casos de Uso y Flujos Completos

### 8.1 Caso: HTTP Service Call (sin Waypoint)

**Setup**:

- `frontend` pod (namespace: default)
- `backend` service (ClusterIP: 10.96.0.5:8080, workload identity: `spiffe://cluster.local/ns/default/sa/backend`)

**Flujo**:

1. `frontend` hace HTTP request:
   ```python
   requests.get("http://backend.default.svc.cluster.local:8080/api")
   ```
2. DNS resuelve `backend.default.svc.cluster.local` → `10.96.0.5`
3. App hace `connect(10.96.0.5:8080)`
4. iptables redirect → `127.0.0.1:15001` (outbound)
5. ztunnel (frontend node):
   - Lookup XDS: service `10.96.0.5:8080` → workload backend
   - Identidad destino: `spiffe://cluster.local/ns/default/sa/backend`
   - HBONE connect a ztunnel (backend node):15008
   - mTLS handshake (frontend identity como cliente)
6. ztunnel (backend node):
   - Valida certificado cliente
   - RBAC check: ¿frontend puede acceder backend?
   - Si allowed: connect a backend pod real (10.244.1.5:8080)
7. HTTP request fluye sobre HBONE tunnel
8. Backend responde, response fluye de vuelta

**Telemetría generada**:

- Access log en ambos ztunnels
- Métricas: `istio_tcp_connections_opened_total`, `istio_tcp_sent_bytes_total`, etc.

### 8.2 Caso: Traffic con Waypoint (L7 routing)

**Setup**:

- Waypoint configurado para namespace `backend`
- HTTP routing: `/v1/*` → backend-v1, `/v2/*` → backend-v2

**Flujo modificado**:
1-5. Igual que caso anterior 6. ztunnel (frontend node) detecta (via XDS) que backend usa waypoint 7. ztunnel redirectiona tráfico a waypoint:

- HBONE connect a waypoint
- Waypoint hace L7 parsing, aplica routing
- Waypoint origina nueva conexión a ztunnel (backend node)

8. Resto fluye como caso anterior

---

## Ejercicios

### Ejercicio 1: Mapear Puertos

Dibuja un diagrama con:

- App pod
- ztunnel listeners
- Flujo de un outbound request

<details>
<summary>Solución</summary>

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

### Ejercicio 2: Identificar Componente

Para cada puerto, indica qué runtime (admin/worker) lo maneja:

- 15001
- 15020
- 15008
- 15000

<details>
<summary>Solución</summary>

- **15001**: Worker (outbound data plane)
- **15020**: Admin (metrics)
- **15008**: Worker (inbound HBONE)
- **15000**: Admin (admin API, localhost only)
</details>

---

## Autoevaluación

- [ ] Explicar diferencias entre sidecar model y Ambient
- [ ] Describir las dos capas de Ambient (L4/L7)
- [ ] Explicar qué es HBONE y por qué usa HTTP/2
- [ ] Diagramar flujo outbound completo
- [ ] Identificar roles de ztunnel vs waypoint
- [ ] Comprender threading model (admin vs worker)
- [ ] Listar los 8 puertos de ztunnel y su propósito

---

## Fuentes Citadas

1. **Istio Sidecar Architecture**. [istio.io/latest/docs/ops/deployment/architecture/](https://istio.io/latest/docs/ops/deployment/architecture/)
2. **Introducing Ambient Mesh**. [istio.io/latest/blog/2022/introducing-ambient-mesh/](https://istio.io/latest/blog/2022/introducing-ambient-mesh/) - "Ambient mesh splits Istio's functionality into two distinct layers"
3. **Istio Ambient Overview**. [istio.io/latest/docs/ambient/overview/](https://istio.io/latest/docs/ambient/overview/)
4. **ztunnel README - Feature Scope**. [github.com/istio/ztunnel#feature-scope](https://github.com/istio/ztunnel#feature-scope)
5. **ztunnel ARCHITECTURE.md**. [github.com/istio/ztunnel/blob/master/ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)
6. **SPIFFE Standard**. [spiffe.io](https://spiffe.io/) - "Secure Production Identity Framework For Everyone"
7. **Istio Waypoint Proxy**. [istio.io/latest/docs/ambient/usage/waypoint/](https://istio.io/latest/docs/ambient/usage/waypoint/)
8. **Istio CNI Plugin**. [istio.io/latest/docs/setup/additional-setup/cni/](https://istio.io/latest/docs/setup/additional-setup/cni/)

---

[← Anterior: Performance & Security](./06-performance-security.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Development →](./08-ztunnel-development.md)
