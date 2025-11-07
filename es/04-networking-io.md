# Módulo 04: Networking e I/O en Rust

[← Anterior: Async Rust](./03-async-rust.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Testing & Observability →](./05-testing-observability.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Implementar** servidores y clientes TCP/UDP con Tokio
2. **Configurar** TLS y mTLS con rustls para comunicaciones seguras
3. **Serializar/deserializar** datos con Serde (JSON, YAML)
4. **Trabajar** con Protocol Buffers usando prost
5. **Crear** servicios gRPC con tonic
6. **Manejar** HTTP/2 y el método CONNECT (base de HBONE)
7. **Reconocer** estos patrones en el código de networking de ztunnel

**Duración estimada**: 6-8 horas

**Prerequisito**: Módulo 03 (Async Rust)

---

## 1. TCP con Tokio

### 1.1 Servidor TCP Básico

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt};

async fn handle_connection(mut socket: TcpStream, addr: std::net::SocketAddr) {
    let mut buffer = [0; 1024];

    loop {
        match socket.read(&mut buffer).await {
            Ok(0) => {
                println!("Cliente {} desconectado", addr);
                break;
            }
            Ok(n) => {
                println!("Recibidos {} bytes de {}", n, addr);

                // Echo de vuelta
                if socket.write_all(&buffer[..n]).await.is_err() {
                    println!("Error escribiendo a {}", addr);
                    break;
                }
            }
            Err(e) => {
                println!("Error leyendo de {}: {}", addr, e);
                break;
            }
        }
    }
}

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").await.unwrap();
    println!("Servidor escuchando en 127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await.unwrap();
        println!("Nueva conexión de: {}", addr);

        // Spawn task para cada conexión
        tokio::spawn(handle_connection(socket, addr));
    }
}
```

**Fuente**: [Tokio - TCP](https://tokio.rs/tokio/tutorial/io)

### 1.2 Cliente TCP

```rust
use tokio::net::TcpStream;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() {
    let mut stream = TcpStream::connect("127.0.0.1:8080").await.unwrap();
    println!("Conectado a servidor");

    // Enviar datos
    stream.write_all(b"Hello, server!").await.unwrap();

    // Leer respuesta
    let mut buffer = [0; 1024];
    let n = stream.read(&mut buffer).await.unwrap();

    println!("Respuesta: {}", String::from_utf8_lossy(&buffer[..n]));
}
```

### 1.3 Traits Async I/O

```rust
use tokio::io::{AsyncRead, AsyncWrite, AsyncReadExt, AsyncWriteExt};

// AsyncReadExt proporciona métodos de extensión
async fn read_exact_bytes<R: AsyncRead + Unpin>(reader: &mut R, n: usize) -> Vec<u8> {
    let mut buffer = vec![0; n];
    reader.read_exact(&mut buffer).await.unwrap();
    buffer
}

// AsyncWriteExt proporciona métodos de extensión
async fn write_string<W: AsyncWrite + Unpin>(writer: &mut W, s: &str) {
    writer.write_all(s.as_bytes()).await.unwrap();
}
```

**Traits clave**:

- `AsyncRead`: Lectura async
- `AsyncWrite`: Escritura async
- `AsyncBufRead`: Lectura con buffer (líneas, etc.)

---

## 2. UDP con Tokio

### 2.1 Servidor UDP

```rust
use tokio::net::UdpSocket;

#[tokio::main]
async fn main() {
    let socket = UdpSocket::bind("127.0.0.1:8080").await.unwrap();
    println!("Servidor UDP en 127.0.0.1:8080");

    let mut buffer = [0; 1024];

    loop {
        let (len, addr) = socket.recv_from(&mut buffer).await.unwrap();
        println!("Recibidos {} bytes de {}", len, addr);

        // Echo de vuelta
        socket.send_to(&buffer[..len], addr).await.unwrap();
    }
}
```

### 2.2 Cliente UDP

```rust
use tokio::net::UdpSocket;

#[tokio::main]
async fn main() {
    let socket = UdpSocket::bind("0.0.0.0:0").await.unwrap();
    socket.connect("127.0.0.1:8080").await.unwrap();

    socket.send(b"Hello, UDP!").await.unwrap();

    let mut buffer = [0; 1024];
    let n = socket.recv(&mut buffer).await.unwrap();

    println!("Respuesta: {}", String::from_utf8_lossy(&buffer[..n]));
}
```

### 2.3 UDP en ztunnel (DNS)

```rust,ignore
// ztunnel usa UDP para DNS proxy (puerto 15053)
use tokio::net::UdpSocket;

async fn dns_proxy() -> Result<()> {
    let socket = UdpSocket::bind("127.0.0.1:15053").await?;

    loop {
        let (len, addr) = socket.recv_from(&mut buffer).await?;

        // Forward a upstream DNS
        let response = forward_dns_query(&buffer[..len]).await?;

        socket.send_to(&response, addr).await?;
    }
}
```

**Fuente**: [ztunnel/src/dns](https://github.com/istio/ztunnel/tree/master/src/dns)

---

## 3. TLS con rustls

### 3.1 ¿Por Qué rustls?

**rustls** es una implementación TLS en Rust puro (no OpenSSL).

**Ventajas**:

- Memory-safe (sin C/C++)
- Moderno (TLS 1.2 y 1.3 solamente)
- Configurable (crypto providers: ring, aws-lc, boring)
- Sin dependencias pesadas

**Fuente**: [rustls](https://docs.rs/rustls/)

### 3.2 Servidor TLS

```rust
use tokio::net::TcpListener;
use tokio_rustls::{TlsAcceptor, rustls};
use std::sync::Arc;
use std::fs::File;
use std::io::BufReader;

#[tokio::main]
async fn main() {
    // Cargar certificado y key
    let certs = load_certs("cert.pem");
    let key = load_private_key("key.pem");

    // Configurar TLS
    let config = rustls::ServerConfig::builder()
        .with_no_client_auth()
        .with_single_cert(certs, key)
        .unwrap();

    let acceptor = TlsAcceptor::from(Arc::new(config));

    let listener = TcpListener::bind("127.0.0.1:8443").await.unwrap();
    println!("Servidor TLS en 127.0.0.1:8443");

    loop {
        let (stream, addr) = listener.accept().await.unwrap();
        let acceptor = acceptor.clone();

        tokio::spawn(async move {
            match acceptor.accept(stream).await {
                Ok(tls_stream) => {
                    println!("Conexión TLS de {}", addr);
                    // Usar tls_stream como TcpStream
                }
                Err(e) => println!("Error TLS: {}", e),
            }
        });
    }
}

fn load_certs(path: &str) -> Vec<rustls::pki_types::CertificateDer<'static>> {
    let file = File::open(path).unwrap();
    let mut reader = BufReader::new(file);
    rustls_pemfile::certs(&mut reader)
        .map(|result| result.unwrap())
        .collect()
}

fn load_private_key(path: &str) -> rustls::pki_types::PrivateKeyDer<'static> {
    let file = File::open(path).unwrap();
    let mut reader = BufReader::new(file);
    rustls_pemfile::private_key(&mut reader).unwrap().unwrap()
}
```

**Dependencias** (Cargo.toml):

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-rustls = "0.26"
rustls = "0.23"
rustls-pemfile = "2"
```

### 3.3 Cliente TLS

```rust
use tokio::net::TcpStream;
use tokio_rustls::{TlsConnector, rustls};
use std::sync::Arc;

#[tokio::main]
async fn main() {
    let config = rustls::ClientConfig::builder()
        .with_root_certificates(rustls::RootCertStore::empty())  // Usar sistema
        .with_no_client_auth();

    let connector = TlsConnector::from(Arc::new(config));

    let stream = TcpStream::connect("example.com:443").await.unwrap();
    let domain = rustls::pki_types::ServerName::try_from("example.com").unwrap();

    let tls_stream = connector.connect(domain, stream).await.unwrap();
    println!("Conexión TLS establecida");

    // Usar tls_stream
}
```

### 3.4 mTLS (Mutual TLS)

En mTLS, **tanto cliente como servidor** presentan certificados.

**Servidor mTLS**:

```rust,ignore
use rustls::server::WebPkiClientVerifier;

let client_cert_verifier = WebPkiClientVerifier::builder(root_store.into())
    .build()
    .unwrap();

let config = rustls::ServerConfig::builder()
    .with_client_cert_verifier(client_cert_verifier)  // Requiere cert cliente
    .with_single_cert(server_certs, server_key)
    .unwrap();
```

**Cliente mTLS**:

```rust,ignore
let config = rustls::ClientConfig::builder()
    .with_root_certificates(root_store)
    .with_client_auth_cert(client_certs, client_key)  // Presenta cert
    .unwrap();
```

### 3.5 mTLS en ztunnel

```rust,ignore
// ztunnel usa mTLS para HBONE
// Cliente presenta certificado de source workload
// Servidor valida certificado contra Istio CA

use rustls::ServerConfig;

fn build_server_config(
    cert: Certificate,
    key: PrivateKey,
    ca_certs: Vec<Certificate>,
) -> ServerConfig {
    let client_verifier = WebPkiClientVerifier::builder(ca_certs.into())
        .build()
        .unwrap();

    ServerConfig::builder()
        .with_client_cert_verifier(client_verifier)
        .with_single_cert(vec![cert], key)
        .unwrap()
}
```

**Fuente**: [ztunnel/src/identity](https://github.com/istio/ztunnel/tree/master/src/identity)

---

## 4. Serialización con Serde

### 4.1 Serde Básico

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct Config {
    host: String,
    port: u16,
    tls_enabled: bool,
}

fn main() {
    let config = Config {
        host: "localhost".to_string(),
        port: 8080,
        tls_enabled: true,
    };

    // Serializar a JSON
    let json = serde_json::to_string(&config).unwrap();
    println!("JSON: {}", json);

    // Deserializar de JSON
    let parsed: Config = serde_json::from_str(&json).unwrap();
    println!("Parsed: {:?}", parsed);
}
```

**Dependencias**:

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### 4.2 Serde con YAML

```rust
use serde::{Serialize, Deserialize};
use serde_yaml;

#[derive(Serialize, Deserialize, Debug)]
struct ServiceConfig {
    name: String,
    endpoints: Vec<String>,
}

fn main() {
    let config = ServiceConfig {
        name: "my-service".to_string(),
        endpoints: vec!["http://a.com".to_string(), "http://b.com".to_string()],
    };

    // YAML
    let yaml = serde_yaml::to_string(&config).unwrap();
    println!("{}", yaml);

    let parsed: ServiceConfig = serde_yaml::from_str(&yaml).unwrap();
    println!("{:?}", parsed);
}
```

### 4.3 Atributos de Serde

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct User {
    #[serde(rename = "user_name")]
    name: String,

    #[serde(skip_serializing_if = "Option::is_none")]
    email: Option<String>,

    #[serde(default)]
    active: bool,

    #[serde(skip)]
    password_hash: String,
}
```

**Atributos comunes**:

- `rename`: Cambia nombre del campo en serialización
- `skip`: No serializa/deserializa el campo
- `default`: Usa Default::default() si falta
- `skip_serializing_if`: Omite si cumple condición

**Fuente**: [Serde Attributes](https://serde.rs/attributes.html)

### 4.4 Serde en ztunnel

```rust,ignore
// ztunnel usa Serde para config
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Config {
    pub xds_address: Option<String>,
    pub fake_ca: bool,
    pub local_xds_path: Option<String>,
    // ...
}
```

**Fuente**: [ztunnel/src/config.rs](https://github.com/istio/ztunnel/blob/master/src/config.rs)

---

## 5. Protocol Buffers con prost

### 5.1 Definir .proto

```proto
// person.proto
syntax = "proto3";

package tutorial;

message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
}
```

### 5.2 Generar Código Rust

**build.rs**:

```rust
fn main() {
    prost_build::compile_protos(&["src/person.proto"], &["src/"]).unwrap();
}
```

**Cargo.toml**:

```toml
[dependencies]
prost = "0.13"

[build-dependencies]
prost-build = "0.13"
```

**Uso**:

```rust
// El código se genera en target/
include!(concat!(env!("OUT_DIR"), "/tutorial.rs"));

fn main() {
    let person = Person {
        name: "Alice".to_string(),
        id: 42,
        email: "alice@example.com".to_string(),
    };

    // Serializar
    use prost::Message;
    let mut buf = Vec::new();
    person.encode(&mut buf).unwrap();

    // Deserializar
    let decoded = Person::decode(&buf[..]).unwrap();
    println!("{:?}", decoded);
}
```

**Fuente**: [prost](https://docs.rs/prost/)

### 5.3 Protobuf en ztunnel

```rust,ignore
// ztunnel usa protobuf para XDS
// Definiciones en proto/

// proto/workload.proto (simplificado)
message Workload {
  string uid = 1;
  string name = 2;
  string namespace = 3;
  repeated bytes addresses = 4;
  // ...
}
```

**Generación** (build.rs):

```rust,ignore
fn main() {
    tonic_build::configure()
        .compile(&["proto/workload.proto"], &["proto/"])
        .unwrap();
}
```

**Fuente**: [ztunnel/proto](https://github.com/istio/ztunnel/tree/master/proto)

---

## 6. gRPC con tonic

### 6.1 Definir Servicio

```proto
// hello.proto
syntax = "proto3";

package hello;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

### 6.2 Servidor gRPC

**build.rs**:

```rust
fn main() {
    tonic_build::compile_protos("proto/hello.proto").unwrap();
}
```

**Servidor**:

```rust
use tonic::{transport::Server, Request, Response, Status};

pub mod hello {
    tonic::include_proto!("hello");
}

use hello::greeter_server::{Greeter, GreeterServer};
use hello::{HelloRequest, HelloReply};

#[derive(Default)]
pub struct MyGreeter {}

#[tonic::async_trait]
impl Greeter for MyGreeter {
    async fn say_hello(
        &self,
        request: Request<HelloRequest>,
    ) -> Result<Response<HelloReply>, Status> {
        let name = request.into_inner().name;
        let reply = HelloReply {
            message: format!("Hello, {}!", name),
        };
        Ok(Response::new(reply))
    }
}

#[tokio::main]
async fn main() {
    let addr = "127.0.0.1:50051".parse().unwrap();
    let greeter = MyGreeter::default();

    println!("Servidor gRPC en {}", addr);

    Server::builder()
        .add_service(GreeterServer::new(greeter))
        .serve(addr)
        .await
        .unwrap();
}
```

### 6.3 Cliente gRPC

```rust
use hello::greeter_client::GreeterClient;
use hello::HelloRequest;

pub mod hello {
    tonic::include_proto!("hello");
}

#[tokio::main]
async fn main() {
    let mut client = GreeterClient::connect("http://127.0.0.1:50051")
        .await
        .unwrap();

    let request = tonic::Request::new(HelloRequest {
        name: "Alice".to_string(),
    });

    let response = client.say_hello(request).await.unwrap();
    println!("Respuesta: {}", response.into_inner().message);
}
```

**Fuente**: [tonic](https://docs.rs/tonic/)

### 6.4 gRPC en ztunnel (XDS)

```rust,ignore
// ztunnel usa gRPC para comunicación con Istiod (XDS API)
use tonic::transport::Channel;

pub struct AdsClient {
    client: AggregatedDiscoveryServiceClient<Channel>,
}

impl AdsClient {
    pub async fn new(address: String) -> Result<Self> {
        let channel = Channel::from_shared(address)?
            .connect()
            .await?;

        let client = AggregatedDiscoveryServiceClient::new(channel);

        Ok(AdsClient { client })
    }

    pub async fn stream_resources(&mut self) -> Result<()> {
        let stream = self.client
            .delta_aggregated_resources(request_stream)
            .await?;
        // Procesar updates
    }
}
```

**Fuente**: [ztunnel/src/xds/client.rs](https://github.com/istio/ztunnel/blob/master/src/xds/client.rs)

---

## 7. HTTP/2 con hyper

### 7.1 HTTP/2 CONNECT

HBONE usa HTTP/2 CONNECT para tunelling.

```rust
use hyper::{Body, Method, Request, Response, Server};
use hyper::service::{make_service_fn, service_fn};
use tokio::net::TcpStream;

async fn handle_connect(req: Request<Body>) -> Result<Response<Body>, hyper::Error> {
    if req.method() == Method::CONNECT {
        let uri = req.uri().to_string();
        println!("CONNECT request to {}", uri);

        // Upgrade a raw connection
        tokio::spawn(async move {
            match hyper::upgrade::on(req).await {
                Ok(upgraded) => {
                    // 'upgraded' es un TcpStream-like
                    // Aquí se tunela tráfico
                    println!("Upgraded connection");
                }
                Err(e) => println!("Upgrade error: {}", e),
            }
        });

        Ok(Response::new(Body::empty()))
    } else {
        Ok(Response::new(Body::from("Only CONNECT supported")))
    }
}

#[tokio::main]
async fn main() {
    let make_svc = make_service_fn(|_conn| async {
        Ok::<_, hyper::Error>(service_fn(handle_connect))
    });

    let addr = ([127, 0, 0, 1], 8080).into();
    let server = Server::bind(&addr).serve(make_svc);

    println!("Listening on http://{}", addr);
    server.await.unwrap();
}
```

**Fuente**: [hyper - Upgrades](https://hyper.rs/guides/1/server/upgrades/)

### 7.2 HBONE en ztunnel

```rust,ignore
// Estructura simplificada del CONNECT en ztunnel
use hyper::{Request, Body, Method};

async fn handle_hbone_connect(req: Request<Body>) -> Result<Response<Body>, Error> {
    if req.method() != Method::CONNECT {
        return Err(Error::InvalidMethod);
    }

    // Extraer destination del URI
    let uri = req.uri();
    let destination = parse_connect_authority(uri)?;

    // Validar certificado cliente (mTLS)
    let client_identity = extract_client_identity(&req)?;

    // RBAC check
    authorize_connection(&client_identity, &destination)?;

    // Upgrade connection
    let upgraded = hyper::upgrade::on(req).await?;

    // Establecer conexión al destino real
    let target_stream = TcpStream::connect(&destination).await?;

    // Bidirectional copy
    tokio::io::copy_bidirectional(&mut upgraded, &mut target_stream).await?;

    Ok(Response::new(Body::empty()))
}
```

**Fuente**: [ztunnel/src/proxy/inbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/inbound.rs)

---

## Ejercicios Guiados

### Ejercicio 1: HTTP Client con TLS

```rust
use tokio::net::TcpStream;
use tokio_rustls::{TlsConnector, rustls};
use tokio::io::{AsyncWriteExt, AsyncReadExt};
use std::sync::Arc;

#[tokio::main]
async fn main() {
    // Root certs del sistema
    let mut root_store = rustls::RootCertStore::empty();
    root_store.extend(webpki_roots::TLS_SERVER_ROOTS.iter().cloned());

    let config = rustls::ClientConfig::builder()
        .with_root_certificates(root_store)
        .with_no_client_auth();

    let connector = TlsConnector::from(Arc::new(config));

    // Conectar a example.com:443
    let stream = TcpStream::connect("example.com:443").await.unwrap();
    let domain = rustls::pki_types::ServerName::try_from("example.com").unwrap();
    let mut tls_stream = connector.connect(domain, stream).await.unwrap();

    // HTTP request
    let request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
    tls_stream.write_all(request.as_bytes()).await.unwrap();

    // Leer respuesta
    let mut buffer = Vec::new();
    tls_stream.read_to_end(&mut buffer).await.unwrap();

    println!("{}", String::from_utf8_lossy(&buffer));
}
```

**Dependencia adicional**:

```toml
webpki-roots = "0.26"
```

### Ejercicio 2: Configuración con Serde

```rust
use serde::{Deserialize, Serialize};
use std::fs;

#[derive(Serialize, Deserialize, Debug)]
struct ServerConfig {
    listen_addr: String,
    tls: TlsConfig,
    limits: Limits,
}

#[derive(Serialize, Deserialize, Debug)]
struct TlsConfig {
    enabled: bool,
    cert_path: String,
    key_path: String,
}

#[derive(Serialize, Deserialize, Debug)]
struct Limits {
    max_connections: usize,
    timeout_seconds: u64,
}

fn main() {
    // Crear config
    let config = ServerConfig {
        listen_addr: "127.0.0.1:8443".to_string(),
        tls: TlsConfig {
            enabled: true,
            cert_path: "/etc/certs/server.pem".to_string(),
            key_path: "/etc/certs/server-key.pem".to_string(),
        },
        limits: Limits {
            max_connections: 1000,
            timeout_seconds: 30,
        },
    };

    // Guardar como YAML
    let yaml = serde_yaml::to_string(&config).unwrap();
    fs::write("config.yaml", yaml).unwrap();

    // Leer de YAML
    let yaml_str = fs::read_to_string("config.yaml").unwrap();
    let loaded: ServerConfig = serde_yaml::from_str(&yaml_str).unwrap();

    println!("{:#?}", loaded);
}
```

---

## Desafío Final: Proxy TCP con TLS

Implementa un proxy TCP que:

1. Acepta conexiones TLS en puerto 8443
2. Forwarda tráfico a destino sin TLS (puerto 80)
3. Logs de conexiones
4. Manejo de errores robusto

**Especificaciones**:

- Cliente → Proxy (TLS) → Servidor (plaintext)
- Usa rustls para TLS
- Tokio para async I/O
- Graceful shutdown

---

## Errores Comunes

### 1. No usar AsyncReadExt/AsyncWriteExt

```rust
use tokio::net::TcpStream;

async fn bad(stream: &mut TcpStream) {
    let mut buf = [0; 1024];
    // stream.read(&mut buf);  // Error: read() no existe en TcpStream
}

// ✅ Correcto
use tokio::io::AsyncReadExt;

async fn good(stream: &mut TcpStream) {
    let mut buf = [0; 1024];
    stream.read(&mut buf).await.unwrap();  // OK
}
```

### 2. Olvidar feature flags de Serde

```toml
# ❌ Mal
[dependencies]
serde = "1"

# ✅ Bien
[dependencies]
serde = { version = "1", features = ["derive"] }
```

### 3. Certificados inválidos en TLS

```rust
// Verificar que paths de certificados son correctos
let cert_file = File::open("cert.pem").expect("cert.pem not found");
let key_file = File::open("key.pem").expect("key.pem not found");
```

---

## Autoevaluación

- [ ] Implementar servidor y cliente TCP/UDP con Tokio
- [ ] Configurar TLS server/client con rustls
- [ ] Entender diferencia entre TLS y mTLS
- [ ] Serializar/deserializar con Serde (JSON, YAML)
- [ ] Usar Protocol Buffers con prost
- [ ] Crear servicio gRPC básico con tonic
- [ ] Comprender HTTP/2 CONNECT (base de HBONE)

---

## Fuentes Citadas

1. **Tokio - TCP**. [tokio.rs/tokio/tutorial/io](https://tokio.rs/tokio/tutorial/io)
2. **rustls Documentation**. [docs.rs/rustls/](https://docs.rs/rustls/)
3. **Serde**. [serde.rs](https://serde.rs)
4. **prost**. [docs.rs/prost/](https://docs.rs/prost/)
5. **tonic**. [docs.rs/tonic/](https://docs.rs/tonic/)
6. **hyper - Upgrades**. [hyper.rs/guides/1/server/upgrades/](https://hyper.rs/guides/1/server/upgrades/)
7. **ztunnel/src/proxy**. [github.com/istio/ztunnel/tree/master/src/proxy](https://github.com/istio/ztunnel/tree/master/src/proxy)

---

[← Anterior: Async Rust](./03-async-rust.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Testing & Observability →](./05-testing-observability.md)
