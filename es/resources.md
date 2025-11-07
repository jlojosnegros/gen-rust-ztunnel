# Recursos Curados para el Curso ztunnel

[← Volver al Roadmap](./00-roadmap.md)

Este documento contiene una lista curada y anotada de recursos externos verificados, organizados por tema y mapeados a los módulos del curso.

---

## Documentación Oficial de Rust

### Fundamental (Módulos 01-02)

1. **The Rust Programming Language** (The Book)
   - URL: [doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
   - Descripción: Libro oficial de Rust, cobertura completa desde básico hasta avanzado
   - Capítulos clave: 4 (Ownership), 9 (Error Handling), 10 (Generics/Traits), 13 (Closures/Iterators)
   - Mapeo: Módulos 01, 02

2. **Rust by Example**
   - URL: [doc.rust-lang.org/rust-by-example/](https://doc.rust-lang.org/rust-by-example/)
   - Descripción: Ejemplos ejecutables para aprender Rust pragmáticamente
   - Uso: Complemento práctico al Book
   - Mapeo: Módulos 01, 02

3. **Rust Reference**
   - URL: [doc.rust-lang.org/reference/](https://doc.rust-lang.org/reference/)
   - Descripción: Especificación detallada del lenguaje (no tutorial)
   - Secciones clave: Traits, Lifetimes, Type System
   - Mapeo: Módulos 01, 02 (referencia)

4. **Rust Nomicon** (Rustonomicon)
   - URL: [doc.rust-lang.org/nomicon/](https://doc.rust-lang.org/nomicon/)
   - Descripción: "The Dark Arts of Unsafe Rust"
   - Advertencia: Solo para casos avanzados, evitar unsafe cuando sea posible
   - Mapeo: Módulo 06 (Performance & Security)

### Async Rust (Módulo 03)

5. **Asynchronous Programming in Rust** (Async Book)
   - URL: [rust-lang.github.io/async-book/](https://rust-lang.github.io/async-book/)
   - Descripción: Libro oficial sobre async/await
   - Capítulos clave: 2 (Under the Hood), 3 (async/await), 4 (Pinning), 6 (Multithreaded Executor)
   - Mapeo: Módulo 03

6. **Tokio Tutorial**
   - URL: [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial)
   - Descripción: Tutorial oficial de Tokio, runtime async más usado en Rust
   - Proyectos: mini-redis (excelente para práctica)
   - Mapeo: Módulo 03

7. **Tokio API Documentation**
   - URL: [docs.rs/tokio/](https://docs.rs/tokio/)
   - Descripción: Documentación completa de todas las APIs de Tokio
   - Secciones importantes: tokio::sync, tokio::time, tokio::select!
   - Mapeo: Módulos 03, 04

---

## Crates Esenciales para ztunnel

### Error Handling (Módulo 01)

8. **thiserror**
   - URL: [docs.rs/thiserror/](https://docs.rs/thiserror/)
   - GitHub: [github.com/dtolnay/thiserror](https://github.com/dtolnay/thiserror)
   - Descripción: Derive macro para custom error types
   - Uso en ztunnel: Definir errores de módulos (src/proxy.rs, src/xds.rs)
   - Mapeo: Módulos 01, 08

9. **anyhow**
   - URL: [docs.rs/anyhow/](https://docs.rs/anyhow/)
   - GitHub: [github.com/dtolnay/anyhow](https://github.com/dtolnay/anyhow)
   - Descripción: Flexible error type para aplicaciones
   - Uso en ztunnel: Main y funciones de alto nivel
   - Mapeo: Módulos 01, 08

### Serialization (Módulo 04)

10. **serde**
    - URL: [serde.rs](https://serde.rs)
    - GitHub: [github.com/serde-rs/serde](https://github.com/serde-rs/serde)
    - Descripción: Framework de serialización/deserialización
    - Formatos: JSON (serde_json), YAML (serde_yaml), más
    - Uso en ztunnel: Config parsing, XDS types
    - Mapeo: Módulos 04, 08

11. **prost & tonic**
    - prost URL: [docs.rs/prost/](https://docs.rs/prost/)
    - tonic URL: [docs.rs/tonic/](https://docs.rs/tonic/)
    - Descripción: Protocol Buffers + gRPC para Rust
    - Uso en ztunnel: XDS API (src/xds/, proto/)
    - Mapeo: Módulos 04, 07, 08

### Networking (Módulo 04)

12. **hyper**
    - URL: [hyper.rs](https://hyper.rs)
    - Descripción: HTTP library rápida y correcta
    - Versión en ztunnel: hyper 1.x (HTTP/1, HTTP/2)
    - Mapeo: Módulos 04, 07

13. **rustls**
    - URL: [docs.rs/rustls/](https://docs.rs/rustls/)
    - GitHub: [github.com/rustls/rustls](https://github.com/rustls/rustls)
    - Descripción: TLS library moderna en Rust puro
    - Ventajas: No OpenSSL, memory-safe
    - Uso en ztunnel: mTLS para HBONE
    - Mapeo: Módulos 04, 07

### Observability (Módulo 05)

14. **tracing**
    - URL: [docs.rs/tracing/](https://docs.rs/tracing/)
    - GitHub: [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing)
    - Descripción: Structured logging y distributed tracing
    - Crates relacionados: tracing-subscriber, tracing-appender
    - Uso en ztunnel: Logs, spans, access logs (src/telemetry.rs)
    - Mapeo: Módulos 05, 08

15. **prometheus-client**
    - URL: [docs.rs/prometheus-client/](https://docs.rs/prometheus-client/)
    - Descripción: Cliente Prometheus nativo Rust
    - Uso en ztunnel: Métricas L4 (src/metrics/)
    - Mapeo: Módulos 05, 07, 08

### Testing (Módulo 05)

16. **proptest**
    - URL: [docs.rs/proptest/](https://docs.rs/proptest/)
    - Descripción: Property-based testing (similar a QuickCheck de Haskell)
    - Uso: Generar test cases automáticamente
    - Mapeo: Módulo 05

---

## Istio y ztunnel

### Istio Ambient Mesh (Módulo 07)

17. **Istio Official Documentation**
    - URL: [istio.io/latest/docs/](https://istio.io/latest/docs/)
    - Secciones clave:
      - [Ambient Overview](https://istio.io/latest/docs/ambient/overview/)
      - [Ambient Architecture](https://istio.io/latest/docs/ambient/architecture/)
      - [Waypoint Proxy](https://istio.io/latest/docs/ambient/usage/waypoint/)
    - Mapeo: Módulo 07

18. **Introducing Ambient Mesh** (Blog Post)
    - URL: [istio.io/latest/blog/2022/introducing-ambient-mesh/](https://istio.io/latest/blog/2022/introducing-ambient-mesh/)
    - Fecha: 2022-09-07
    - Descripción: Anuncio oficial de Ambient, motivación y diseño
    - Cita: "Ambient mesh splits Istio's functionality into two distinct layers"
    - Mapeo: Módulo 07

### ztunnel Repository (Módulos 07-10)

19. **ztunnel README**
    - URL: [github.com/istio/ztunnel/blob/master/README.md](https://github.com/istio/ztunnel/blob/master/README.md)
    - Contenido: Feature scope, building, TLS providers, metrics
    - Mapeo: Módulos 07, 08

20. **ztunnel ARCHITECTURE.md**
    - URL: [github.com/istio/ztunnel/blob/master/ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)
    - Contenido: Threading model, ports, design decisions
    - Mapeo: Módulo 07

21. **ztunnel Development.md**
    - URL: [github.com/istio/ztunnel/blob/master/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)
    - Contenido: Local testing, in-pod mode, debugging
    - Mapeo: Módulo 08

22. **ztunnel Issues** (Good First Issues)
    - URL: [github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22](https://github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
    - Descripción: Issues apropiados para primeras contribuciones
    - Mapeo: Módulo 10 (Capstone)

---

## Artículos y Blogs Técnicos

### Error Handling

23. **Error Handling in Rust** - Andrew Gallant (burntsushi)
    - URL: [blog.burntsushi.net/rust-error-handling/](https://blog.burntsushi.net/rust-error-handling/)
    - Fecha: 2020
    - Descripción: Análisis profundo de error handling idiomático
    - Mapeo: Módulo 01

### Async Rust

24. **Async: What is blocking?** - Alice Ryhl
    - URL: [ryhl.io/blog/async-what-is-blocking/](https://ryhl.io/blog/async-what-is-blocking/)
    - Descripción: Qué operaciones bloquean en async y cómo evitarlas
    - Mapeo: Módulo 03

25. **Pin, Unpin, and why Rust needs them** - Cloudflare Blog
    - URL: [blog.cloudflare.com/pin-and-unpin-in-rust/](https://blog.cloudflare.com/pin-and-unpin-in-rust/)
    - Descripción: Explicación clara de Pin y su necesidad
    - Mapeo: Módulo 03

### Performance

26. **The Rust Performance Book**
    - URL: [nnethercote.github.io/perf-book/](https://nnethercote.github.io/perf-book/)
    - Autor: Nicholas Nethercote
    - Descripción: Guía completa de performance en Rust
    - Temas: Profiling, benchmarking, hot paths
    - Mapeo: Módulo 06

---

## RFCs y Diseño de Rust

27. **Non-Lexical Lifetimes (NLL)** - RFC 2094
    - URL: [rust-lang.github.io/rfcs/2094-nll.html](https://rust-lang.github.io/rfcs/2094-nll.html)
    - Descripción: Mejora de borrowing (Rust 2018)
    - Mapeo: Módulo 02

28. **async/await** - RFC 2394
    - URL: [rust-lang.github.io/rfcs/2394-async_await.html](https://rust-lang.github.io/rfcs/2394-async_await.html)
    - Descripción: Diseño de async/await syntax
    - Mapeo: Módulo 03

---

## Comunidad y Soporte

29. **Rust Users Forum**
    - URL: [users.rust-lang.org](https://users.rust-lang.org)
    - Descripción: Foro oficial, excelente para preguntas
    - Uso: Cuando tengas dudas conceptuales

30. **Istio Slack**
    - URL: [istio.slack.com](https://istio.slack.com)
    - Canal relevante: `#ambient`
    - Descripción: Comunidad Istio, preguntas sobre ztunnel
    - Uso: Colaboración en PRs, diseño discussions

31. **This Week in Rust**
    - URL: [this-week-in-rust.org](https://this-week-in-rust.org)
    - Descripción: Newsletter semanal de Rust
    - Contenido: Noticias, crates nuevos, llamados a colaboración

---

## Herramientas

32. **Cargo Book**
    - URL: [doc.rust-lang.org/cargo/](https://doc.rust-lang.org/cargo/)
    - Descripción: Documentación oficial de Cargo
    - Secciones útiles: Workspaces, features, build scripts
    - Mapeo: Módulo 06

33. **Clippy Lints**
    - URL: [rust-lang.github.io/rust-clippy/](https://rust-lang.github.io/rust-clippy/)
    - Descripción: Lista completa de lints de Clippy
    - Uso: Entender y configurar warnings
    - Mapeo: Módulos 06, 08

34. **cargo-audit**
    - GitHub: [github.com/rustsec/rustsec](https://github.com/rustsec/rustsec)
    - Descripción: Auditoría de vulnerabilidades de dependencias
    - Uso: `cargo audit` before releasing
    - Mapeo: Módulo 06

---

## Libros y Recursos Avanzados

35. **Rust Design Patterns**
    - URL: [rust-unofficial.github.io/patterns/](https://rust-unofficial.github.io/patterns/)
    - Descripción: Patrones idiomáticos, anti-patterns
    - Mapeo: Todos los módulos (referencia)

36. **Effective Rust** - David Drysdale
    - URL: [effective-rust.com](https://www.lurklurk.org/effective-rust/)
    - Descripción: 35 formas específicas de mejorar código Rust
    - Estilo: Similar a "Effective C++" de Scott Meyers
    - Mapeo: Módulos 02, 06

---

## Mapeo Rápido: Recurso → Módulos

| Recurso               | Módulos        |
| --------------------- | -------------- |
| The Book              | 01, 02         |
| Async Book            | 03             |
| Tokio Tutorial        | 03, 04         |
| thiserror/anyhow      | 01, 08         |
| serde/prost           | 04, 08         |
| tracing               | 05, 08         |
| Istio Docs            | 07             |
| ztunnel repo          | 07, 08, 09, 10 |
| Rust Performance Book | 06             |

---

## Actualización de Recursos

**Última verificación**: 2025-01-07

**Nota**: Los enlaces y contenidos pueden cambiar. Si encuentras un enlace roto o información desactualizada, por favor repórtalo.

---

[← Volver al Roadmap](./00-roadmap.md)
