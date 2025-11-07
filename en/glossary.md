# Glossary of Terms: Rust, Istio and ztunnel

[← Back to Roadmap](./00-roadmap.md)

This glossary defines key technical terms used in the course, with verified sources and links.

---

## Rust Terms

### A

**async/await**
: Rust syntax for asynchronous programming. `async fn` returns a `Future`, `await` suspends execution until the Future completes.
: Source: [Rust Async Book](https://rust-lang.github.io/async-book/)

**Arc\<T\>**
: _Atomic Reference Counted_. Thread-safe smart pointer for shared ownership. Uses atomic operations for ref counting.
: Comparison: Similar to `std::shared_ptr` in C++.
: Source: [std::sync::Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html)

### B

**Borrow Checker**
: Part of the Rust compiler that verifies borrowing rules at compile time, preventing data races and dangling pointers.
: Source: [Rust Book - Ch. 4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

**Borrowing**
: Taking a reference (`&T` or `&mut T`) to a value without transferring ownership. Rules: multiple `&T` XOR one `&mut T`.
: Source: [Rust Reference - Borrowing](https://doc.rust-lang.org/reference/expressions.html#borrow-operators)

**Box\<T\>**
: Smart pointer that allocates `T` on the heap. Unique ownership, frees memory when out of scope.
: Use: Recursive types, trait objects, large data.
: Source: [std::boxed::Box](https://doc.rust-lang.org/std/boxed/struct.Box.html)

### C

**Cargo**
: Official Rust build system and package manager. Manages dependencies, compilation, tests, crate publication.
: Key commands: `cargo build`, `cargo test`, `cargo run`
: Source: [Cargo Book](https://doc.rust-lang.org/cargo/)

**Cell\<T\>**
: Interior mutability type for `Copy` types. Allows mutation through `&self` with runtime borrowing.
: Restriction: Single-threaded only.
: Source: [std::cell::Cell](https://doc.rust-lang.org/std/cell/struct.Cell.html)

**Clippy**
: Official Rust linter. Detects non-idiomatic code, potential bugs, improvement suggestions.
: Use: `cargo clippy`
: Source: [Clippy Documentation](https://rust-lang.github.io/rust-clippy/)

**Closure**
: Anonymous function that can capture variables from environment. Types: `Fn`, `FnMut`, `FnOnce`.
: Syntax: `|args| { body }`
: Source: [Rust Book - Ch. 13.1](https://doc.rust-lang.org/book/ch13-01-closures.html)

**Copy Trait**
: Marker trait indicating a type is implicitly copied instead of moved. Only for stack-only types.
: Example: `i32`, `bool`, `char`, `(T, U)` if T and U are Copy.
: Source: [std::marker::Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html)

**Crate**
: Compilation unit in Rust. Can be binary (executable) or library (lib.rs).
: Source: [Rust Book - Ch. 7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

### D

**Derive Macro**
: Procedural macro that generates automatic trait implementations. Syntax: `#[derive(Debug, Clone)]`
: Derivable traits: Debug, Clone, Copy, PartialEq, Eq, Hash, Default, more from external crates (Serialize, etc.)
: Source: [Rust Book - Appendix C](https://doc.rust-lang.org/book/appendix-03-derivable-traits.html)

**Drop Trait**
: Trait with `drop(&mut self)` method called automatically when a value goes out of scope. Equivalent to C++ destructor.
: Source: [std::ops::Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html)

**dyn Trait**
: Trait object that allows dynamic dispatch (virtual table). Type: `Box<dyn Trait>`, `&dyn Trait`.
: Use: When you need type heterogeneity at runtime.
: Source: [Rust Book - Ch. 17.2](https://doc.rust-lang.org/book/ch17-02-trait-objects.html)

### F

**Future**
: Trait representing a value that will be available in the future. Base of async/await.
: Key method: `poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Output>`
: Source: [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

### I

**impl Trait**
: Syntax for returning a type that implements a trait without naming the concrete type.
: Example: `fn foo() -> impl Iterator<Item=i32>`
: Source: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html#returning-types-that-implement-traits)

**Interior Mutability**
: Pattern that allows mutation through immutable references using special types (Cell, RefCell, Mutex).
: Use: When compiler can't verify borrowing rules statically.
: Source: [Rust Book - Ch. 15.5](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)

### L

**Lifetime**
: Annotation describing how long a reference is valid. Syntax: `'a` (apostrophe + name).
: Example: `fn foo<'a>(x: &'a str) -> &'a str`
: Source: [Rust Book - Ch. 10.3](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

**Lifetime Elision**
: Rules that allow compiler to infer lifetimes without explicit annotations in common cases.
: Source: [Rust Reference - Lifetime Elision](https://doc.rust-lang.org/reference/lifetime-elision.html)

### M

**Macro**
: Code that generates code. Types: declarative (`macro_rules!`) and procedural (derive, attribute, function-like).
: Example: `println!`, `vec!`, `assert_eq!`
: Source: [Rust Book - Ch. 19.6](https://doc.rust-lang.org/book/ch19-06-macros.html)

**Match**
: Exhaustive pattern matching expression. Similar to `switch` but more powerful.
: Requires covering all possible cases of the type.
: Source: [Rust Book - Ch. 6.2](https://doc.rust-lang.org/book/ch06-02-match.html)

**Mutex\<T\>**
: Thread-safe mutual exclusion lock. Allows one mutable reference in multi-threading.
: Use: `let data = mutex.lock().unwrap();` (blocks thread until obtaining lock)
: Source: [std::sync::Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html)

### O

**Option\<T\>**
: Enum for representing optional values. Variants: `Some(T)`, `None`.
: Replaces null pointers from other languages.
: Source: [std::option::Option](https://doc.rust-lang.org/std/option/enum.Option.html)

**Ownership**
: Rust system where each value has a unique owner. When owner goes out of scope, value is freed.
: Rules: 1) One owner, 2) Only one owner at a time, 3) Drop when out of scope.
: Source: [Rust Book - Ch. 4.1](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

### P

**Pin\<P\>**
: Wrapper guaranteeing pointed value won't move in memory. Necessary for self-referential futures.
: Use: Rare in application code, common in async internals.
: Source: [std::pin::Pin](https://doc.rust-lang.org/std/pin/struct.Pin.html)

### R

**Rc\<T\>**
: _Reference Counted_. Single-threaded smart pointer for shared ownership. Uses ref counting.
: Comparison: Similar to `std::shared_ptr` but without thread-safety.
: Source: [std::rc::Rc](https://doc.rust-lang.org/std/rc/struct.Rc.html)

**RefCell\<T\>**
: Interior mutability with runtime borrow checking. Panics if borrowing rules violated.
: Use: When you know rules are met but compiler can't verify.
: Source: [std::cell::RefCell](https://doc.rust-lang.org/std/cell/struct.RefCell.html)

**Result\<T, E\>**
: Enum for operations that can fail. Variants: `Ok(T)`, `Err(E)`.
: `?` operator propagates errors automatically.
: Source: [std::result::Result](https://doc.rust-lang.org/std/result/enum.Result.html)

**RwLock\<T\>**
: _Reader-Writer Lock_. Allows multiple readers OR one writer (exclusive).
: Use: When frequent reads, rare writes.
: Source: [std::sync::RwLock](https://doc.rust-lang.org/std/sync/struct.RwLock.html)

### S

**Send Trait**
: Marker trait indicating type ownership can be transferred between threads.
: Automatic for most types. Exceptions: `Rc`, `*const T`, `Cell`.
: Source: [std::marker::Send](https://doc.rust-lang.org/std/marker/trait.Send.html)

**Serde**
: Serialization/deserialization framework. Crates: `serde`, `serde_json`, `serde_yaml`.
: Use: `#[derive(Serialize, Deserialize)]`
: Source: [serde.rs](https://serde.rs)

**Sync Trait**
: Marker trait indicating references (`&T`) can be shared between threads.
: Rule: `T: Sync` if `&T: Send`
: Source: [std::marker::Sync](https://doc.rust-lang.org/std/marker/trait.Sync.html)

### T

**Tokio**
: Asynchronous runtime for Rust. Provides: async I/O, timers, channels, multithreaded scheduler.
: Use: `#[tokio::main]`, `tokio::spawn`
: Source: [tokio.rs](https://tokio.rs)

**Trait**
: Shared behavior abstraction. Similar to Go/Java interfaces, C++20 concepts.
: Syntax: `trait Name { fn method(&self); }`
: Source: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html)

**Trait Bound**
: Generic constraint requiring a type implements certain traits.
: Syntax: `fn foo<T: Display + Clone>(x: T)`
: Source: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html#trait-bound-syntax)

### U

**unsafe**
: Keyword for code compiler can't verify as safe. Allows: deref raw pointers, call unsafe functions, implement unsafe traits, access mutable statics.
: Use: Only when absolutely necessary, document invariants.
: Source: [Rust Book - Ch. 19.1](https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html)

### W

**Workspace**
: Set of related crates sharing Cargo.lock and target directory.
: Defined in root Cargo.toml with `[workspace]`.
: Source: [Cargo Book - Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)

---

## Istio and ztunnel Terms

### A

**Ambient Mesh**
: Istio architecture without sidecars. Separates functionality into Layer 4 (ztunnel) and Layer 7 (waypoint).
: Advantages: Less overhead, upgrades without restart, better security.
: Source: [Istio Ambient Overview](https://istio.io/latest/docs/ambient/overview/)

### C

**CNI (Container Network Interface)**
: Plugin that configures container networking. Istio CNI configures iptables for traffic redirection.
: Source: [Istio CNI Plugin](https://istio.io/latest/docs/setup/additional-setup/cni/)

### H

**HBONE**
: _HTTP-Based Overlay Network Encapsulation_. ztunnel protocol that encapsulates TCP over HTTP/2 CONNECT with mTLS.
: Ports: 15008 (inbound), originated from 15001 (outbound).
: Source: [ztunnel ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)

### I

**Istiod**
: Istio control plane. Provides: XDS API (configuration), CA (certificates).
: Source: [Istio Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)

### L

**Layer 4 (L4)**
: OSI model transport layer (TCP/UDP). ztunnel operates at L4: doesn't parse HTTP.
: Contrast: Waypoint operates at Layer 7 (HTTP).

**Layer 7 (L7)**
: OSI model application layer (HTTP, gRPC). Waypoint proxy handles L7 policies.

### M

**mTLS (Mutual TLS)**
: Bidirectional TLS authentication. Both client and server present certificates.
: Use in ztunnel: All HBONE connections use mTLS.
: Source: [Istio Security](https://istio.io/latest/docs/concepts/security/)

### R

**RBAC (Role-Based Access Control)**
: Authorization system based on roles/identities. ztunnel applies L4 RBAC policies.
: Example: Allow only `frontend` to access `backend`.
: Source: [Istio Authorization](https://istio.io/latest/docs/reference/config/security/authorization-policy/)

### S

**Sidecar**
: Proxy deployed alongside each application pod. Traditional Istio architecture.
: Contrast: Ambient doesn't use sidecars.
: Source: [Istio Sidecar](https://istio.io/latest/docs/ops/deployment/architecture/)

**SPIFFE**
: _Secure Production Identity Framework For Everyone_. Standard for workload identities.
: Format: `spiffe://<trust-domain>/ns/<ns>/sa/<sa>`
: Source: [spiffe.io](https://spiffe.io/)

### W

**Waypoint Proxy**
: Optional Envoy proxy in Ambient that handles Layer 7 functionality (HTTP routing, retries, etc.).
: Deployment: Separate from apps, shared by namespace or service.
: Source: [Istio Waypoint](https://istio.io/latest/docs/ambient/usage/waypoint/)

**Workload**
: Application instance with identity. In Kubernetes: typically a pod with ServiceAccount.
: Source: [Istio Workload](https://istio.io/latest/docs/reference/config/networking/workload-entry/)

### X

**XDS (xDiscovery Service)**
: gRPC protocol for dynamic configuration. Types: LDS (listeners), CDS (clusters), EDS (endpoints), more.
: Origin: Envoy, adopted by Istio for proxy communication.
: Source: [Envoy XDS Protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)

### Z

**ztunnel**
: _Zero-trust tunnel_. Istio Ambient Layer 4 node proxy implemented in Rust.
: Responsibilities: mTLS, L4 RBAC, telemetry, traffic redirection.
: Source: [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md)

---

## Networking Terms

**ClusterIP**
: Service type in Kubernetes. Virtual IP internal to cluster, not accessible from outside.
: Use: Intra-cluster communication.

**DNS (Domain Name System)**
: Name-to-IP resolution system. ztunnel intercepts DNS queries on port 15053.

**iptables**
: Linux tool for configuring firewall/NAT rules. Istio CNI uses iptables for redirection.
: Commands: `REDIRECT`, `DNAT`, `PREROUTING`, `OUTPUT`

**mTLS** _(see above in Istio)_

**TCP (Transmission Control Protocol)**
: Reliable, connection-oriented transport protocol. ztunnel handles TCP streams.

**TLS (Transport Layer Security)**
: Cryptographic protocol for secure communication. Version in ztunnel: TLS 1.3 only.

**UDP (User Datagram Protocol)**
: Unreliable, connectionless transport protocol. ztunnel supports UDP for DNS.

---

## Common Acronyms

| Acronym | Meaning                                           |
| ------- | ------------------------------------------------- |
| API     | Application Programming Interface                 |
| CA      | Certificate Authority                             |
| CLI     | Command Line Interface                            |
| CSR     | Certificate Signing Request                       |
| gRPC    | gRPC Remote Procedure Call                        |
| HRTB    | Higher-Rank Trait Bounds                          |
| HTTP    | Hypertext Transfer Protocol                       |
| L4 / L7 | Layer 4 / Layer 7 (OSI model)                     |
| NLL     | Non-Lexical Lifetimes                             |
| RAII    | Resource Acquisition Is Initialization            |
| RFC     | Request for Comments                              |
| SPIFFE  | Secure Production Identity Framework For Everyone |
| TLS     | Transport Layer Security                          |
| UDS     | Unix Domain Socket                                |
| VIP     | Virtual IP                                        |
| XDS     | xDiscovery Service                                |

---

## Glossary Usage

- **Search term**: Ctrl+F in browser
- **Related terms**: Follow links to sources for deeper understanding
- **Contribute**: If a key term is missing, suggest via issue

---

**Last updated**: 2025-01-07

[← Back to Roadmap](./00-roadmap.md)
