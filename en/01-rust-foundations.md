# Module 01: Rust Foundations (Accelerated Review)

[← Back to Roadmap](./00-roadmap.md) | [Next: Ownership Deep Dive →](./02-ownership-deep-dive.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Compare** Rust traits with C++ templates and Go/Java interfaces
2. **Apply** advanced pattern matching for control flow and destructuring
3. **Handle errors** idiomatically with `Result`, `?`, `thiserror`, and `anyhow`
4. **Organize code** with modules, visibility, and paths
5. **Use basic declarative macros** and understand when to apply them
6. **Recognize** these patterns in ztunnel code

**Estimated duration**: 4-6 hours

**Prerequisite**: Basic Rust knowledge (having read "The Rust Programming Language" chapters 1-13)

---

## 1. Traits: Rust's Type System

### 1.1 Traits vs Templates (C++) vs Interfaces (Go/Java)

**Traits** are Rust's mechanism for abstracting shared behavior. They are similar but distinct from C++ templates and Go/Java interfaces.

#### Conceptual Comparison

| Feature                    | Rust Traits                        | C++ Templates              | Go Interfaces  | Java Interfaces |
| -------------------------- | ---------------------------------- | -------------------------- | -------------- | --------------- |
| **Dispatch**               | Static (generics) or dynamic (dyn) | Static                     | Dynamic        | Dynamic         |
| **Duck typing**            | No (explicit)                      | No                         | Yes (implicit) | No (explicit)   |
| **Monomorphization**       | Yes                                | Yes                        | No             | No              |
| **Default implementation** | Yes                                | No (before C++20 concepts) | No             | Yes (Java 8+)   |
| **Coherence**              | Guaranteed                         | N/A                        | N/A            | Guaranteed      |

**Source**: [Rust Reference - Traits](https://doc.rust-lang.org/reference/items/traits.html)

#### Example: Basic Trait

```rust
// Rust: Trait with required method and method with default implementation
trait Summary {
    // Required method
    fn summarize_author(&self) -> String;

    // Method with default implementation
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

    // summarize() is inherited, but can be overridden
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

#### Comparison with C++

```cpp
// C++: Template with concept (C++20)
template<typename T>
concept Summarizable = requires(T t) {
    { t.summarize_author() } -> std::convertible_to<std::string>;
};

template<Summarizable T>
std::string print_summary(const T& item) {
    return item.summarize();
}

// Or without concepts (C++17 and earlier): compile-time duck typing
template<typename T>
std::string print_summary(const T& item) {
    return item.summarize(); // Error if T doesn't have summarize()
}
```

**Key differences**:

- Rust requires **explicit** `impl Trait for Type`
- C++ templates are verified only when instantiated
- Rust concepts = traits + bounds

#### Comparison with Go

```go
// Go: Implicit interface
type Summary interface {
    SummarizeAuthor() string
    Summarize() string
}

type Article struct {
    Author  string
    Headline string
    Content string
}

// Implicit implementation (not declared explicitly)
func (a Article) SummarizeAuthor() string {
    return a.Author
}

func (a Article) Summarize() string {
    return fmt.Sprintf("(Read more from %s...)", a.SummarizeAuthor())
}
```

**Key differences**:

- Go interfaces are satisfied **implicitly** (duck typing)
- Rust traits require `impl` declaration
- Go doesn't have default methods in interfaces (until Go 1.18 with generics)

### 1.2 Traits in ztunnel

Let's explore real traits from ztunnel code:

**Repository example** (`src/proxy.rs:62-72`):

```rust
pub trait SocketFactory {
    fn new_tcp_v4(&self) -> std::io::Result<TcpSocket>;
    fn new_tcp_v6(&self) -> std::io::Result<TcpSocket>;
    fn tcp_bind(&self, addr: SocketAddr) -> std::io::Result<socket::Listener>;
    fn udp_bind(&self, addr: SocketAddr) -> std::io::Result<tokio::net::UdpSocket>;
    fn ipv6_enabled_localhost(&self) -> std::io::Result<bool>;
}
```

**Usage in ztunnel**: This trait abstracts socket creation, enabling:

- Testing with mocks (fake `SocketFactory` implementation)
- Specific socket configuration (kernel options)
- Flexibility for different environments (in-pod vs standalone)

**Source**: [ztunnel/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs)

### 1.3 Trait Bounds and Generic Constraints

```rust
use std::fmt::Display;

// Trait bound: T must implement Display
fn print_it<T: Display>(item: T) {
    println!("{}", item);
}

// Multiple bounds
fn process<T: Display + Clone>(item: T) {
    println!("{}", item);
    let copy = item.clone();
    println!("Copy: {}", copy);
}

// Alternative syntax (where clause, more readable)
fn complex_function<T, U>(t: T, u: U) -> String
where
    T: Display + Clone,
    U: Display + Clone,
{
    format!("{} and {}", t, u)
}
```

**Parallel with C++**:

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

Sometimes you need dynamic dispatch (like virtual functions in C++):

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
    // Vector of trait objects (dynamic dispatch)
    let shapes: Vec<Box<dyn Draw>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Rectangle { width: 10.0, height: 20.0 }),
    ];

    for shape in shapes.iter() {
        shape.draw(); // Virtual call
    }
}
```

**When to use `dyn Trait`**:

- ✅ You need heterogeneity (different types in same collection)
- ✅ Unknown size at compile time
- ❌ Performance-critical (dynamic dispatch has overhead)

**In ztunnel**: Rarely used; static dispatch is preferred for performance.

---

## 2. Advanced Pattern Matching

Rust pattern matching goes far beyond `switch` in C++ or Go.

### 2.1 Exhaustive Match

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

fn describe_ip(ip: IpAddr) -> String {
    match ip {
        IpAddr::V4(a, b, c, d) => format!("IPv4: {}.{}.{}.{}", a, b, c, d),
        IpAddr::V6(s) => format!("IPv6: {}", s),
        // Compiler requires covering all cases
    }
}

fn main() {
    let v4 = IpAddr::V4(127, 0, 0, 1);
    let v6 = IpAddr::V6(String::from("::1"));

    println!("{}", describe_ip(v4));
    println!("{}", describe_ip(v6));
}
```

**Comparison with C++17 std::variant**:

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

**Rust advantages**:

- Exhaustive match verified by compiler
- More concise destructuring
- Compile-time error if a case is missing

### 2.2 Guards and Complex Patterns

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

// Match in if let (pattern matching in conditional)
fn process_option(opt: Option<i32>) {
    if let Some(x) = opt {
        println!("Got value: {}", x);
    } else {
        println!("Got None");
    }
}

// while let (useful for iterators)
fn consume_stack(stack: &mut Vec<i32>) {
    while let Some(top) = stack.pop() {
        println!("Popped: {}", top);
    }
}
```

### 2.3 Destructuring in ztunnel

**Real example** from ztunnel (`src/state.rs`):

```rust,ignore
// Struct destructuring in match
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
        // Different handling
    }
}
```

**Source**: Adapted from [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

### 2.4 Pattern Matching in Function Parameters

```rust
struct Point {
    x: i32,
    y: i32,
}

// Direct destructuring in parameters
fn print_coordinates(&Point { x, y }: &Point) {
    println!("({}, {})", x, y);
}

fn main() {
    let p = Point { x: 5, y: 10 };
    print_coordinates(&p);
}
```

---

## 3. Idiomatic Error Handling

Rust doesn't have exceptions. All errors are explicit in the type.

### 3.1 Result<T, E> and the `?` Operator

```rust
use std::fs::File;
use std::io::{self, Read};

// Without the ? operator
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

// With the ? operator (idiomatic)
fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // Propagate error automatically
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// Even more concise
fn read_file_concise(path: &str) -> Result<String, io::Error> {
    std::fs::read_to_string(path)
}
```

**Comparison with Go**:

```go
// Go: manual repetitive error handling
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

**Comparison with C++ (C++23 expected)**:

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

### 3.2 Custom Errors with `thiserror`

`thiserror` is the standard for defining custom error types.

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
    let contents = std::fs::read_to_string(path)?;  // Auto-conversion from io::Error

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

**`#[from]` macro**: Automatically generates `From<io::Error> for DataError` conversion.

**Source**: [thiserror documentation](https://docs.rs/thiserror/)

### 3.3 `anyhow` for Applications

`anyhow` is perfect for applications (not libraries) when you don't need specific error types.

```rust
use anyhow::{Context, Result};

fn process_data(path: &str) -> Result<()> {  // Result is alias for anyhow::Result
    let data = std::fs::read_to_string(path)
        .context("Failed to read config file")?;  // Add context

    let parsed: Config = serde_json::from_str(&data)
        .with_context(|| format!("Failed to parse config from {}", path))?;

    println!("Config loaded: port {}", parsed.port);
    Ok(())
}
```

**When to use which**:

- **`thiserror`**: Libraries (specific error types so users can handle them)
- **`anyhow`**: Applications (errors that end up in logs or user messages)

**In ztunnel**: Uses `thiserror` in core modules, `anyhow` in high-level parts.

**Sources**:

- [anyhow documentation](https://docs.rs/anyhow/)
- [Error handling best practices - Rust blog](https://blog.rust-lang.org/inside-rust/2020/10/07/inline-const.html)

### 3.4 Error Handling in ztunnel

**Real example** (`src/proxy.rs`):

```rust,ignore
#[derive(Error, Debug)]
pub enum Error {
    #[error("failed to read from outbound: {0}")]
    Outbound(std::io::Error),

    #[error("failed to read from inbound: {0}")]
    Inbound(std::io::Error),

    #[error("unknown source: {0}")]
    UnknownSource(SocketAddr),

    // More variants...
}
```

**Source**: [ztunnel/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs)

---

## 4. Modules and Code Organization

### 4.1 Modules vs Headers (C++) vs Packages (Go/Java)

```rust
// src/lib.rs or src/main.rs
mod network {          // Inline module
    pub struct Socket {
        port: u16,     // Private by default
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

mod utils;  // Looks for src/utils.rs or src/utils/mod.rs

fn main() {
    let socket = network::Socket::new(8080);
    socket.connect().unwrap();
}
```

**Comparison with C++**:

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

**Rust advantages**:

- No separate headers
- Visibility controlled with `pub`
- No include guards
- Automatic tree-shaking

### 4.2 Visibility and `pub(crate)`

```rust
mod outer {
    pub mod inner {
        pub fn public_fn() {}

        fn private_fn() {}  // Only visible in this module

        pub(crate) fn crate_visible() {}  // Visible in entire crate

        pub(super) fn parent_visible() {}  // Visible in parent module
    }

    pub fn use_inner() {
        inner::public_fn();
        inner::parent_visible();  // OK
        // inner::private_fn();   // Error: private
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

// Users can use directly:
// use my_crate::ImportantType;
// Instead of:
// use my_crate::internal::ImportantType;
```

**In ztunnel** (`src/proxy.rs:33`):

```rust,ignore
pub use metrics::*;  // Re-exports all public symbols from metrics
```

### 4.4 ztunnel Module Structure

```
src/
├── main.rs              # Entry point
├── lib.rs               # Library root
├── proxy.rs             # Proxy module (flat)
├── proxy/               # Proxy submodules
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

**Convention**:

- `foo.rs` + `foo/` ⇒ module with submodules
- `pub mod` in parent file exposes submodules

---

## 5. Basic Declarative Macros

Macros in Rust are more powerful than in C++, but the syntax is different.

### 5.1 Function-like Macros

```rust
// Simple macro definition
macro_rules! say_hello {
    () => {
        println!("Hello!")
    };
}

// Macro with arguments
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

### 5.2 Common Macros in Rust

```rust
fn main() {
    // vec! - creates vector
    let v = vec![1, 2, 3, 4, 5];

    // println!, format! - formatting
    println!("Vector: {:?}", v);
    let s = format!("Length: {}", v.len());

    // assert! family - testing
    assert_eq!(v.len(), 5);
    assert!(v.len() > 0);

    // matches! - pattern matching as expression
    let opt = Some(5);
    assert!(matches!(opt, Some(x) if x > 3));
}
```

### 5.3 `dbg!` Macro

```rust
fn factorial(n: u32) -> u32 {
    if n == 0 {
        1
    } else {
        n * dbg!(factorial(n - 1))  // Prints value and returns it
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

**Source**: [std::dbg documentation](https://doc.rust-lang.org/std/macro.dbg.html)

### 5.4 Macros in ztunnel

**Example**: Logging with `tracing` (appears throughout the code):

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

**Procedural macros** (derive macros):

```rust,ignore
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct Workload {
    // ...
}
```

**Source**: [tracing documentation](https://docs.rs/tracing/)

---

## Guided Exercises

### Exercise 1: Trait for Serialization

Implement a `Serialize` trait that converts types to String.

```rust
trait Serialize {
    fn serialize(&self) -> String;
}

struct User {
    name: String,
    age: u32,
}

// TODO: Implement Serialize for User
impl Serialize for User {
    fn serialize(&self) -> String {
        format!("User{{name: \"{}\", age: {}}}", self.name, self.age)
    }
}

// TODO: Implement Serialize for Vec<T> where T: Serialize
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
<summary>Complete solution</summary>

The code above is the complete solution. Compile it with `cargo run`.

**Key learnings**:

- Implementing traits for custom types
- Trait bounds in generic implementations (`T: Serialize`)
- Using iterators and collect
</details>

### Exercise 2: Error Handling with `thiserror`

Create a simple parser with robust error handling.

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
    let value = parts[1].parse::<i32>()?;  // Auto-conversion with #[from]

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

**Expected output**:

```
✓ port = 8080
✗ Error: Invalid number: cannot parse integer from empty string
✗ Error: Invalid format: expected 'key=value', got 'invalid'
✗ Error: Empty input
✗ Error: Invalid number: invalid digit found in string
```

### Exercise 3: Complex Pattern Matching

Implement an IP address parser that supports IPv4 and IPv6.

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

## Final Challenge: Mini CLI with Error Handling

Create a CLI that reads a configuration file and validates its fields.

**Specifications**:

1. JSON file with format: `{"host": "...", "port": 8080, "timeout_ms": 5000}`
2. Validations:
   - Port between 1-65535
   - Timeout > 0
   - Host not empty
3. Custom error type with `thiserror`
4. Use `anyhow` for main
5. Pattern matching to process different errors

**Skeleton**:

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

    // TODO: Implement validations
    validate_config(&config)?;

    Ok(config)
}

fn validate_config(config: &Config) -> Result<(), ConfigError> {
    // TODO: Validate host, port, timeout_ms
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

**Test file** (`config.json`):

```json
{
  "host": "localhost",
  "port": 8080,
  "timeout_ms": 5000
}
```

**Compilation and execution**:

```bash
# Add dependencies to Cargo.toml:
# anyhow = "1.0"
# serde = { version = "1.0", features = ["derive"] }
# serde_json = "1.0"
# thiserror = "2.0"

cargo run -- config.json
```

---

## Common Mistakes and How to Avoid Them

### 1. **Forgetting `pub` on traits/structs**

```rust
// ❌ Error: trait is not public
mod network {
    trait Connect {  // Private by default
        fn connect(&self);
    }
}

// ✅ Correct
mod network {
    pub trait Connect {
        fn connect(&self);
    }
}
```

### 2. **Using `unwrap()` in production**

```rust
// ❌ Panic at runtime if error
let file = File::open("config.json").unwrap();

// ✅ Proper error handling
let file = File::open("config.json")
    .context("Failed to open config file")?;
```

### 3. **Not using the `?` operator when appropriate**

```rust
// ❌ Verbose and awkward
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

// ✅ Idiomatic with ?
fn read_config(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

### 4. **Non-exhaustive pattern matching**

```rust
enum Status { Ok, Error, Pending }

fn process(status: Status) {
    match status {
        Status::Ok => println!("OK"),
        Status::Error => println!("Error"),
        // ❌ Missing Status::Pending - won't compile
    }
}

// ✅ Use _ if other cases are equivalent
match status {
    Status::Ok => println!("OK"),
    _ => println!("Not OK"),
}
```

---

## Self-Assessment

Before moving to the next module, verify that you can:

- [ ] Explain differences between Rust traits and C++ templates or Go/Java interfaces
- [ ] Implement traits for custom types with generic bounds
- [ ] Use pattern matching with guards and complex destructuring
- [ ] Handle errors with `Result`, `?`, `thiserror`, and `anyhow` appropriately
- [ ] Organize code in modules with correct visibility
- [ ] Recognize and use common macros (vec!, println!, assert_eq!, dbg!)
- [ ] Identify these patterns in ztunnel code

---

## Readings and Resources

### Official Documentation

1. [The Rust Programming Language - Ch. 10 (Generics)](https://doc.rust-lang.org/book/ch10-00-generics.html)
2. [The Rust Programming Language - Ch. 9 (Error Handling)](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
3. [Rust by Example - Traits](https://doc.rust-lang.org/rust-by-example/trait.html)
4. [Rust Reference - Patterns](https://doc.rust-lang.org/reference/patterns.html)

### Key Crates

5. [thiserror crate](https://docs.rs/thiserror/)
6. [anyhow crate](https://docs.rs/anyhow/)

### Technical Articles

7. [Error Handling in Rust - burntsushi blog](https://blog.burntsushi.net/rust-error-handling/)
8. [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)

---

## Cited Sources

1. **Rust Reference - Traits**. [doc.rust-lang.org/reference/items/traits.html](https://doc.rust-lang.org/reference/items/traits.html) - "Traits provide a way to group method signatures together to define a set of behaviors"
2. **ztunnel Repository - proxy.rs**. [github.com/istio/ztunnel/blob/master/src/proxy.rs](https://github.com/istio/ztunnel/blob/master/src/proxy.rs) - Source code of proxy module with SocketFactory trait
3. **thiserror Documentation**. [docs.rs/thiserror/](https://docs.rs/thiserror/) - "derive(Error) for convenient error type definitions"
4. **anyhow Documentation**. [docs.rs/anyhow/](https://docs.rs/anyhow/) - "Flexible concrete Error type built on std::error::Error"
5. **The Rust Programming Language**. [doc.rust-lang.org/book/](https://doc.rust-lang.org/book/) - Official Rust book
6. **Rust by Example**. [doc.rust-lang.org/rust-by-example/](https://doc.rust-lang.org/rust-by-example/) - Executable examples of Rust concepts
7. **Andrew Gallant - Error Handling in Rust**. [blog.burntsushi.net/rust-error-handling/](https://blog.burntsushi.net/rust-error-handling/) - Deep analysis of idiomatic error handling
8. **std::dbg macro**. [doc.rust-lang.org/std/macro.dbg.html](https://doc.rust-lang.org/std/macro.dbg.html) - Official documentation of the dbg! macro

---

[← Back to Roadmap](./00-roadmap.md) | [Next: Ownership Deep Dive →](./02-ownership-deep-dive.md)
