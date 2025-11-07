# Curated Resources for the ztunnel Course

[← Back to Roadmap](./00-roadmap.md)

This document contains a curated and annotated list of verified external resources, organized by topic and mapped to course modules.

---

## Official Rust Documentation

### Fundamental (Modules 01-02)

1. **The Rust Programming Language** (The Book)
   - URL: [doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
   - Description: Official Rust book, complete coverage from basic to advanced
   - Key Chapters: 4 (Ownership), 9 (Error Handling), 10 (Generics/Traits), 13 (Closures/Iterators)
   - Mapping: Modules 01, 02

2. **Rust by Example**
   - URL: [doc.rust-lang.org/rust-by-example/](https://doc.rust-lang.org/rust-by-example/)
   - Description: Executable examples to learn Rust pragmatically
   - Use: Practical complement to The Book
   - Mapping: Modules 01, 02

3. **Rust Reference**
   - URL: [doc.rust-lang.org/reference/](https://doc.rust-lang.org/reference/)
   - Description: Detailed language specification (not a tutorial)
   - Key Sections: Traits, Lifetimes, Type System
   - Mapping: Modules 01, 02 (reference)

4. **Rust Nomicon** (Rustonomicon)
   - URL: [doc.rust-lang.org/nomicon/](https://doc.rust-lang.org/nomicon/)
   - Description: "The Dark Arts of Unsafe Rust"
   - Warning: Only for advanced cases, avoid unsafe when possible
   - Mapping: Module 06 (Performance & Security)

### Async Rust (Module 03)

5. **Asynchronous Programming in Rust** (Async Book)
   - URL: [rust-lang.github.io/async-book/](https://rust-lang.github.io/async-book/)
   - Description: Official book about async/await
   - Key Chapters: 2 (Under the Hood), 3 (async/await), 4 (Pinning), 6 (Multithreaded Executor)
   - Mapping: Module 03

6. **Tokio Tutorial**
   - URL: [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial)
   - Description: Official Tokio tutorial, most-used async runtime in Rust
   - Projects: mini-redis (excellent for practice)
   - Mapping: Module 03

7. **Tokio API Documentation**
   - URL: [docs.rs/tokio/](https://docs.rs/tokio/)
   - Description: Complete documentation of all Tokio APIs
   - Important sections: tokio::sync, tokio::time, tokio::select!
   - Mapping: Modules 03, 04

---

## Essential Crates for ztunnel

### Error Handling (Module 01)

8. **thiserror**
   - URL: [docs.rs/thiserror/](https://docs.rs/thiserror/)
   - GitHub: [github.com/dtolnay/thiserror](https://github.com/dtolnay/thiserror)
   - Description: Derive macro for custom error types
   - Use in ztunnel: Define module errors (src/proxy.rs, src/xds.rs)
   - Mapping: Modules 01, 08

9. **anyhow**
   - URL: [docs.rs/anyhow/](https://docs.rs/anyhow/)
   - GitHub: [github.com/dtolnay/anyhow](https://github.com/dtolnay/anyhow)
   - Description: Flexible error type for applications
   - Use in ztunnel: Main and high-level functions
   - Mapping: Modules 01, 08

### Serialization (Module 04)

10. **serde**
    - URL: [serde.rs](https://serde.rs)
    - GitHub: [github.com/serde-rs/serde](https://github.com/serde-rs/serde)
    - Description: Serialization/deserialization framework
    - Formats: JSON (serde_json), YAML (serde_yaml), more
    - Use in ztunnel: Config parsing, XDS types
    - Mapping: Modules 04, 08

11. **prost & tonic**
    - prost URL: [docs.rs/prost/](https://docs.rs/prost/)
    - tonic URL: [docs.rs/tonic/](https://docs.rs/tonic/)
    - Description: Protocol Buffers + gRPC for Rust
    - Use in ztunnel: XDS API (src/xds/, proto/)
    - Mapping: Modules 04, 07, 08

### Networking (Module 04)

12. **hyper**
    - URL: [hyper.rs](https://hyper.rs)
    - Description: Fast and correct HTTP library
    - Version in ztunnel: hyper 1.x (HTTP/1, HTTP/2)
    - Mapping: Modules 04, 07

13. **rustls**
    - URL: [docs.rs/rustls/](https://docs.rs/rustls/)
    - GitHub: [github.com/rustls/rustls](https://github.com/rustls/rustls)
    - Description: Modern TLS library in pure Rust
    - Advantages: No OpenSSL, memory-safe
    - Use in ztunnel: mTLS for HBONE
    - Mapping: Modules 04, 07

### Observability (Module 05)

14. **tracing**
    - URL: [docs.rs/tracing/](https://docs.rs/tracing/)
    - GitHub: [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing)
    - Description: Structured logging and distributed tracing
    - Related crates: tracing-subscriber, tracing-appender
    - Use in ztunnel: Logs, spans, access logs (src/telemetry.rs)
    - Mapping: Modules 05, 08

15. **prometheus-client**
    - URL: [docs.rs/prometheus-client/](https://docs.rs/prometheus-client/)
    - Description: Native Rust Prometheus client
    - Use in ztunnel: L4 metrics (src/metrics/)
    - Mapping: Modules 05, 07, 08

### Testing (Module 05)

16. **proptest**
    - URL: [docs.rs/proptest/](https://docs.rs/proptest/)
    - Description: Property-based testing (similar to Haskell's QuickCheck)
    - Use: Generate test cases automatically
    - Mapping: Module 05

---

## Istio and ztunnel

### Istio Ambient Mesh (Module 07)

17. **Istio Official Documentation**
    - URL: [istio.io/latest/docs/](https://istio.io/latest/docs/)
    - Key sections:
      - [Ambient Overview](https://istio.io/latest/docs/ambient/overview/)
      - [Ambient Architecture](https://istio.io/latest/docs/ambient/architecture/)
      - [Waypoint Proxy](https://istio.io/latest/docs/ambient/usage/waypoint/)
    - Mapping: Module 07

18. **Introducing Ambient Mesh** (Blog Post)
    - URL: [istio.io/latest/blog/2022/introducing-ambient-mesh/](https://istio.io/latest/blog/2022/introducing-ambient-mesh/)
    - Date: 2022-09-07
    - Description: Official Ambient announcement, motivation and design
    - Quote: "Ambient mesh splits Istio's functionality into two distinct layers"
    - Mapping: Module 07

### ztunnel Repository (Modules 07-10)

19. **ztunnel README**
    - URL: [github.com/istio/ztunnel/blob/master/README.md](https://github.com/istio/ztunnel/blob/master/README.md)
    - Content: Feature scope, building, TLS providers, metrics
    - Mapping: Modules 07, 08

20. **ztunnel ARCHITECTURE.md**
    - URL: [github.com/istio/ztunnel/blob/master/ARCHITECTURE.md](https://github.com/istio/ztunnel/blob/master/ARCHITECTURE.md)
    - Content: Threading model, ports, design decisions
    - Mapping: Module 07

21. **ztunnel Development.md**
    - URL: [github.com/istio/ztunnel/blob/master/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)
    - Content: Local testing, in-pod mode, debugging
    - Mapping: Module 08

22. **ztunnel Issues** (Good First Issues)
    - URL: [github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22](https://github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
    - Description: Appropriate issues for first contributions
    - Mapping: Module 10 (Capstone)

---

## Articles and Technical Blogs

### Error Handling

23. **Error Handling in Rust** - Andrew Gallant (burntsushi)
    - URL: [blog.burntsushi.net/rust-error-handling/](https://blog.burntsushi.net/rust-error-handling/)
    - Date: 2020
    - Description: Deep analysis of idiomatic error handling
    - Mapping: Module 01

### Async Rust

24. **Async: What is blocking?** - Alice Ryhl
    - URL: [ryhl.io/blog/async-what-is-blocking/](https://ryhl.io/blog/async-what-is-blocking/)
    - Description: What operations block in async and how to avoid them
    - Mapping: Module 03

25. **Pin, Unpin, and why Rust needs them** - Cloudflare Blog
    - URL: [blog.cloudflare.com/pin-and-unpin-in-rust/](https://blog.cloudflare.com/pin-and-unpin-in-rust/)
    - Description: Clear explanation of Pin and its necessity
    - Mapping: Module 03

### Performance

26. **The Rust Performance Book**
    - URL: [nnethercote.github.io/perf-book/](https://nnethercote.github.io/perf-book/)
    - Author: Nicholas Nethercote
    - Description: Complete guide to performance in Rust
    - Topics: Profiling, benchmarking, hot paths
    - Mapping: Module 06

---

## RFCs and Rust Design

27. **Non-Lexical Lifetimes (NLL)** - RFC 2094
    - URL: [rust-lang.github.io/rfcs/2094-nll.html](https://rust-lang.github.io/rfcs/2094-nll.html)
    - Description: Borrowing improvement (Rust 2018)
    - Mapping: Module 02

28. **async/await** - RFC 2394
    - URL: [rust-lang.github.io/rfcs/2394-async_await.html](https://rust-lang.github.io/rfcs/2394-async_await.html)
    - Description: async/await syntax design
    - Mapping: Module 03

---

## Community and Support

29. **Rust Users Forum**
    - URL: [users.rust-lang.org](https://users.rust-lang.org)
    - Description: Official forum, excellent for questions
    - Use: When you have conceptual questions

30. **Istio Slack**
    - URL: [istio.slack.com](https://istio.slack.com)
    - Relevant channel: `#ambient`
    - Description: Istio community, ztunnel questions
    - Use: Collaboration on PRs, design discussions

31. **This Week in Rust**
    - URL: [this-week-in-rust.org](https://this-week-in-rust.org)
    - Description: Weekly Rust newsletter
    - Content: News, new crates, calls for collaboration

---

## Tools

32. **Cargo Book**
    - URL: [doc.rust-lang.org/cargo/](https://doc.rust-lang.org/cargo/)
    - Description: Official Cargo documentation
    - Useful sections: Workspaces, features, build scripts
    - Mapping: Module 06

33. **Clippy Lints**
    - URL: [rust-lang.github.io/rust-clippy/](https://rust-lang.github.io/rust-clippy/)
    - Description: Complete list of Clippy lints
    - Use: Understand and configure warnings
    - Mapping: Modules 06, 08

34. **cargo-audit**
    - GitHub: [github.com/rustsec/rustsec](https://github.com/rustsec/rustsec)
    - Description: Dependency vulnerability audit
    - Use: `cargo audit` before releasing
    - Mapping: Module 06

---

## Books and Advanced Resources

35. **Rust Design Patterns**
    - URL: [rust-unofficial.github.io/patterns/](https://rust-unofficial.github.io/patterns/)
    - Description: Idiomatic patterns, anti-patterns
    - Mapping: All modules (reference)

36. **Effective Rust** - David Drysdale
    - URL: [effective-rust.com](https://www.lurklurk.org/effective-rust/)
    - Description: 35 specific ways to improve Rust code
    - Style: Similar to "Effective C++" by Scott Meyers
    - Mapping: Modules 02, 06

---

## Quick Mapping: Resource → Modules

| Resource              | Modules        |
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

## Resource Updates

**Last verified**: 2025-01-07

**Note**: Links and content may change. If you find a broken link or outdated information, please report it.

---

[← Back to Roadmap](./00-roadmap.md)
