# Módulo 01: Fundamentos de Rust (Repaso Acelerado)

[← Volver al Roadmap](./00-roadmap.md) | [Siguiente: Ownership Deep Dive →](./02-ownership-deep-dive.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Comparar** traits de Rust con templates de C++ e interfaces de Go/Java
2. **Aplicar** pattern matching avanzado para control de flujo y destructuring
3. **Manejar errores** de forma idiomática con `Result`, `?`, `thiserror` y `anyhow`
4. **Organizar código** con módulos, visibility y paths
5. **Usar macros declarativas** básicas y entender cuándo aplicarlas
6. **Reconocer** estos patrones en el código de ztunnel

**Duración estimada**: 4-6 horas

**Prerequisito**: Conocimientos básicos de Rust (haber leído "The Rust Programming Language" cap. 1-13)

---

## 1. Traits: El Sistema de Tipos de Rust

### 1.1 Traits vs Templates (C++) vs Interfaces (Go/Java)

Los **traits** son el mecanismo de Rust para abstraer comportamiento compartido. Son similares pero distintos a templates de C++ e interfaces de Go/Java.

#### Comparación Conceptual

| Característica                 | Rust Traits                          | C++ Templates                | Go Interfaces  | Java Interfaces |
| ------------------------------ | ------------------------------------ | ---------------------------- | -------------- | --------------- |
| **Dispatch**                   | Estático (generics) o dinámico (dyn) | Estático                     | Dinámico       | Dinámico        |
| **Duck typing**                | No (explícito)                       | No                           | Sí (implícito) | No (explícito)  |
| **Monomorphization**           | Sí                                   | Sí                           | No             | No              |
| **Implementación por defecto** | Sí                                   | No (antes de C++20 concepts) | No             | Sí (Java 8+)    |
| **Coherencia**                 | Garantizada                          | N/A                          | N/A            | Garantizada     |

**Fuente**: [Rust Reference - Traits](https://doc.rust-lang.org/reference/items/traits.html)

#### Ejemplo: Trait básico

```rust
// Rust: Trait con método requerido y método con implementación por defecto
trait Summary {
    // Método requerido
    fn summarize_author(&self) -> String;

    // Método con implementación por defecto
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.summarize_author())
    }
}

struct Article {
    author: String,
    headline: String,
    content: String,
}

impl Summary for Article {
    fn summarize_author(&self) -> String {
        self.author.clone()
    }

    // summarize() se hereda, pero puede sobreescribirse
}

fn main() {
    let article = Article {
        author: String::from("John Doe"),
        headline: String::from("Rust Traits"),
        content: String::from("Traits are awesome..."),
    };

    println!("{}", article.summarize());
    // Output: (Read more from John Doe...)
}
```

#### Comparación con C++

```cpp
// C++: Template con concept (C++20)
template<typename T>
concept Summarizable = requires(T t) {
    { t.summarize_author() } -> std::convertible_to<std::string>;
};

template<Summarizable T>
std::string print_summary(const T& item) {
    return item.summarize();
}

// O sin concepts (C++17 y anterior): duck typing en tiempo de compilación
template<typename T>
std::string print_summary(const T& item) {
    return item.summarize(); // Error si T no tiene summarize()
}
```

**Diferencias clave**:

- Rust requiere `impl Trait for Type` **explícito**
- C++ templates son verificados solo al instanciar
- Rust concepts = traits + bounds

#### Comparación con Go

```go
// Go: Interface implícita
type Summary interface {
    SummarizeAuthor() string
    Summarize() string
}

type Article struct {
    Author  string
    Headline string
    Content string
}

// Implementación implícita (no se declara explícitamente)
func (a Article) SummarizeAuthor() string {
    return a.Author
}

func (a Article) Summarize() string {
    return fmt.Sprintf("(Read more from %s...)", a.SummarizeAuthor())
}
```

**Diferencias clave**:

- Go interfaces se satisfacen **implícitamente** (duck typing)
- Rust traits requieren declaración `impl`
- Go no tiene métodos por defecto en interfaces (hasta Go 1.18 con generics)

### 1.2 Traits en ztunnel

Exploremos traits reales del código de ztunnel:

**Ejemplo del repositorio** (`src/proxy.rs:62-72`):

```rust
pub trait SocketFactory {
    fn new_tcp_v4(&self) -> std::io::Result<TcpSocket>;
    fn new_tcp_v6(&self) -> std::io::Result<TcpSocket>;
    fn tcp_bind(&self, addr: SocketAddr) -> std::io::Result<socket::Listener>;
    fn udp_bind(&self, addr: SocketAddr) -> std::io::Result<tokio::net::UdpSocket>;
    fn ipv6_enabled_localhost(&self) -> std::io::Result<bool>;
}
```

**Uso en ztunnel**: Este trait abstrae la creación de sockets, permitiendo:

- Testing con mocks (implementación falsa de `SocketFactory`)
- Configuración específica de sockets (opciones de kernel)
- Flexibilidad para diferentes entornos (in-pod vs standalone)

**Fuente**: [ztunnel/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs)

### 1.3 Trait Bounds y Generic Constraints

```rust
use std::fmt::Display;

// Trait bound: T debe implementar Display
fn print_it<T: Display>(item: T) {
    println!("{}", item);
}

// Múltiples bounds
fn process<T: Display + Clone>(item: T) {
    println!("{}", item);
    let copy = item.clone();
    println!("Copy: {}", copy);
}

// Sintaxis alternativa (where clause, más legible)
fn complex_function<T, U>(t: T, u: U) -> String
where
    T: Display + Clone,
    U: Display + Clone,
{
    format!("{} and {}", t, u)
}
```

**Paralelo con C++**:

```cpp
// C++20
template<typename T>
requires std::formattable<T> && std::copyable<T>
void process(T item) {
    std::cout << item << std::endl;
    T copy = item;
}
```

### 1.4 Trait Objects (Dynamic Dispatch)

A veces necesitas dispatch dinámico (como virtual functions en C++):

```rust
trait Draw {
    fn draw(&self);
}

struct Circle {
    radius: f64,
}

impl Draw for Circle {
    fn draw(&self) {
        println!("Drawing circle with radius {}", self.radius);
    }
}

struct Rectangle {
    width: f64,
    height: f64,
}

impl Draw for Rectangle {
    fn draw(&self) {
        println!("Drawing rectangle {}x{}", self.width, self.height);
    }
}

fn main() {
    // Vector de trait objects (dynamic dispatch)
    let shapes: Vec<Box<dyn Draw>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Rectangle { width: 10.0, height: 20.0 }),
    ];

    for shape in shapes.iter() {
        shape.draw(); // Llamada virtual
    }
}
```

**Cuando usar `dyn Trait`**:

- ✅ Necesitas heterogeneidad (diferentes tipos en misma colección)
- ✅ Tamaño desconocido en tiempo de compilación
- ❌ Performance crítica (dispatch dinámico tiene overhead)

**En ztunnel**: Se usa raramente; se prefiere static dispatch para performance.

---

## 2. Pattern Matching Avanzado

Rust pattern matching va mucho más allá de `switch` en C++ o Go.

### 2.1 Match Exhaustivo

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

fn describe_ip(ip: IpAddr) -> String {
    match ip {
        IpAddr::V4(a, b, c, d) => format!("IPv4: {}.{}.{}.{}", a, b, c, d),
        IpAddr::V6(s) => format!("IPv6: {}", s),
        // El compilador requiere cubrir todos los casos
    }
}

fn main() {
    let v4 = IpAddr::V4(127, 0, 0, 1);
    let v6 = IpAddr::V6(String::from("::1"));

    println!("{}", describe_ip(v4));
    println!("{}", describe_ip(v6));
}
```

**Comparación con C++17 std::variant**:

```cpp
using IpAddr = std::variant<std::array<uint8_t, 4>, std::string>;

std::string describe_ip(const IpAddr& ip) {
    return std::visit([](auto&& arg) -> std::string {
        using T = std::decay_t<decltype(arg)>;
        if constexpr (std::is_same_v<T, std::array<uint8_t, 4>>) {
            return "IPv4: ...";
        } else {
            return "IPv6: " + arg;
        }
    }, ip);
}
```

**Ventajas de Rust**:

- Match exhaustivo verificado por compilador
- Destructuring más conciso
- Error en tiempo de compilación si falta un caso

### 2.2 Guards y Patterns Complejos

```rust
fn categorize_number(n: i32) -> &'static str {
    match n {
        n if n < 0 => "negative",
        0 => "zero",
        1..=10 => "small positive",    // Range pattern
        n if n % 2 == 0 => "even",      // Guard
        _ => "odd",                     // Catch-all
    }
}

// Match en if let (pattern matching en condicional)
fn process_option(opt: Option<i32>) {
    if let Some(x) = opt {
        println!("Got value: {}", x);
    } else {
        println!("Got None");
    }
}

// while let (útil para iteradores)
fn consume_stack(stack: &mut Vec<i32>) {
    while let Some(top) = stack.pop() {
        println!("Popped: {}", top);
    }
}
```

### 2.3 Destructuring en ztunnel

**Ejemplo real** de ztunnel (`src/state.rs`):

```rust,ignore
// Destructuring de structs en match
match upstream_destination {
    UpstreamDestination::UpstreamParts(wl, port, svc) => {
        // wl: Arc<Workload>, port: u16, svc: Option<Arc<Service>>
        let selected_workload_ip = /* ... */;
        Upstream {
            workload: wl,
            selected_workload_ip,
            port,
            service_sans: /* ... */,
            destination_service: /* ... */,
        }
    }
    UpstreamDestination::OriginalDestination => {
        // Manejo diferente
    }
}
```

**Fuente**: Adaptado de [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

### 2.4 Pattern Matching en Function Parameters

```rust
struct Point {
    x: i32,
    y: i32,
}

// Destructuring directo en parámetros
fn print_coordinates(&Point { x, y }: &Point) {
    println!("({}, {})", x, y);
}

fn main() {
    let p = Point { x: 5, y: 10 };
    print_coordinates(&p);
}
```

---

## 3. Error Handling Idiomático

Rust no tiene excepciones. Todo error es explícito en el tipo.

### 3.1 Result<T, E> y el Operador `?`

```rust
use std::fs::File;
use std::io::{self, Read};

// Sin el operador ?
fn read_file_verbose(path: &str) -> Result<String, io::Error> {
    let file = File::open(path);
    let mut file = match file {
        Ok(f) => f,
        Err(e) => return Err(e),
    };

    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => Ok(contents),
        Err(e) => Err(e),
    }
}

// Con el operador ? (idiomático)
fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // Propaga error automáticamente
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// Aún más conciso
fn read_file_concise(path: &str) -> Result<String, io::Error> {
    std::fs::read_to_string(path)
}
```

**Comparación con Go**:

```go
// Go: error handling manual repetitivo
func readFile(path string) (string, error) {
    file, err := os.Open(path)
    if err != nil {
        return "", err
    }
    defer file.Close()

    contents, err := io.ReadAll(file)
    if err != nil {
        return "", err
    }
    return string(contents), nil
}
```

**Comparación con C++ (C++23 expected)**:

```cpp
std::expected<std::string, std::error_code> read_file(const std::string& path) {
    std::ifstream file(path);
    if (!file) {
        return std::unexpected(std::error_code(errno, std::system_category()));
    }
    std::stringstream buffer;
    buffer << file.rdbuf();
    return buffer.str();
}
```

### 3.2 Custom Errors con `thiserror`

`thiserror` es el estándar para definir custom error types.

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum DataError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error at line {line}: {msg}")]
    Parse { line: usize, msg: String },

    #[error("Invalid value: {0}")]
    InvalidValue(String),
}

fn parse_config(path: &str) -> Result<Config, DataError> {
    let contents = std::fs::read_to_string(path)?;  // Auto-conversión desde io::Error

    let config: Config = serde_json::from_str(&contents)
        .map_err(|e| DataError::Parse {
            line: e.line(),
            msg: e.to_string(),
        })?;

    validate_config(&config)?;
    Ok(config)
}

#[derive(serde::Deserialize)]
struct Config {
    port: u16,
}

fn validate_config(config: &Config) -> Result<(), DataError> {
    if config.port == 0 {
        return Err(DataError::InvalidValue("Port cannot be 0".into()));
    }
    Ok(())
}
```

**Macro `#[from]`**: Genera automáticamente conversión `From<io::Error> for DataError`.

**Fuente**: [thiserror documentation](https://docs.rs/thiserror/)

### 3.3 `anyhow` para Aplicaciones

`anyhow` es perfecto para aplicaciones (no librerías) cuando no necesitas tipos de error específicos.

```rust
use anyhow::{Context, Result};

fn process_data(path: &str) -> Result<()> {  // Result es alias de anyhow::Result
    let data = std::fs::read_to_string(path)
        .context("Failed to read config file")?;  // Agrega contexto

    let parsed: Config = serde_json::from_str(&data)
        .with_context(|| format!("Failed to parse config from {}", path))?;

    println!("Config loaded: port {}", parsed.port);
    Ok(())
}
```

**Cuando usar qué**:

- **`thiserror`**: Librerías (tipos de error específicos para que usuarios puedan manejarlos)
- **`anyhow`**: Aplicaciones (errores que terminan en logs o mensajes al usuario)

**En ztunnel**: Usa `thiserror` en módulos core, `anyhow` en partes de alto nivel.

**Fuentes**:

- [anyhow documentation](https://docs.rs/anyhow/)
- [Error handling best practices - Rust blog](https://blog.rust-lang.org/inside-rust/2020/10/07/inline-const.html)

### 3.4 Error Handling en ztunnel

**Ejemplo real** (`src/proxy.rs`):

```rust,ignore
#[derive(Error, Debug)]
pub enum Error {
    #[error("failed to read from outbound: {0}")]
    Outbound(std::io::Error),

    #[error("failed to read from inbound: {0}")]
    Inbound(std::io::Error),

    #[error("unknown source: {0}")]
    UnknownSource(SocketAddr),

    // Más variantes...
}
```

**Fuente**: [ztunnel/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs)

---

## 4. Módulos y Organización de Código

### 4.1 Módulos vs Headers (C++) vs Packages (Go/Java)

```rust
// src/lib.rs o src/main.rs
mod network {          // Módulo inline
    pub struct Socket {
        port: u16,     // Privado por defecto
    }

    impl Socket {
        pub fn new(port: u16) -> Self {
            Socket { port }
        }

        pub fn connect(&self) -> Result<(), String> {
            println!("Connecting on port {}", self.port);
            Ok(())
        }
    }
}

mod utils;  // Busca src/utils.rs o src/utils/mod.rs

fn main() {
    let socket = network::Socket::new(8080);
    socket.connect().unwrap();
}
```

**Comparación con C++**:

```cpp
// network.hpp
#ifndef NETWORK_HPP
#define NETWORK_HPP

class Socket {
private:
    uint16_t port;
public:
    Socket(uint16_t port);
    void connect();
};

#endif

// network.cpp
#include "network.hpp"
Socket::Socket(uint16_t port) : port(port) {}
void Socket::connect() { /* ... */ }

// main.cpp
#include "network.hpp"
int main() {
    Socket socket(8080);
    socket.connect();
}
```

**Ventajas de Rust**:

- No headers separados
- Visibilidad controlada con `pub`
- Sin guardas de inclusión
- Tree-shaking automático

### 4.2 Visibility y `pub(crate)`

```rust
mod outer {
    pub mod inner {
        pub fn public_fn() {}

        fn private_fn() {}  // Solo visible en este módulo

        pub(crate) fn crate_visible() {}  // Visible en todo el crate

        pub(super) fn parent_visible() {}  // Visible en módulo padre
    }

    pub fn use_inner() {
        inner::public_fn();
        inner::parent_visible();  // OK
        // inner::private_fn();   // Error: privada
    }
}

fn main() {
    outer::inner::public_fn();
    outer::inner::crate_visible();  // OK
    // outer::inner::parent_visible();  // Error
}
```

### 4.3 Re-exports

```rust
// src/lib.rs
mod internal {
    pub struct ImportantType;
}

pub use internal::ImportantType;  // Re-export

// Usuarios pueden usar directamente:
// use my_crate::ImportantType;
// En lugar de:
// use my_crate::internal::ImportantType;
```

**En ztunnel** (`src/proxy.rs:33`):

```rust,ignore
pub use metrics::*;  // Re-exporta todos los símbolos públicos de metrics
```

### 4.4 Estructura de Módulos de ztunnel

```
src/
├── main.rs              # Entry point
├── lib.rs               # Raíz de librería
├── proxy.rs             # Módulo proxy (plano)
├── proxy/               # Submódulos de proxy
│   ├── inbound.rs
│   ├── outbound.rs
│   ├── connection_manager.rs
│   └── ...
├── state.rs
├── state/
│   ├── workload.rs
│   ├── service.rs
│   └── policy.rs
└── xds/
    ├── client.rs
    ├── types.rs
    └── metrics.rs
```

**Convención**:

- `foo.rs` + `foo/` ⇒ módulo con submódulos
- `pub mod` en archivo padre expone submódulos

---

## 5. Macros Declarativas Básicas

Las macros en Rust son más poderosas que en C++, pero la sintaxis es diferente.

### 5.1 Macros como Función

```rust
// Definición de macro simple
macro_rules! say_hello {
    () => {
        println!("Hello!")
    };
}

// Macro con argumentos
macro_rules! create_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("Called function {:?}", stringify!($func_name));
        }
    };
}

create_function!(foo);
create_function!(bar);

fn main() {
    say_hello!();
    foo();
    bar();
}
```

### 5.2 Macros Comunes en Rust

```rust
fn main() {
    // vec! - crea vector
    let v = vec![1, 2, 3, 4, 5];

    // println!, format! - formateado
    println!("Vector: {:?}", v);
    let s = format!("Length: {}", v.len());

    // assert! familia - testing
    assert_eq!(v.len(), 5);
    assert!(v.len() > 0);

    // matches! - pattern matching como expresión
    let opt = Some(5);
    assert!(matches!(opt, Some(x) if x > 3));
}
```

### 5.3 Macro `dbg!`

```rust
fn factorial(n: u32) -> u32 {
    if n == 0 {
        1
    } else {
        n * dbg!(factorial(n - 1))  // Imprime valor y lo devuelve
    }
}

fn main() {
    let result = factorial(5);
    println!("Result: {}", result);
}

// Output:
// [src/main.rs:5] factorial(n - 1) = 24
// [src/main.rs:5] factorial(n - 1) = 6
// [src/main.rs:5] factorial(n - 1) = 2
// [src/main.rs:5] factorial(n - 1) = 1
// [src/main.rs:5] factorial(n - 1) = 1
// Result: 120
```

**Fuente**: [std::dbg documentation](https://doc.rust-lang.org/std/macro.dbg.html)

### 5.4 Macros en ztunnel

**Ejemplo**: Logging con `tracing` (aparece en todo el código):

```rust,ignore
use tracing::{debug, info, warn, error};

fn handle_connection(addr: SocketAddr) {
    info!("New connection from {}", addr);

    match process(addr) {
        Ok(_) => debug!("Processed successfully"),
        Err(e) => error!("Error processing: {}", e),
    }
}
```

**Macros procedurales** (derive macros):

```rust,ignore
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct Workload {
    // ...
}
```

**Fuente**: [tracing documentation](https://docs.rs/tracing/)

---

## Ejercicios Guiados

### Ejercicio 1: Trait para Serialización

Implementa un trait `Serialize` que convierta tipos a String.

```rust
trait Serialize {
    fn serialize(&self) -> String;
}

struct User {
    name: String,
    age: u32,
}

// TODO: Implementa Serialize para User
impl Serialize for User {
    fn serialize(&self) -> String {
        format!("User{{name: \"{}\", age: {}}}", self.name, self.age)
    }
}

// TODO: Implementa Serialize para Vec<T> donde T: Serialize
impl<T: Serialize> Serialize for Vec<T> {
    fn serialize(&self) -> String {
        let items: Vec<String> = self.iter().map(|item| item.serialize()).collect();
        format!("[{}]", items.join(", "))
    }
}

fn main() {
    let user = User {
        name: "Alice".to_string(),
        age: 30,
    };
    println!("{}", user.serialize());

    let users = vec![user];
    println!("{}", users.serialize());
}
```

<details>
<summary>Solución completa</summary>

El código anterior es la solución completa. Compílalo con `cargo run`.

**Aprendizajes**:

- Implementar traits para tipos propios
- Trait bounds en implementaciones genéricas (`T: Serialize`)
- Uso de iteradores y collect
</details>

### Ejercicio 2: Error Handling con `thiserror`

Crea un parser simple con manejo de errores robusto.

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum ParseError {
    #[error("Empty input")]
    EmptyInput,

    #[error("Invalid format: expected 'key=value', got '{0}'")]
    InvalidFormat(String),

    #[error("Invalid number: {0}")]
    InvalidNumber(#[from] std::num::ParseIntError),
}

fn parse_key_value(input: &str) -> Result<(String, i32), ParseError> {
    if input.is_empty() {
        return Err(ParseError::EmptyInput);
    }

    let parts: Vec<&str> = input.split('=').collect();
    if parts.len() != 2 {
        return Err(ParseError::InvalidFormat(input.to_string()));
    }

    let key = parts[0].to_string();
    let value = parts[1].parse::<i32>()?;  // Auto-conversión con #[from]

    Ok((key, value))
}

fn main() {
    let test_cases = vec![
        "port=8080",
        "timeout=",
        "invalid",
        "",
        "retries=abc",
    ];

    for input in test_cases {
        match parse_key_value(input) {
            Ok((k, v)) => println!("✓ {} = {}", k, v),
            Err(e) => println!("✗ Error: {}", e),
        }
    }
}
```

**Salida esperada**:

```
✓ port = 8080
✗ Error: Invalid number: cannot parse integer from empty string
✗ Error: Invalid format: expected 'key=value', got 'invalid'
✗ Error: Empty input
✗ Error: Invalid number: invalid digit found in string
```

### Ejercicio 3: Pattern Matching Complejo

Implementa un parser de direcciones IP que soporte IPv4 e IPv6.

```rust
enum IpAddr {
    V4([u8; 4]),
    V6(String),
}

fn describe(addr: &IpAddr) -> String {
    match addr {
        IpAddr::V4([127, 0, 0, 1]) => "localhost (IPv4)".to_string(),
        IpAddr::V4([a, b, c, d]) => format!("{}.{}.{}.{}", a, b, c, d),
        IpAddr::V6(s) if s == "::1" => "localhost (IPv6)".to_string(),
        IpAddr::V6(s) => s.clone(),
    }
}

fn is_private(addr: &IpAddr) -> bool {
    match addr {
        IpAddr::V4([10, _, _, _]) => true,
        IpAddr::V4([172, b, _, _]) if (16..=31).contains(b) => true,
        IpAddr::V4([192, 168, _, _]) => true,
        _ => false,
    }
}

fn main() {
    let addrs = vec![
        IpAddr::V4([127, 0, 0, 1]),
        IpAddr::V4([192, 168, 1, 1]),
        IpAddr::V4([8, 8, 8, 8]),
        IpAddr::V6("::1".to_string()),
    ];

    for addr in &addrs {
        println!("{} - Private: {}", describe(addr), is_private(addr));
    }
}
```

---

## Desafío Final: Mini CLI con Error Handling

Crea una CLI que lea un archivo de configuración y valide sus campos.

**Especificaciones**:

1. Archivo JSON con formato: `{"host": "...", "port": 8080, "timeout_ms": 5000}`
2. Validaciones:
   - Puerto entre 1-65535
   - Timeout > 0
   - Host no vacío
3. Custom error type con `thiserror`
4. Usa `anyhow` para el main
5. Pattern matching para procesar distintos errores

**Esqueleto**:

```rust
use anyhow::{Context, Result};
use serde::Deserialize;
use thiserror::Error;

#[derive(Deserialize, Debug)]
struct Config {
    host: String,
    port: u16,
    timeout_ms: u64,
}

#[derive(Error, Debug)]
enum ConfigError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("Validation error: {0}")]
    Validation(String),
}

fn load_config(path: &str) -> Result<Config, ConfigError> {
    let contents = std::fs::read_to_string(path)?;
    let config: Config = serde_json::from_str(&contents)?;

    // TODO: Implementa validaciones
    validate_config(&config)?;

    Ok(config)
}

fn validate_config(config: &Config) -> Result<(), ConfigError> {
    // TODO: Validar host, port, timeout_ms
    if config.host.is_empty() {
        return Err(ConfigError::Validation("Host cannot be empty".into()));
    }
    if config.port == 0 {
        return Err(ConfigError::Validation("Port must be > 0".into()));
    }
    if config.timeout_ms == 0 {
        return Err(ConfigError::Validation("Timeout must be > 0".into()));
    }
    Ok(())
}

fn main() -> Result<()> {
    let args: Vec<String> = std::env::args().collect();
    if args.len() != 2 {
        anyhow::bail!("Usage: {} <config.json>", args[0]);
    }

    let config = load_config(&args[1])
        .context("Failed to load configuration")?;

    println!("Config loaded: {:?}", config);
    Ok(())
}
```

**Archivo de prueba** (`config.json`):

```json
{
  "host": "localhost",
  "port": 8080,
  "timeout_ms": 5000
}
```

**Compilación y ejecución**:

```bash
# Agregar dependencias al Cargo.toml:
# anyhow = "1.0"
# serde = { version = "1.0", features = ["derive"] }
# serde_json = "1.0"
# thiserror = "2.0"

cargo run -- config.json
```

---

## Errores Comunes y Cómo Evitarlos

### 1. **Olvidar `pub` en traits/structs**

```rust
// ❌ Error: trait no es público
mod network {
    trait Connect {  // Privado por defecto
        fn connect(&self);
    }
}

// ✅ Correcto
mod network {
    pub trait Connect {
        fn connect(&self);
    }
}
```

### 2. **Usar `unwrap()` en producción**

```rust
// ❌ Panic en runtime si hay error
let file = File::open("config.json").unwrap();

// ✅ Manejo de error apropiado
let file = File::open("config.json")
    .context("Failed to open config file")?;
```

### 3. **No usar el operador `?` cuando es apropiado**

```rust
// ❌ Verboso e incómodo
fn read_config(path: &str) -> Result<String, io::Error> {
    match File::open(path) {
        Ok(mut file) => {
            let mut contents = String::new();
            match file.read_to_string(&mut contents) {
                Ok(_) => Ok(contents),
                Err(e) => Err(e),
            }
        }
        Err(e) => Err(e),
    }
}

// ✅ Idiomático con ?
fn read_config(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

### 4. **Pattern matching no exhaustivo**

```rust
enum Status { Ok, Error, Pending }

fn process(status: Status) {
    match status {
        Status::Ok => println!("OK"),
        Status::Error => println!("Error"),
        // ❌ Falta Status::Pending - no compila
    }
}

// ✅ Usa _ si los otros casos son equivalentes
match status {
    Status::Ok => println!("OK"),
    _ => println!("Not OK"),
}
```

---

## Autoevaluación

Antes de pasar al siguiente módulo, verifica que puedes:

- [ ] Explicar diferencias entre traits de Rust y templates de C++ o interfaces de Go
- [ ] Implementar traits para tipos propios con bounds genéricos
- [ ] Usar pattern matching con guards y destructuring complejo
- [ ] Manejar errores con `Result`, `?`, `thiserror` y `anyhow` apropiadamente
- [ ] Organizar código en módulos con visibilidad correcta
- [ ] Reconocer y usar macros comunes (vec!, println!, assert_eq!, dbg!)
- [ ] Identificar estos patrones en el código de ztunnel

---

## Lecturas y Recursos

### Documentación Oficial

1. [The Rust Programming Language - Ch. 10 (Generics)](https://doc.rust-lang.org/book/ch10-00-generics.html)
2. [The Rust Programming Language - Ch. 9 (Error Handling)](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
3. [Rust by Example - Traits](https://doc.rust-lang.org/rust-by-example/trait.html)
4. [Rust Reference - Patterns](https://doc.rust-lang.org/reference/patterns.html)

### Crates Clave

5. [thiserror crate](https://docs.rs/thiserror/)
6. [anyhow crate](https://docs.rs/anyhow/)

### Artículos Técnicos

7. [Error Handling in Rust - burntsushi blog](https://blog.burntsushi.net/rust-error-handling/)
8. [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)

---

## Fuentes Citadas

1. **Rust Reference - Traits**. [doc.rust-lang.org/reference/items/traits.html](https://doc.rust-lang.org/reference/items/traits.html) - "Traits provide a way to group method signatures together to define a set of behaviors"
2. **ztunnel Repository - proxy.rs**. [github.com/istio/ztunnel/blob/master/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs) - Código fuente del módulo proxy con trait SocketFactory
3. **thiserror Documentation**. [docs.rs/thiserror/](https://docs.rs/thiserror/) - "derive(Error) for convenient error type definitions"
4. **anyhow Documentation**. [docs.rs/anyhow/](https://docs.rs/anyhow/) - "Flexible concrete Error type built on std::error::Error"
5. **The Rust Programming Language**. [doc.rust-lang.org/book/](https://doc.rust-lang.org/book/) - Libro oficial de Rust
6. **Rust by Example**. [doc.rust-lang.org/rust-by-example/](https://doc.rust-lang.org/rust-by-example/) - Ejemplos ejecutables de conceptos de Rust
7. **Andrew Gallant - Error Handling in Rust**. [blog.burntsushi.net/rust-error-handling/](https://blog.burntsushi.net/rust-error-handling/) - Análisis profundo de error handling idiomático
8. **std::dbg macro**. [doc.rust-lang.org/std/macro.dbg.html](https://doc.rust-lang.org/std/macro.dbg.html) - Documentación oficial de la macro dbg!

---

[← Volver al Roadmap](./00-roadmap.md) | [Siguiente: Ownership Deep Dive →](./02-ownership-deep-dive.md)
