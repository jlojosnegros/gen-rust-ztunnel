# Module 04: Networking and I/O in Rust

[← Previous: Async Rust](./03-async-rust.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Testing & Observability →](./05-testing-observability.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Implement** TCP/UDP servers and clients with Tokio
2. **Configure** TLS and mTLS with rustls for secure communications
3. **Serialize/deserialize** data with Serde (JSON, YAML)
4. **Work** with Protocol Buffers using prost
5. **Create** gRPC services with tonic
6. **Handle** HTTP/2 and the CONNECT method (HBONE foundation)
7. **Recognize** these patterns in ztunnel's networking code

**Estimated duration**: 6-8 hours

**Prerequisite**: Module 03 (Async Rust)

---

## 1. TCP with Tokio

### 1.1 Basic TCP Server

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt};

async fn handle_connection(mut socket: TcpStream, addr: std::net::SocketAddr) {
    let mut buffer = [0; 1024];

    loop {
        match socket.read(&mut buffer).await {
            Ok(0) => {
                println!("Client {} disconnected", addr);
                break;
            }
            Ok(n) => {
                println!("Received {} bytes from {}", n, addr);

                // Echo back
                if socket.write_all(&buffer[..n]).await.is_err() {
                    println!("Error writing to {}", addr);
                    break;
                }
            }
            Err(e) => {
                println!("Error reading from {}: {}", addr, e);
                break;
            }
        }
    }
}

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").await.unwrap();
    println!("Server listening on 127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await.unwrap();
        println!("New connection from: {}", addr);

        // Spawn task for each connection
        tokio::spawn(handle_connection(socket, addr));
    }
}
```

**Source**: [Tokio - TCP](https://tokio.rs/tokio/tutorial/io)

### 1.2 TCP Client

```rust
use tokio::net::TcpStream;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() {
    let mut stream = TcpStream::connect("127.0.0.1:8080").await.unwrap();
    println!("Connected to server");

    // Send data
    stream.write_all(b"Hello, server!").await.unwrap();

    // Read response
    let mut buffer = [0; 1024];
    let n = stream.read(&mut buffer).await.unwrap();

    println!("Response: {}", String::from_utf8_lossy(&buffer[..n]));
}
```

### 1.3 Async I/O Traits

```rust
use tokio::io::{AsyncRead, AsyncWrite, AsyncReadExt, AsyncWriteExt};

// AsyncReadExt provides extension methods
async fn read_exact_bytes<R: AsyncRead + Unpin>(reader: &mut R, n: usize) -> Vec<u8> {
    let mut buffer = vec![0; n];
    reader.read_exact(&mut buffer).await.unwrap();
    buffer
}

// AsyncWriteExt provides extension methods
async fn write_string<W: AsyncWrite + Unpin>(writer: &mut W, s: &str) {
    writer.write_all(s.as_bytes()).await.unwrap();
}
```

**Key traits**:

- `AsyncRead`: Async reading
- `AsyncWrite`: Async writing
- `AsyncBufRead`: Buffered reading (lines, etc.)

---

## 2. UDP with Tokio

### 2.1 UDP Server

```rust
use tokio::net::UdpSocket;

#[tokio::main]
async fn main() {
    let socket = UdpSocket::bind("127.0.0.1:8080").await.unwrap();
    println!("UDP server on 127.0.0.1:8080");

    let mut buffer = [0; 1024];

    loop {
        let (len, addr) = socket.recv_from(&mut buffer).await.unwrap();
        println!("Received {} bytes from {}", len, addr);

        // Echo back
        socket.send_to(&buffer[..len], addr).await.unwrap();
    }
}
```

### 2.2 UDP Client

```rust
use tokio::net::UdpSocket;

#[tokio::main]
async fn main() {
    let socket = UdpSocket::bind("0.0.0.0:0").await.unwrap();
    socket.connect("127.0.0.1:8080").await.unwrap();

    socket.send(b"Hello, UDP!").await.unwrap();

    let mut buffer = [0; 1024];
    let n = socket.recv(&mut buffer).await.unwrap();

    println!("Response: {}", String::from_utf8_lossy(&buffer[..n]));
}
```

### 2.3 UDP in ztunnel (DNS)

```rust,ignore
// ztunnel uses UDP for DNS proxy (port 15053)
use tokio::net::UdpSocket;

async fn dns_proxy() -> Result<()> {
    let socket = UdpSocket::bind("127.0.0.1:15053").await?;

    loop {
        let (len, addr) = socket.recv_from(&mut buffer).await?;

        // Forward to upstream DNS
        let response = forward_dns_query(&buffer[..len]).await?;

        socket.send_to(&response, addr).await?;
    }
}
```

**Source**: [ztunnel/src/dns](https://github.com/istio/ztunnel/tree/master/src/dns)

---

## 3. TLS with rustls

### 3.1 Why rustls?

**rustls** is a pure-Rust TLS implementation (not OpenSSL).

**Advantages**:

- Memory-safe (no C/C++)
- Modern (TLS 1.2 and 1.3 only)
- Configurable (crypto providers: ring, aws-lc, boring)
- No heavy dependencies

**Source**: [rustls](https://docs.rs/rustls/)

### 3.2 TLS Server

```rust
use tokio::net::TcpListener;
use tokio_rustls::{TlsAcceptor, rustls};
use std::sync::Arc;
use std::fs::File;
use std::io::BufReader;

#[tokio::main]
async fn main() {
    // Load certificate and key
    let certs = load_certs("cert.pem");
    let key = load_private_key("key.pem");

    // Configure TLS
    let config = rustls::ServerConfig::builder()
        .with_no_client_auth()
        .with_single_cert(certs, key)
        .unwrap();

    let acceptor = TlsAcceptor::from(Arc::new(config));

    let listener = TcpListener::bind("127.0.0.1:8443").await.unwrap();
    println!("TLS server on 127.0.0.1:8443");

    loop {
        let (stream, addr) = listener.accept().await.unwrap();
        let acceptor = acceptor.clone();

        tokio::spawn(async move {
            match acceptor.accept(stream).await {
                Ok(tls_stream) => {
                    println!("TLS connection from {}", addr);
                    // Use tls_stream like TcpStream
                }
                Err(e) => println!("TLS error: {}", e),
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

**Dependencies** (Cargo.toml):

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-rustls = "0.26"
rustls = "0.23"
rustls-pemfile = "2"
```

### 3.3 TLS Client

```rust
use tokio::net::TcpStream;
use tokio_rustls::{TlsConnector, rustls};
use std::sync::Arc;

#[tokio::main]
async fn main() {
    let config = rustls::ClientConfig::builder()
        .with_root_certificates(rustls::RootCertStore::empty())  // Use system
        .with_no_client_auth();

    let connector = TlsConnector::from(Arc::new(config));

    let stream = TcpStream::connect("example.com:443").await.unwrap();
    let domain = rustls::pki_types::ServerName::try_from("example.com").unwrap();

    let tls_stream = connector.connect(domain, stream).await.unwrap();
    println!("TLS connection established");

    // Use tls_stream
}
```

### 3.4 mTLS (Mutual TLS)

In mTLS, **both client and server** present certificates.

**mTLS Server**:

```rust,ignore
use rustls::server::WebPkiClientVerifier;

let client_cert_verifier = WebPkiClientVerifier::builder(root_store.into())
    .build()
    .unwrap();

let config = rustls::ServerConfig::builder()
    .with_client_cert_verifier(client_cert_verifier)  // Require client cert
    .with_single_cert(server_certs, server_key)
    .unwrap();
```

**mTLS Client**:

```rust,ignore
let config = rustls::ClientConfig::builder()
    .with_root_certificates(root_store)
    .with_client_auth_cert(client_certs, client_key)  // Present cert
    .unwrap();
```

### 3.5 mTLS in ztunnel

```rust,ignore
// ztunnel uses mTLS for HBONE
// Client presents source workload certificate
// Server validates certificate against Istio CA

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

**Source**: [ztunnel/src/identity](https://github.com/istio/ztunnel/tree/master/src/identity)

---

## 4. Serialization with Serde

### 4.1 Basic Serde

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

    // Serialize to JSON
    let json = serde_json::to_string(&config).unwrap();
    println!("JSON: {}", json);

    // Deserialize from JSON
    let parsed: Config = serde_json::from_str(&json).unwrap();
    println!("Parsed: {:?}", parsed);
}
```

**Dependencies**:

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### 4.2 Serde with YAML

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

### 4.3 Serde Attributes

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

**Common attributes**:

- `rename`: Change field name in serialization
- `skip`: Don't serialize/deserialize field
- `default`: Use Default::default() if missing
- `skip_serializing_if`: Omit if condition met

**Source**: [Serde Attributes](https://serde.rs/attributes.html)

### 4.4 Serde in ztunnel

```rust,ignore
// ztunnel uses Serde for config
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Config {
    pub xds_address: Option<String>,
    pub fake_ca: bool,
    pub local_xds_path: Option<String>,
    // ...
}
```

**Source**: [ztunnel/src/config.rs](https://github.com/istio/ztunnel/blob/master/src/config.rs)

---

## 5. Protocol Buffers with prost

### 5.1 Define .proto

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

### 5.2 Generate Rust Code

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

**Usage**:

```rust
// Code is generated in target/
include!(concat!(env!("OUT_DIR"), "/tutorial.rs"));

fn main() {
    let person = Person {
        name: "Alice".to_string(),
        id: 42,
        email: "alice@example.com".to_string(),
    };

    // Serialize
    use prost::Message;
    let mut buf = Vec::new();
    person.encode(&mut buf).unwrap();

    // Deserialize
    let decoded = Person::decode(&buf[..]).unwrap();
    println!("{:?}", decoded);
}
```

**Source**: [prost](https://docs.rs/prost/)

### 5.3 Protobuf in ztunnel

```rust,ignore
// ztunnel uses protobuf for XDS
// Definitions in proto/

// proto/workload.proto (simplified)
message Workload {
  string uid = 1;
  string name = 2;
  string namespace = 3;
  repeated bytes addresses = 4;
  // ...
}
```

**Generation** (build.rs):

```rust,ignore
fn main() {
    tonic_build::configure()
        .compile(&["proto/workload.proto"], &["proto/"])
        .unwrap();
}
```

**Source**: [ztunnel/proto](https://github.com/istio/ztunnel/tree/master/proto)

---

## 6. gRPC with tonic

### 6.1 Define Service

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

### 6.2 gRPC Server

**build.rs**:

```rust
fn main() {
    tonic_build::compile_protos("proto/hello.proto").unwrap();
}
```

**Server**:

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

    println!("gRPC server on {}", addr);

    Server::builder()
        .add_service(GreeterServer::new(greeter))
        .serve(addr)
        .await
        .unwrap();
}
```

### 6.3 gRPC Client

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
    println!("Response: {}", response.into_inner().message);
}
```

**Source**: [tonic](https://docs.rs/tonic/)

### 6.4 gRPC in ztunnel (XDS)

```rust,ignore
// ztunnel uses gRPC for communication with Istiod (XDS API)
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
        // Process updates
    }
}
```

**Source**: [ztunnel/src/xds/client.rs](https://github.com/istio/ztunnel/blob/master/src/xds/client.rs)

---

## 7. HTTP/2 with hyper

### 7.1 HTTP/2 CONNECT

HBONE uses HTTP/2 CONNECT for tunneling.

```rust
use hyper::{Body, Method, Request, Response, Server};
use hyper::service::{make_service_fn, service_fn};
use tokio::net::TcpStream;

async fn handle_connect(req: Request<Body>) -> Result<Response<Body>, hyper::Error> {
    if req.method() == Method::CONNECT {
        let uri = req.uri().to_string();
        println!("CONNECT request to {}", uri);

        // Upgrade to raw connection
        tokio::spawn(async move {
            match hyper::upgrade::on(req).await {
                Ok(upgraded) => {
                    // 'upgraded' is TcpStream-like
                    // Here traffic is tunneled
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

**Source**: [hyper - Upgrades](https://hyper.rs/guides/1/server/upgrades/)

### 7.2 HBONE in ztunnel

```rust,ignore
// Simplified CONNECT structure in ztunnel
use hyper::{Request, Body, Method};

async fn handle_hbone_connect(req: Request<Body>) -> Result<Response<Body>, Error> {
    if req.method() != Method::CONNECT {
        return Err(Error::InvalidMethod);
    }

    // Extract destination from URI
    let uri = req.uri();
    let destination = parse_connect_authority(uri)?;

    // Validate client certificate (mTLS)
    let client_identity = extract_client_identity(&req)?;

    // RBAC check
    authorize_connection(&client_identity, &destination)?;

    // Upgrade connection
    let upgraded = hyper::upgrade::on(req).await?;

    // Establish connection to real destination
    let target_stream = TcpStream::connect(&destination).await?;

    // Bidirectional copy
    tokio::io::copy_bidirectional(&mut upgraded, &mut target_stream).await?;

    Ok(Response::new(Body::empty()))
}
```

**Source**: [ztunnel/src/proxy/inbound.rs](https://github.com/istio/ztunnel/blob/master/src/proxy/inbound.rs)

---

## Guided Exercises

### Exercise 1: HTTP Client with TLS

```rust
use tokio::net::TcpStream;
use tokio_rustls::{TlsConnector, rustls};
use tokio::io::{AsyncWriteExt, AsyncReadExt};
use std::sync::Arc;

#[tokio::main]
async fn main() {
    // System root certs
    let mut root_store = rustls::RootCertStore::empty();
    root_store.extend(webpki_roots::TLS_SERVER_ROOTS.iter().cloned());

    let config = rustls::ClientConfig::builder()
        .with_root_certificates(root_store)
        .with_no_client_auth();

    let connector = TlsConnector::from(Arc::new(config));

    // Connect to example.com:443
    let stream = TcpStream::connect("example.com:443").await.unwrap();
    let domain = rustls::pki_types::ServerName::try_from("example.com").unwrap();
    let mut tls_stream = connector.connect(domain, stream).await.unwrap();

    // HTTP request
    let request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
    tls_stream.write_all(request.as_bytes()).await.unwrap();

    // Read response
    let mut buffer = Vec::new();
    tls_stream.read_to_end(&mut buffer).await.unwrap();

    println!("{}", String::from_utf8_lossy(&buffer));
}
```

**Additional dependency**:

```toml
webpki-roots = "0.26"
```

### Exercise 2: Configuration with Serde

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
    // Create config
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

    // Save as YAML
    let yaml = serde_yaml::to_string(&config).unwrap();
    fs::write("config.yaml", yaml).unwrap();

    // Read from YAML
    let yaml_str = fs::read_to_string("config.yaml").unwrap();
    let loaded: ServerConfig = serde_yaml::from_str(&yaml_str).unwrap();

    println!("{:#?}", loaded);
}
```

---

## Final Challenge: TCP Proxy with TLS

Implement a TCP proxy that:

1. Accepts TLS connections on port 8443
2. Forwards traffic to destination without TLS (port 80)
3. Connection logging
4. Robust error handling

**Specifications**:

- Client → Proxy (TLS) → Server (plaintext)
- Use rustls for TLS
- Tokio for async I/O
- Graceful shutdown

---

## Common Mistakes

### 1. Not Using AsyncReadExt/AsyncWriteExt

```rust
use tokio::net::TcpStream;

async fn bad(stream: &mut TcpStream) {
    let mut buf = [0; 1024];
    // stream.read(&mut buf);  // Error: read() doesn't exist on TcpStream
}

// ✅ Correct
use tokio::io::AsyncReadExt;

async fn good(stream: &mut TcpStream) {
    let mut buf = [0; 1024];
    stream.read(&mut buf).await.unwrap();  // OK
}
```

### 2. Forgetting Serde Feature Flags

```toml
# ❌ Bad
[dependencies]
serde = "1"

# ✅ Good
[dependencies]
serde = { version = "1", features = ["derive"] }
```

### 3. Invalid Certificates in TLS

```rust
// Verify certificate paths are correct
let cert_file = File::open("cert.pem").expect("cert.pem not found");
let key_file = File::open("key.pem").expect("key.pem not found");
```

---

## Self-Assessment

- [ ] Implement TCP/UDP server and client with Tokio
- [ ] Configure TLS server/client with rustls
- [ ] Understand difference between TLS and mTLS
- [ ] Serialize/deserialize with Serde (JSON, YAML)
- [ ] Use Protocol Buffers with prost
- [ ] Create basic gRPC service with tonic
- [ ] Understand HTTP/2 CONNECT (HBONE foundation)

---

## Cited Sources

1. **Tokio - TCP**. [tokio.rs/tokio/tutorial/io](https://tokio.rs/tokio/tutorial/io)
2. **rustls Documentation**. [docs.rs/rustls/](https://docs.rs/rustls/)
3. **Serde**. [serde.rs](https://serde.rs)
4. **prost**. [docs.rs/prost/](https://docs.rs/prost/)
5. **tonic**. [docs.rs/tonic/](https://docs.rs/tonic/)
6. **hyper - Upgrades**. [hyper.rs/guides/1/server/upgrades/](https://hyper.rs/guides/1/server/upgrades/)
7. **ztunnel/src/proxy**. [github.com/istio/ztunnel/tree/master/src/proxy](https://github.com/istio/ztunnel/tree/master/src/proxy)

---

[← Previous: Async Rust](./03-async-rust.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Testing & Observability →](./05-testing-observability.md)
