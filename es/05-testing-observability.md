# Módulo 05: Testing y Observabilidad

[← Anterior: Networking & I/O](./04-networking-io.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Performance & Security →](./06-performance-security.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Escribir** unit tests, integration tests y doc tests en Rust
2. **Testear** código async con tokio::test
3. **Implementar** mocks para I/O de red y dependencias externas
4. **Usar** property-based testing con proptest
5. **Instrumentar** código con tracing para observabilidad
6. **Generar** métricas Prometheus con prometheus-client
7. **Aplicar** estos patrones en contribuciones a ztunnel

**Duración estimada**: 6-8 horas

**Prerequisito**: Módulos 01-04

---

## 1. Testing en Rust

### 1.1 Unit Tests

```rust
// src/lib.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 2), 4);
    }

    #[test]
    fn test_add_negative() {
        assert_eq!(add(-1, 1), 0);
    }

    #[test]
    #[should_panic]
    fn test_overflow() {
        let _ = add(i32::MAX, 1);  // Panic en debug
    }
}
```

**Ejecutar**:

```bash
cargo test
cargo test test_add  # Test específico
cargo test --lib     # Solo tests de lib
```

**Fuente**: [Rust Book - Testing](https://doc.rust-lang.org/book/ch11-00-testing.html)

### 1.2 Integration Tests

```rust
// tests/integration_test.rs
use my_crate::add;

#[test]
fn it_adds_numbers() {
    assert_eq!(add(3, 4), 7);
}
```

**Diferencia**:

- Unit tests: Dentro de `src/`, pueden acceder a privados
- Integration tests: En `tests/`, solo acceden a API pública

### 1.3 Doc Tests

````rust
/// Suma dos números.
///
/// # Ejemplos
///
/// ```
/// use my_crate::add;
/// assert_eq!(add(1, 2), 3);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
````

**Ejecutar**:

```bash
cargo test --doc
```

**Beneficio**: Documentación que siempre compila.

### 1.4 Test Organization en ztunnel

```rust,ignore
// src/rbac.rs
impl Authorization {
    pub fn check(&self, conn: &Connection) -> bool {
        // Implementación
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_allow() {
        let authz = Authorization::new(/* ... */);
        let conn = Connection::default();
        assert!(authz.check(&conn));
    }
}
```

**Fuente**: [ztunnel/src/rbac.rs](https://github.com/istio/ztunnel/blob/master/src/rbac.rs)

---

## 2. Testing Async

### 2.1 tokio::test

```rust
#[cfg(test)]
mod tests {
    use tokio::time::{sleep, Duration};

    #[tokio::test]
    async fn test_async_function() {
        sleep(Duration::from_millis(100)).await;
        assert_eq!(2 + 2, 4);
    }

    #[tokio::test]
    async fn test_timeout() {
        use tokio::time::timeout;

        let result = timeout(
            Duration::from_secs(1),
            async { sleep(Duration::from_secs(2)).await }
        ).await;

        assert!(result.is_err());  // Timeout
    }
}
```

**Fuente**: [tokio::test](https://docs.rs/tokio/latest/tokio/attr.test.html)

### 2.2 Testing TCP/Network Code

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt};

async fn start_server() -> String {
    let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
    let addr = listener.local_addr().unwrap();

    tokio::spawn(async move {
        let (mut socket, _) = listener.accept().await.unwrap();
        socket.write_all(b"Hello").await.unwrap();
    });

    addr.to_string()
}

#[tokio::test]
async fn test_tcp_echo() {
    let addr = start_server().await;

    let mut client = TcpStream::connect(&addr).await.unwrap();
    let mut buf = [0; 5];
    client.read_exact(&mut buf).await.unwrap();

    assert_eq!(&buf, b"Hello");
}
```

### 2.3 Mocking con Traits

```rust
#[cfg(test)]
use mockall::automock;

#[cfg_attr(test, automock)]
trait Database {
    fn get_user(&self, id: u64) -> Option<String>;
}

struct RealDatabase;

impl Database for RealDatabase {
    fn get_user(&self, id: u64) -> Option<String> {
        // Consulta real a DB
        None
    }
}

fn process_user<D: Database>(db: &D, id: u64) -> String {
    db.get_user(id).unwrap_or_else(|| "Unknown".to_string())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_with_mock() {
        let mut mock_db = MockDatabase::new();
        mock_db
            .expect_get_user()
            .with(mockall::predicate::eq(42))
            .returning(|_| Some("Alice".to_string()));

        assert_eq!(process_user(&mock_db, 42), "Alice");
    }
}
```

**Dependencia**:

```toml
[dev-dependencies]
mockall = "0.12"
```

---

## 3. Property-Based Testing

### 3.1 proptest Básico

```rust
use proptest::prelude::*;

fn reverse_twice<T: Clone>(xs: Vec<T>) -> Vec<T> {
    let mut rev1: Vec<T> = xs.iter().cloned().rev().collect();
    rev1.reverse();
    rev1
}

proptest! {
    #[test]
    fn test_reverse_twice_identity(ref vec in prop::collection::vec(any::<i32>(), 0..100)) {
        assert_eq!(reverse_twice(vec.clone()), *vec);
    }

    #[test]
    fn test_add_commutative(a in any::<i32>(), b in any::<i32>()) {
        prop_assert_eq!(a.saturating_add(b), b.saturating_add(a));
    }
}
```

**Beneficio**: Genera automáticamente casos de test, encuentra edge cases.

**Fuente**: [proptest](https://docs.rs/proptest/)

### 3.2 Estrategias Personalizadas

```rust
use proptest::prelude::*;

#[derive(Debug, Clone)]
struct Config {
    port: u16,
    host: String,
}

fn config_strategy() -> impl Strategy<Value = Config> {
    (1024u16..65535, "[a-z]{5,10}").prop_map(|(port, host)| Config {
        port,
        host: format!("{}.com", host),
    })
}

proptest! {
    #[test]
    fn test_config_valid(config in config_strategy()) {
        assert!(config.port >= 1024);
        assert!(config.host.ends_with(".com"));
    }
}
```

---

## 4. Tracing y Logging Estructurado

### 4.1 Configurar tracing

```rust
use tracing::{info, warn, error, debug, trace};
use tracing_subscriber;

fn main() {
    // Configurar subscriber (solo una vez)
    tracing_subscriber::fmt::init();

    info!("Aplicación iniciada");
    debug!(user_id = 42, "Usuario autenticado");
    warn!(attempts = 3, "Múltiples intentos fallidos");
    error!("Error crítico");
}
```

**Output**:

```
2025-01-07T12:00:00.123Z INFO  my_app: Aplicación iniciada
2025-01-07T12:00:00.456Z DEBUG my_app: Usuario autenticado user_id=42
2025-01-07T12:00:00.789Z WARN  my_app: Múltiples intentos fallidos attempts=3
```

**Fuente**: [tracing](https://docs.rs/tracing/)

### 4.2 Spans para Contexto

```rust
use tracing::{info, span, Level};

fn process_request(req_id: u64) {
    let span = span!(Level::INFO, "process_request", req_id);
    let _enter = span.enter();

    info!("Iniciando procesamiento");

    // Todo lo logueado aquí incluirá req_id
    validate_request();
    execute_query();

    info!("Procesamiento completado");
}

fn validate_request() {
    info!("Validando request");
}

fn execute_query() {
    info!("Ejecutando query");
}
```

**Output**:

```
INFO process_request{req_id=123}: Iniciando procesamiento
INFO process_request{req_id=123}: Validando request
INFO process_request{req_id=123}: Ejecutando query
INFO process_request{req_id=123}: Procesamiento completado
```

### 4.3 #[instrument]

```rust
use tracing::instrument;

#[instrument]
fn fetch_user(user_id: u64) -> Option<String> {
    // Automáticamente crea span con user_id
    Some(format!("User {}", user_id))
}

#[instrument(skip(password))]  // No loguear password
fn authenticate(username: &str, password: &str) -> bool {
    password == "secret"
}
```

### 4.4 JSON Logging

```rust
use tracing_subscriber::fmt::format::FmtSpan;

fn main() {
    tracing_subscriber::fmt()
        .json()  // Output en JSON
        .with_span_events(FmtSpan::CLOSE)
        .init();

    // Logs serán JSON estructurado
}
```

### 4.5 Tracing en ztunnel

```rust,ignore
// src/telemetry.rs
use tracing::{info, debug, error};
use tracing_subscriber;

pub fn setup_logging() {
    let format = std::env::var("LOG_FORMAT").unwrap_or_else(|_| "plain".to_string());

    let subscriber = tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env());

    if format == "json" {
        subscriber.json().init();
    } else {
        subscriber.init();
    }
}
```

**Fuente**: [ztunnel/src/telemetry.rs](https://github.com/istio/ztunnel/blob/master/src/telemetry.rs)

---

## 5. Métricas con Prometheus

### 5.1 prometheus-client Básico

```rust
use prometheus_client::encoding::text::encode;
use prometheus_client::metrics::counter::Counter;
use prometheus_client::metrics::family::Family;
use prometheus_client::registry::Registry;

fn main() {
    let mut registry = Registry::default();

    // Counter simple
    let requests = Counter::default();
    registry.register(
        "http_requests",
        "Total HTTP requests",
        requests.clone(),
    );

    // Simular requests
    for _ in 0..5 {
        requests.inc();
    }

    // Exportar métricas
    let mut buffer = String::new();
    encode(&mut buffer, &registry).unwrap();
    println!("{}", buffer);
}
```

**Output**:

```
# HELP http_requests Total HTTP requests
# TYPE http_requests counter
http_requests_total 5
```

**Fuente**: [prometheus-client](https://docs.rs/prometheus-client/)

### 5.2 Métricas con Labels

```rust
use prometheus_client::metrics::counter::Counter;
use prometheus_client::metrics::family::Family;
use prometheus_client::registry::Registry;

#[derive(Clone, Hash, PartialEq, Eq)]
struct HttpLabels {
    method: String,
    status: u16,
}

fn main() {
    let mut registry = Registry::default();

    let http_requests = Family::<HttpLabels, Counter>::default();
    registry.register(
        "http_requests",
        "HTTP requests by method and status",
        http_requests.clone(),
    );

    // Incrementar con labels
    http_requests
        .get_or_create(&HttpLabels {
            method: "GET".to_string(),
            status: 200,
        })
        .inc();

    http_requests
        .get_or_create(&HttpLabels {
            method: "POST".to_string(),
            status: 201,
        })
        .inc();

    // Exportar
    let mut buffer = String::new();
    prometheus_client::encoding::text::encode(&mut buffer, &registry).unwrap();
    println!("{}", buffer);
}
```

### 5.3 Tipos de Métricas

```rust
use prometheus_client::metrics::{counter::Counter, gauge::Gauge, histogram::Histogram};

// Counter: solo incrementa (requests totales)
let requests = Counter::default();
requests.inc();

// Gauge: puede subir/bajar (conexiones activas)
let connections = Gauge::default();
connections.inc();
connections.dec();
connections.set(42);

// Histogram: distribución (latencias)
let latency = Histogram::new([0.001, 0.01, 0.1, 1.0].into_iter());
latency.observe(0.05);
```

### 5.4 Endpoint de Métricas

```rust
use prometheus_client::encoding::text::encode;
use prometheus_client::registry::Registry;
use std::sync::{Arc, Mutex};
use warp::Filter;

#[tokio::main]
async fn main() {
    let registry = Arc::new(Mutex::new(Registry::default()));

    let metrics_route = warp::path("metrics")
        .map(move || {
            let reg = registry.lock().unwrap();
            let mut buffer = String::new();
            encode(&mut buffer, &reg).unwrap();
            buffer
        });

    warp::serve(metrics_route).run(([127, 0, 0, 1], 9090)).await;
}
```

### 5.5 Métricas en ztunnel

```rust,ignore
// ztunnel expone métricas core
pub struct Metrics {
    pub connections_opened: Family<ConnectionLabels, Counter>,
    pub connections_closed: Family<ConnectionLabels, Counter>,
    pub bytes_sent: Family<ConnectionLabels, Counter>,
    pub bytes_recv: Family<ConnectionLabels, Counter>,
}

impl Metrics {
    pub fn record_connection_open(&self, labels: &ConnectionLabels) {
        self.connections_opened.get_or_create(labels).inc();
    }
}
```

**Métricas disponibles** (puerto 15020):

- `istio_tcp_connections_opened_total`
- `istio_tcp_connections_closed_total`
- `istio_tcp_sent_bytes_total`
- `istio_tcp_received_bytes_total`

**Fuente**: [ztunnel/src/metrics](https://github.com/istio/ztunnel/tree/master/src/metrics)

---

## Ejercicios Guiados

### Ejercicio 1: Test Suite Completa

```rust
// src/calculator.rs
pub struct Calculator;

impl Calculator {
    pub fn add(&self, a: i32, b: i32) -> i32 {
        a + b
    }

    pub fn divide(&self, a: i32, b: i32) -> Result<i32, String> {
        if b == 0 {
            Err("Division by zero".to_string())
        } else {
            Ok(a / b)
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        let calc = Calculator;
        assert_eq!(calc.add(2, 2), 4);
    }

    #[test]
    fn test_divide_success() {
        let calc = Calculator;
        assert_eq!(calc.divide(10, 2), Ok(5));
    }

    #[test]
    fn test_divide_by_zero() {
        let calc = Calculator;
        assert!(calc.divide(10, 0).is_err());
    }
}
```

### Ejercicio 2: Servicio con Tracing

```rust
use tracing::{info, instrument};
use tracing_subscriber;

#[instrument]
async fn fetch_data(id: u64) -> String {
    info!("Fetching from database");
    format!("Data for {}", id)
}

#[instrument]
async fn process_request(user_id: u64) {
    info!("Starting request processing");

    let data = fetch_data(user_id).await;

    info!(data_len = data.len(), "Processing complete");
}

#[tokio::main]
async fn main() {
    tracing_subscriber::fmt::init();

    process_request(42).await;
}
```

---

## Autoevaluación

- [ ] Escribir unit, integration y doc tests
- [ ] Testear código async con tokio::test
- [ ] Crear mocks para dependencias externas
- [ ] Usar proptest para property-based testing
- [ ] Instrumentar código con tracing
- [ ] Generar métricas Prometheus
- [ ] Entender estructura de tests en ztunnel

---

## Fuentes Citadas

1. **Rust Book - Testing**. [doc.rust-lang.org/book/ch11-00-testing.html](https://doc.rust-lang.org/book/ch11-00-testing.html)
2. **tokio::test**. [docs.rs/tokio/latest/tokio/attr.test.html](https://docs.rs/tokio/latest/tokio/attr.test.html)
3. **proptest**. [docs.rs/proptest/](https://docs.rs/proptest/)
4. **tracing**. [docs.rs/tracing/](https://docs.rs/tracing/)
5. **prometheus-client**. [docs.rs/prometheus-client/](https://docs.rs/prometheus-client/)
6. **ztunnel/src/metrics**. [github.com/istio/ztunnel/tree/master/src/metrics](https://github.com/istio/ztunnel/tree/master/src/metrics)

---

[← Anterior: Networking & I/O](./04-networking-io.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Performance & Security →](./06-performance-security.md)
