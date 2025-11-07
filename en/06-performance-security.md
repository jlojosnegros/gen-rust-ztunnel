# Module 06: Performance, Security and Tooling

[← Previous: Testing & Observability](./05-testing-observability.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Architecture →](./07-ztunnel-architecture.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Profile** Rust applications with perf and flamegraph
2. **Benchmark** code with criterion
3. **Identify** hot paths and optimize allocations
4. **Apply** unsafe in a justified and safe manner
5. **Audit** dependencies with cargo-audit and cargo-deny
6. **Organize** projects with workspaces and features
7. **Configure** tooling: clippy, rustfmt, rust-analyzer

**Estimated duration**: 5-7 hours

**Prerequisite**: Modules 01-05

---

## 1. Profiling and Performance

### 1.1 Criterion for Benchmarks

```rust
// benches/my_benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci(n: u64) -> u64 {
    match n {
        0 => 1,
        1 => 1,
        n => fibonacci(n-1) + fibonacci(n-2),
    }
}

fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fibonacci(black_box(20))));
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```

**Cargo.toml**:

```toml
[[bench]]
name = "my_benchmark"
harness = false

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
```

**Execute**:

```bash
cargo bench
# Generates HTML report in target/criterion/
```

**Source**: [Criterion.rs](https://bheisler.github.io/criterion.rs/book/)

### 1.2 Flamegraphs

```bash
# Install
cargo install flamegraph

# Linux: requires perf
sudo sysctl kernel.perf_event_paranoid=-1

# Generate flamegraph
cargo flamegraph --bin my_app
# Opens flamegraph.svg
```

**Interpret**:

- Width = % of CPU time
- Look for wide bars = hot paths

**Source**: [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph)

### 1.3 Profiling in ztunnel

```bash
# Build with debug symbols
cargo build --profile symbols-release

# Execute with perf
perf record --call-graph=dwarf ./target/symbols-release/ztunnel

# Generate flamegraph
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

**Profile in Cargo.toml**:

```toml
[profile.symbols-release]
inherits = "release"
debug = true  # Debug symbols in release
```

---

## 2. Allocation Optimization

### 2.1 Identify Allocations

```rust
// ❌ Unnecessary allocation
fn process(data: &str) -> String {
    data.to_string()  // Allocates String
}

// ✅ Avoid allocation
fn process(data: &str) -> &str {
    data  // No allocation
}

// ❌ Allocation in loop
for i in 0..1000 {
    let s = format!("Number {}", i);  // 1000 allocations
}

// ✅ Reuse buffer
let mut buffer = String::new();
for i in 0..1000 {
    buffer.clear();
    use std::fmt::Write;
    write!(&mut buffer, "Number {}", i).unwrap();
}
```

### 2.2 SmallVec and Tinyvec

```rust
use smallvec::SmallVec;

// Stack allocation for ≤4 elements, heap for more
let mut vec: SmallVec<[i32; 4]> = SmallVec::new();
vec.push(1);
vec.push(2);  // Still on stack
vec.push(3);
vec.push(4);
vec.push(5);  // Now on heap
```

**Benefit**: Avoids heap for common small cases.

### 2.3 Cow (Clone on Write)

```rust
use std::borrow::Cow;

fn process(s: Cow<str>) -> Cow<str> {
    if s.contains("bad") {
        Cow::Owned(s.replace("bad", "good"))  // Allocates only if necessary
    } else {
        s  // No allocation
    }
}

fn main() {
    let s1 = "hello";
    let result1 = process(Cow::Borrowed(s1));  // No allocation

    let s2 = "bad word";
    let result2 = process(Cow::Borrowed(s2));  // Allocates
}
```

---

## 3. unsafe Rust

### 3.1 When to Use unsafe

unsafe allows:

1. Dereference raw pointers
2. Call unsafe functions
3. Access/modify static mutables
4. Implement unsafe traits
5. Access union fields

**Rule**: Only use when **absolutely necessary** and **with exhaustive documentation**.

### 3.2 Justified Example

```rust
// Safe wrapper over unsafe
pub struct Buffer {
    ptr: *mut u8,
    len: usize,
    capacity: usize,
}

impl Buffer {
    pub fn with_capacity(capacity: usize) -> Self {
        let ptr = unsafe {
            // SAFETY: We allocate valid memory for capacity bytes
            std::alloc::alloc(
                std::alloc::Layout::from_size_align(capacity, 1).unwrap()
            )
        };

        Buffer { ptr, len: 0, capacity }
    }

    pub fn push(&mut self, byte: u8) {
        assert!(self.len < self.capacity, "Buffer full");

        unsafe {
            // SAFETY:
            // 1. ptr is valid (allocated in with_capacity)
            // 2. offset is within capacity (checked by assert)
            // 3. only one &mut Buffer exists (Rust guarantees)
            self.ptr.add(self.len).write(byte);
        }
        self.len += 1;
    }
}

impl Drop for Buffer {
    fn drop(&mut self) {
        unsafe {
            // SAFETY: ptr was allocated with alloc(), dealloc with same Layout
            std::alloc::dealloc(
                self.ptr,
                std::alloc::Layout::from_size_align(self.capacity, 1).unwrap()
            );
        }
    }
}
```

**Pattern**: unsafe encapsulated in safe API.

**Source**: [Rustonomicon](https://doc.rust-lang.org/nomicon/)

### 3.3 unsafe in ztunnel

ztunnel uses unsafe **minimally**:

```rust,ignore
// Example: Linux-specific network syscalls
unsafe {
    libc::setsockopt(
        fd,
        libc::SOL_SOCKET,
        libc::SO_MARK,
        &mark as *const _ as *const libc::c_void,
        std::mem::size_of::<u32>() as libc::socklen_t,
    )
}
```

**Justification**: FFI with Linux kernel, necessary for packet marking.

---

## 4. Security and Audits

### 4.1 cargo-audit

```bash
# Install
cargo install cargo-audit

# Execute
cargo audit

# Update vulnerability database
cargo audit --update
```

**Output** (if vulnerabilities exist):

```
Crate:  time
Version: 0.1.43
Warning: segfault on localtime_r
ID:      RUSTSEC-2020-0071
```

**Source**: [RustSec Advisory Database](https://rustsec.org/)

### 4.2 cargo-deny

```bash
cargo install cargo-deny

# Create config
cargo deny init

# Verify
cargo deny check
cargo deny check advisories  # Only vulnerabilities
cargo deny check licenses    # Only licenses
cargo deny check bans        # Banned dependencies
```

**deny.toml**:

```toml
[advisories]
vulnerability = "deny"
unmaintained = "warn"

[licenses]
unlicensed = "deny"
allow = ["MIT", "Apache-2.0", "BSD-3-Clause"]

[bans]
multiple-versions = "warn"
deny = [
    { name = "openssl" },  # We prefer rustls
]
```

### 4.3 Audit in ztunnel

```bash
# ztunnel uses cargo-deny in CI
make cve-check     # Runs cargo deny check advisories
make license-check # Runs cargo deny check licenses
```

**File**: [ztunnel/deny.toml](https://github.com/istio/ztunnel/blob/master/deny.toml)

---

## 5. Workspaces and Features

### 5.1 Workspace

```toml
# Root Cargo.toml
[workspace]
members = [
    "core",
    "cli",
    "server",
]

[workspace.dependencies]
tokio = { version = "1", features = ["full"] }
```

**Benefits**:

- Shared Cargo.lock
- Shared dependencies
- Unified `target/`

### 5.2 Features

```toml
# Cargo.toml
[features]
default = ["tls-aws-lc"]
tls-aws-lc = ["dep:aws-lc-rs"]
tls-ring = ["dep:ring"]
tls-boring = ["dep:boring"]

[dependencies]
aws-lc-rs = { version = "1", optional = true }
ring = { version = "0.17", optional = true }
boring = { version = "4", optional = true }
```

**Use**:

```bash
cargo build --features tls-ring
cargo build --no-default-features --features tls-boring
```

### 5.3 Conditional Compilation

```rust
#[cfg(feature = "tls-ring")]
use ring::aead;

#[cfg(feature = "tls-boring")]
use boring::ssl;

pub fn create_cipher() -> Cipher {
    #[cfg(feature = "tls-ring")]
    {
        Cipher::Ring(aead::CHACHA20_POLY1305)
    }

    #[cfg(feature = "tls-boring")]
    {
        Cipher::Boring(ssl::SslVersion::TLS1_3)
    }
}
```

### 5.4 Features in ztunnel

```toml
[features]
default = ["tls-aws-lc"]
tls-boring = ["dep:boring", "dep:boring-sys", "boring-rustls-provider/fips-only"]
tls-ring = ["dep:ring", "rustls/ring"]
tls-aws-lc = ["dep:ring", "rustls/aws_lc_rs"]
testing = ["dep:rcgen"]
```

**Source**: [ztunnel/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)

---

## 6. Tooling

### 6.1 Clippy

```bash
# Linter
cargo clippy

# As errors (CI)
cargo clippy -- -D warnings

# Auto fix
cargo clippy --fix
```

**Configure lints**:

```toml
[lints.clippy]
all = "warn"
pedantic = "warn"
# Disable specific lints
assigning_clones = "allow"
```

**Source**: [Clippy Lints](https://rust-lang.github.io/rust-clippy/)

### 6.2 rustfmt

```bash
# Format
cargo fmt

# Verify (CI)
cargo fmt -- --check
```

**rustfmt.toml**:

```toml
edition = "2024"
max_width = 100
tab_spaces = 4
```

### 6.3 rust-analyzer

LSP for IDEs. Configuration in VS Code:

```json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "rust-analyzer.cargo.features": "all"
}
```

### 6.4 build.rs

```rust
// build.rs - runs pre-compilation
fn main() {
    // Generate code from .proto
    tonic_build::compile_protos("proto/service.proto").unwrap();

    // Pass variables to compilation
    println!("cargo:rustc-env=BUILD_TIME={}", chrono::Utc::now());

    // Re-run if file changes
    println!("cargo:rerun-if-changed=proto/service.proto");
}
```

**Access in code**:

```rust
const BUILD_TIME: &str = env!("BUILD_TIME");
```

---

## Exercises

### Exercise 1: Benchmark

Benchmark different sum implementations:

```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn sum_loop(n: u64) -> u64 {
    let mut sum = 0;
    for i in 0..n {
        sum += i;
    }
    sum
}

fn sum_formula(n: u64) -> u64 {
    n * (n - 1) / 2
}

fn benchmark(c: &mut Criterion) {
    c.bench_function("sum loop", |b| b.iter(|| sum_loop(black_box(1000))));
    c.bench_function("sum formula", |b| b.iter(|| sum_formula(black_box(1000))));
}

criterion_group!(benches, benchmark);
criterion_main!(benches);
```

### Exercise 2: Configure Secure Project

```toml
# deny.toml
[advisories]
vulnerability = "deny"

[licenses]
allow = ["MIT", "Apache-2.0"]

[bans]
multiple-versions = "deny"
```

```bash
cargo deny check
cargo audit
cargo clippy -- -D warnings
```

---

## Self-Assessment

- [ ] Profile with flamegraph
- [ ] Benchmark with criterion
- [ ] Optimize allocations
- [ ] Use unsafe justifiably
- [ ] Audit with cargo-audit and cargo-deny
- [ ] Organize with workspaces and features
- [ ] Configure clippy, rustfmt, rust-analyzer

---

## Cited Sources

1. **Criterion.rs**. [bheisler.github.io/criterion.rs/book/](https://bheisler.github.io/criterion.rs/book/)
2. **cargo-flamegraph**. [github.com/flamegraph-rs/flamegraph](https://github.com/flamegraph-rs/flamegraph)
3. **Rustonomicon**. [doc.rust-lang.org/nomicon/](https://doc.rust-lang.org/nomicon/)
4. **RustSec**. [rustsec.org](https://rustsec.org/)
5. **Clippy**. [rust-lang.github.io/rust-clippy/](https://rust-lang.github.io/rust-clippy/)
6. **ztunnel/Cargo.toml**. [github.com/istio/ztunnel/blob/master/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)

---

[← Previous: Testing & Observability](./05-testing-observability.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Architecture →](./07-ztunnel-architecture.md)
