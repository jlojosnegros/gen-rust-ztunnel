# Glosario de Términos: Rust, Istio y ztunnel

[← Volver al Roadmap](./00-roadmap.md)

Este glosario define términos técnicos clave usados en el curso, con fuentes verificadas y enlaces.

---

## Términos de Rust

### A

**async/await**
: Sintaxis de Rust para programación asíncrona. `async fn` retorna un `Future`, `await` suspende ejecución hasta que el Future se complete.
: Fuente: [Rust Async Book](https://rust-lang.github.io/async-book/)

**Arc\<T\>**
: _Atomic Reference Counted_. Smart pointer thread-safe para ownership compartido. Usa atomic operations para ref counting.
: Comparación: Similar a `std::shared_ptr` en C++.
: Fuente: [std::sync::Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html)

### B

**Borrow Checker**
: Parte del compilador de Rust que verifica reglas de borrowing en tiempo de compilación, previniendo data races y dangling pointers.
: Fuente: [Rust Book - Ch. 4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

**Borrowing**
: Tomar una referencia (`&T` o `&mut T`) a un valor sin transferir ownership. Reglas: múltiples `&T` XOR una `&mut T`.
: Fuente: [Rust Reference - Borrowing](https://doc.rust-lang.org/reference/expressions.html#borrow-operators)

**Box\<T\>**
: Smart pointer que asigna `T` en el heap. Ownership único, libera memoria al salir de scope.
: Uso: Recursive types, trait objects, datos grandes.
: Fuente: [std::boxed::Box](https://doc.rust-lang.org/std/boxed/struct.Box.html)

### C

**Cargo**
: Build system y package manager oficial de Rust. Gestiona dependencias, compilación, tests, publicación de crates.
: Comandos clave: `cargo build`, `cargo test`, `cargo run`
: Fuente: [Cargo Book](https://doc.rust-lang.org/cargo/)

**Cell\<T\>**
: Tipo de interior mutability para tipos `Copy`. Permite mutación a través de `&self` con runtime borrowing.
: Restricción: Single-threaded only.
: Fuente: [std::cell::Cell](https://doc.rust-lang.org/std/cell/struct.Cell.html)

**Clippy**
: Linter oficial de Rust. Detecta código no idiomático, bugs potenciales, sugerencias de mejora.
: Uso: `cargo clippy`
: Fuente: [Clippy Documentation](https://rust-lang.github.io/rust-clippy/)

**Closure**
: Función anónima que puede capturar variables del entorno. Tipos: `Fn`, `FnMut`, `FnOnce`.
: Sintaxis: `|args| { body }`
: Fuente: [Rust Book - Ch. 13.1](https://doc.rust-lang.org/book/ch13-01-closures.html)

**Copy Trait**
: Trait marker que indica que un tipo se copia implícitamente en lugar de moverse. Solo para tipos stack-only.
: Ejemplo: `i32`, `bool`, `char`, `(T, U)` si T y U son Copy.
: Fuente: [std::marker::Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html)

**Crate**
: Unidad de compilación en Rust. Puede ser binary (ejecutable) o library (lib.rs).
: Fuente: [Rust Book - Ch. 7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

### D

**Derive Macro**
: Macro procedural que genera implementaciones automáticas de traits. Sintaxis: `#[derive(Debug, Clone)]`
: Traits derivables: Debug, Clone, Copy, PartialEq, Eq, Hash, Default, más de crates externos (Serialize, etc.)
: Fuente: [Rust Book - Appendix C](https://doc.rust-lang.org/book/appendix-03-derivable-traits.html)

**Drop Trait**
: Trait con método `drop(&mut self)` llamado automáticamente cuando un valor sale de scope. Equivalente a destructor de C++.
: Fuente: [std::ops::Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html)

**dyn Trait**
: Trait object que permite dynamic dispatch (virtual table). Tipo: `Box<dyn Trait>`, `&dyn Trait`.
: Uso: Cuando necesitas heterogeneidad de tipos en runtime.
: Fuente: [Rust Book - Ch. 17.2](https://doc.rust-lang.org/book/ch17-02-trait-objects.html)

### F

**Future**
: Trait que representa un valor que estará disponible en el futuro. Base de async/await.
: Método clave: `poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Output>`
: Fuente: [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

### I

**impl Trait**
: Sintaxis para retornar un tipo que implementa un trait sin nombrar el tipo concreto.
: Ejemplo: `fn foo() -> impl Iterator<Item=i32>`
: Fuente: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html#returning-types-that-implement-traits)

**Interior Mutability**
: Patrón que permite mutación a través de referencias inmutables usando tipos especiales (Cell, RefCell, Mutex).
: Uso: Cuando el compilador no puede verificar reglas de borrowing estáticamente.
: Fuente: [Rust Book - Ch. 15.5](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)

### L

**Lifetime**
: Anotación que describe cuánto tiempo una referencia es válida. Sintaxis: `'a` (apostrophe + nombre).
: Ejemplo: `fn foo<'a>(x: &'a str) -> &'a str`
: Fuente: [Rust Book - Ch. 10.3](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

**Lifetime Elision**
: Reglas que permiten al compilador inferir lifetimes sin anotaciones explícitas en casos comunes.
: Fuente: [Rust Reference - Lifetime Elision](https://doc.rust-lang.org/reference/lifetime-elision.html)

### M

**Macro**
: Código que genera código. Tipos: declarativas (`macro_rules!`) y procedurales (derive, attribute, function-like).
: Ejemplo: `println!`, `vec!`, `assert_eq!`
: Fuente: [Rust Book - Ch. 19.6](https://doc.rust-lang.org/book/ch19-06-macros.html)

**Match**
: Expresión de pattern matching exhaustiva. Similar a `switch` pero más potente.
: Requiere cubrir todos los casos posibles del tipo.
: Fuente: [Rust Book - Ch. 6.2](https://doc.rust-lang.org/book/ch06-02-match.html)

**Mutex\<T\>**
: Mutual exclusion lock thread-safe. Permite una única referencia mutable en multi-threading.
: Uso: `let data = mutex.lock().unwrap();` (bloquea thread hasta obtener lock)
: Fuente: [std::sync::Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html)

### O

**Option\<T\>**
: Enum para representar valores opcionales. Variantes: `Some(T)`, `None`.
: Reemplaza null pointers de otros lenguajes.
: Fuente: [std::option::Option](https://doc.rust-lang.org/std/option/enum.Option.html)

**Ownership**
: Sistema de Rust donde cada valor tiene un owner único. Cuando el owner sale de scope, el valor se libera.
: Reglas: 1) Un owner, 2) Solo un owner a la vez, 3) Drop al salir de scope.
: Fuente: [Rust Book - Ch. 4.1](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

### P

**Pin\<P\>**
: Wrapper que garantiza que el valor apuntado no se moverá en memoria. Necesario para self-referential futures.
: Uso: Raro en código de aplicación, común en async internals.
: Fuente: [std::pin::Pin](https://doc.rust-lang.org/std/pin/struct.Pin.html)

### R

**Rc\<T\>**
: _Reference Counted_. Smart pointer single-threaded para ownership compartido. Usa ref counting.
: Comparación: Similar a `std::shared_ptr` pero sin thread-safety.
: Fuente: [std::rc::Rc](https://doc.rust-lang.org/std/rc/struct.Rc.html)

**RefCell\<T\>**
: Interior mutability con runtime borrow checking. Panic si se violan reglas de borrowing.
: Uso: Cuando conoces las reglas se cumplen pero el compilador no puede verificarlo.
: Fuente: [std::cell::RefCell](https://doc.rust-lang.org/std/cell/struct.RefCell.html)

**Result\<T, E\>**
: Enum para operaciones que pueden fallar. Variantes: `Ok(T)`, `Err(E)`.
: Operador `?` propaga errores automáticamente.
: Fuente: [std::result::Result](https://doc.rust-lang.org/std/result/enum.Result.html)

**RwLock\<T\>**
: _Reader-Writer Lock_. Permite múltiples lectores O un escritor (exclusivo).
: Uso: Cuando lecturas frecuentes, escrituras raras.
: Fuente: [std::sync::RwLock](https://doc.rust-lang.org/std/sync/struct.RwLock.html)

### S

**Send Trait**
: Marker trait que indica que ownership del tipo puede transferirse entre threads.
: Automático para la mayoría de tipos. Excepciones: `Rc`, `*const T`, `Cell`.
: Fuente: [std::marker::Send](https://doc.rust-lang.org/std/marker/trait.Send.html)

**Serde**
: Framework de serialización/deserialización. Crates: `serde`, `serde_json`, `serde_yaml`.
: Uso: `#[derive(Serialize, Deserialize)]`
: Fuente: [serde.rs](https://serde.rs)

**Sync Trait**
: Marker trait que indica que referencias (`&T`) pueden compartirse entre threads.
: Regla: `T: Sync` si `&T: Send`
: Fuente: [std::marker::Sync](https://doc.rust-lang.org/std/marker/trait.Sync.html)

### T

**Tokio**
: Runtime asíncrono para Rust. Provee: async I/O, timers, channels, multithreaded scheduler.
: Uso: `#[tokio::main]`, `tokio::spawn`
: Fuente: [tokio.rs](https://tokio.rs)

**Trait**
: Abstracción de comportamiento compartido. Similar a interfaces de Go/Java, concepts de C++20.
: Sintaxis: `trait Name { fn method(&self); }`
: Fuente: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html)

**Trait Bound**
: Restricción genérica que requiere que un tipo implemente ciertos traits.
: Sintaxis: `fn foo<T: Display + Clone>(x: T)`
: Fuente: [Rust Book - Ch. 10.2](https://doc.rust-lang.org/book/ch10-02-traits.html#trait-bound-syntax)

### U

**unsafe**
: Keyword para código que el compilador no puede verificar como seguro. Permite: deref raw pointers, llamar funciones unsafe, implementar unsafe traits, acceder mutables estáticos.
: Uso: Solo cuando absolutamente necesario, documentar invariantes.
: Fuente: [Rust Book - Ch. 19.1](https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html)

### W

**Workspace**
: Conjunto de crates relacionados que comparten Cargo.lock y target directory.
: Definido en Cargo.toml raíz con `[workspace]`.
: Fuente: [Cargo Book - Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)

---

## Términos de Istio y ztunnel

### A

**Ambient Mesh**
: Arquitectura de Istio sin sidecars. Separa funcionalidad en Layer 4 (ztunnel) y Layer 7 (waypoint).
: Ventajas: Menos overhead, upgrades sin restart, mejor seguridad.
: Fuente: [Istio Ambient Overview](https://istio.io/latest/docs/ambient/overview/)

### C

**CNI (Container Network Interface)**
: Plugin que configura networking de containers. Istio CNI configura iptables para redirección de tráfico.
: Fuente: [Istio CNI Plugin](https://istio.io/latest/docs/setup/additional-setup/cni/)

### H

**HBONE**
: _HTTP-Based Overlay Network Encapsulation_. Protocolo de ztunnel que encapsula TCP sobre HTTP/2 CONNECT con mTLS.
: Puertos: 15008 (inbound), originado desde 15001 (outbound).
: Fuente: [ztunnel ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)

### I

**Istiod**
: Control plane de Istio. Provee: XDS API (configuración), CA (certificados).
: Fuente: [Istio Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)

### L

**Layer 4 (L4)**
: Capa de transporte del modelo OSI (TCP/UDP). ztunnel opera en L4: no parsea HTTP.
: Contraste: Waypoint opera en Layer 7 (HTTP).

**Layer 7 (L7)**
: Capa de aplicación del modelo OSI (HTTP, gRPC). Waypoint proxy maneja políticas L7.

### M

**mTLS (Mutual TLS)**
: Autenticación TLS bidireccional. Tanto cliente como servidor presentan certificados.
: Uso en ztunnel: Todas las conexiones HBONE usan mTLS.
: Fuente: [Istio Security](https://istio.io/latest/docs/concepts/security/)

### R

**RBAC (Role-Based Access Control)**
: Sistema de autorización basado en roles/identidades. ztunnel aplica políticas RBAC L4.
: Ejemplo: Permitir solo `frontend` acceder `backend`.
: Fuente: [Istio Authorization](https://istio.io/latest/docs/reference/config/security/authorization-policy/)

### S

**Sidecar**
: Proxy desplegado junto a cada pod de aplicación. Arquitectura tradicional de Istio.
: Contraste: Ambient no usa sidecars.
: Fuente: [Istio Sidecar](https://istio.io/latest/docs/ops/deployment/architecture/)

**SPIFFE**
: _Secure Production Identity Framework For Everyone_. Estándar para identidades workload.
: Formato: `spiffe://<trust-domain>/ns/<ns>/sa/<sa>`
: Fuente: [spiffe.io](https://spiffe.io/)

### W

**Waypoint Proxy**
: Proxy Envoy opcional en Ambient que maneja funcionalidad Layer 7 (HTTP routing, retries, etc.).
: Despliegue: Separado de apps, compartido por namespace o service.
: Fuente: [Istio Waypoint](https://istio.io/latest/docs/ambient/usage/waypoint/)

**Workload**
: Instancia de aplicación con identidad. En Kubernetes: típicamente un pod con ServiceAccount.
: Fuente: [Istio Workload](https://istio.io/latest/docs/reference/config/networking/workload-entry/)

### X

**XDS (xDiscovery Service)**
: Protocolo gRPC para configuración dinámica. Tipos: LDS (listeners), CDS (clusters), EDS (endpoints), más.
: Origen: Envoy, adoptado por Istio para comunicación con proxies.
: Fuente: [Envoy XDS Protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)

### Z

**ztunnel**
: _Zero-trust tunnel_. Proxy de nodo Layer 4 de Istio Ambient implementado en Rust.
: Responsabilidades: mTLS, RBAC L4, telemetría, redirección de tráfico.
: Fuente: [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md)

---

## Términos de Networking

**ClusterIP**
: Tipo de Service en Kubernetes. IP virtual interna del cluster, no accesible desde fuera.
: Uso: Comunicación intra-cluster.

**DNS (Domain Name System)**
: Sistema de resolución de nombres a IPs. ztunnel intercepta queries DNS en puerto 15053.

**iptables**
: Herramienta de Linux para configurar reglas de firewall/NAT. Istio CNI usa iptables para redirección.
: Comandos: `REDIRECT`, `DNAT`, `PREROUTING`, `OUTPUT`

**mTLS** _(ver arriba en Istio)_

**TCP (Transmission Control Protocol)**
: Protocolo de transporte confiable, orientado a conexión. ztunnel maneja TCP streams.

**TLS (Transport Layer Security)**
: Protocolo criptográfico para comunicación segura. Versión en ztunnel: TLS 1.3 only.

**UDP (User Datagram Protocol)**
: Protocolo de transporte no confiable, sin conexión. ztunnel soporta UDP para DNS.

---

## Acronimos Comunes

| Acronimo | Significado                                       |
| -------- | ------------------------------------------------- |
| API      | Application Programming Interface                 |
| CA       | Certificate Authority                             |
| CLI      | Command Line Interface                            |
| CSR      | Certificate Signing Request                       |
| gRPC     | gRPC Remote Procedure Call                        |
| HRTB     | Higher-Rank Trait Bounds                          |
| HTTP     | Hypertext Transfer Protocol                       |
| L4 / L7  | Layer 4 / Layer 7 (OSI model)                     |
| NLL      | Non-Lexical Lifetimes                             |
| RAII     | Resource Acquisition Is Initialization            |
| RFC      | Request for Comments                              |
| SPIFFE   | Secure Production Identity Framework For Everyone |
| TLS      | Transport Layer Security                          |
| UDS      | Unix Domain Socket                                |
| VIP      | Virtual IP                                        |
| XDS      | xDiscovery Service                                |

---

## Uso del Glosario

- **Buscar término**: Ctrl+F en navegador
- **Términos relacionados**: Siguen enlaces a fuentes para profundizar
- **Contribuir**: Si falta un término clave, sugiere via issue

---

**Última actualización**: 2025-01-07

[← Volver al Roadmap](./00-roadmap.md)
