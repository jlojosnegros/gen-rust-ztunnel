# Módulo 06: Performance, Seguridad y Tooling

[← Anterior: Testing & Observability](./05-testing-observability.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Architecture →](./07-ztunnel-architecture.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Profilear** aplicaciones Rust con perf y flamegraph
2. **Benchmarkear** código con criterion
3. **Identificar** hot paths y optimizar allocaciones
4. **Aplicar** unsafe de forma justificada y segura
5. **Auditar** dependencias con cargo-audit y cargo-deny
6. **Organizar** proyectos con workspaces y features
7. **Configurar** tooling: clippy, rustfmt, rust-analyzer

**Duración estimada**: 5-7 horas

**Prerequisito**: Módulos 01-05

---

## 1. Profiling y Performance

### 1.1 Criterion para Benchmarks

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

**Ejecutar**:

```bash
cargo bench
# Genera reporte HTML en target/criterion/
```

**Fuente**: [Criterion.rs](https://bheisler.github.io/criterion.rs/book/)

### 1.2 Flamegraphs

```bash
# Instalar
cargo install flamegraph

# Linux: requiere perf
sudo sysctl kernel.perf_event_paranoid=-1

# Generar flamegraph
cargo flamegraph --bin my_app
# Abre flamegraph.svg
```

**Interpretar**:

- Ancho = % de tiempo de CPU
- Buscar barras anchas = hot paths

**Fuente**: [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph)

### 1.3 Profiling en ztunnel

```bash
# Build con símbolos de debug
cargo build --profile symbols-release

# Ejecutar con perf
perf record --call-graph=dwarf ./target/symbols-release/ztunnel

# Generar flamegraph
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

**Profile en Cargo.toml**:

```toml
[profile.symbols-release]
inherits = "release"
debug = true  # Símbolos de debug en release
```

---

## 2. Optimización de Allocaciones

### 2.1 Identificar Allocaciones

```rust
// ❌ Allocación innecesaria
fn process(data: &str) -> String {
    data.to_string()  // Alloca String
}

// ✅ Evitar allocación
fn process(data: &str) -> &str {
    data  // Sin allocación
}

// ❌ Allocación en loop
for i in 0..1000 {
    let s = format!("Number {}", i);  // 1000 allocaciones
}

// ✅ Reusar buffer
let mut buffer = String::new();
for i in 0..1000 {
    buffer.clear();
    use std::fmt::Write;
    write!(&mut buffer, "Number {}", i).unwrap();
}
```

### 2.2 SmallVec y Tinyvec

```rust
use smallvec::SmallVec;

// Stack allocation para ≤4 elementos, heap para más
let mut vec: SmallVec<[i32; 4]> = SmallVec::new();
vec.push(1);
vec.push(2);  // Aún en stack
vec.push(3);
vec.push(4);
vec.push(5);  // Ahora en heap
```

**Beneficio**: Evita heap para casos comunes pequeños.

### 2.3 Cow (Clone on Write)

```rust
use std::borrow::Cow;

fn process(s: Cow<str>) -> Cow<str> {
    if s.contains("bad") {
        Cow::Owned(s.replace("bad", "good"))  // Alloca solo si necesario
    } else {
        s  // No alloca
    }
}

fn main() {
    let s1 = "hello";
    let result1 = process(Cow::Borrowed(s1));  // Sin allocación

    let s2 = "bad word";
    let result2 = process(Cow::Borrowed(s2));  // Alloca
}
```

---

## 3. unsafe Rust

### 3.1 Cuándo Usar unsafe

unsafe permite:

1. Dereferenciar raw pointers
2. Llamar funciones unsafe
3. Acceder/modificar mutables estáticos
4. Implementar unsafe traits
5. Acceder a campos de unions

**Regla**: Solo usar cuando **absolutamente necesario** y **con documentación exhaustiva**.

### 3.2 Ejemplo Justificado

```rust
// Safe wrapper sobre unsafe
pub struct Buffer {
    ptr: *mut u8,
    len: usize,
    capacity: usize,
}

impl Buffer {
    pub fn with_capacity(capacity: usize) -> Self {
        let ptr = unsafe {
            // SAFETY: Allocamos memoria válida para capacity bytes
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
            // 1. ptr es válido (allocado en with_capacity)
            // 2. offset está dentro de capacity (checked por assert)
            // 3. Solo un &mut Buffer existe (Rust garantiza)
            self.ptr.add(self.len).write(byte);
        }
        self.len += 1;
    }
}

impl Drop for Buffer {
    fn drop(&mut self) {
        unsafe {
            // SAFETY: ptr fue allocado con alloc(), dealloc con mismo Layout
            std::alloc::dealloc(
                self.ptr,
                std::alloc::Layout::from_size_align(self.capacity, 1).unwrap()
            );
        }
    }
}
```

**Patrón**: unsafe encapsulado en API safe.

**Fuente**: [Rustonomicon](https://doc.rust-lang.org/nomicon/)

### 3.3 unsafe en ztunnel

ztunnel usa unsafe **mínimamente**:

```rust,ignore
// Ejemplo: syscalls de red específicos de Linux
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

**Justificación**: FFI con kernel de Linux, necesario para marcar paquetes.

---

## 4. Seguridad y Auditorías

### 4.1 cargo-audit

```bash
# Instalar
cargo install cargo-audit

# Ejecutar
cargo audit

# Actualizar DB de vulnerabilidades
cargo audit --update
```

**Output** (si hay vulnerabilidades):

```
Crate:  time
Version: 0.1.43
Warning: segfault on localtime_r
ID:      RUSTSEC-2020-0071
```

**Fuente**: [RustSec Advisory Database](https://rustsec.org/)

### 4.2 cargo-deny

```bash
cargo install cargo-deny

# Crear config
cargo deny init

# Verificar
cargo deny check
cargo deny check advisories  # Solo vulnerabilidades
cargo deny check licenses    # Solo licencias
cargo deny check bans        # Dependencias prohibidas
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
    { name = "openssl" },  # Preferimos rustls
]
```

### 4.3 Auditoría en ztunnel

```bash
# ztunnel usa cargo-deny en CI
make cve-check     # Ejecuta cargo deny check advisories
make license-check # Ejecuta cargo deny check licenses
```

**Archivo**: [ztunnel/deny.toml](https://github.com/istio/ztunnel/blob/master/deny.toml)

---

## 5. Workspaces y Features

### 5.1 Workspace

```toml
# Cargo.toml raíz
[workspace]
members = [
    "core",
    "cli",
    "server",
]

[workspace.dependencies]
tokio = { version = "1", features = ["full"] }
```

**Beneficios**:

- Cargo.lock compartido
- Dependencias compartidas
- `target/` unificado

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

**Usar**:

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

### 5.4 Features en ztunnel

```toml
[features]
default = ["tls-aws-lc"]
tls-boring = ["dep:boring", "dep:boring-sys", "boring-rustls-provider/fips-only"]
tls-ring = ["dep:ring", "rustls/ring"]
tls-aws-lc = ["dep:ring", "rustls/aws_lc_rs"]
testing = ["dep:rcgen"]
```

**Fuente**: [ztunnel/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)

---

## 6. Tooling

### 6.1 Clippy

```bash
# Linter
cargo clippy

# Como errores (CI)
cargo clippy -- -D warnings

# Fix automático
cargo clippy --fix
```

**Configurar lints**:

```toml
[lints.clippy]
all = "warn"
pedantic = "warn"
# Disable specific lints
assigning_clones = "allow"
```

**Fuente**: [Clippy Lints](https://rust-lang.github.io/rust-clippy/)

### 6.2 rustfmt

```bash
# Formatear
cargo fmt

# Verificar (CI)
cargo fmt -- --check
```

**rustfmt.toml**:

```toml
edition = "2024"
max_width = 100
tab_spaces = 4
```

### 6.3 rust-analyzer

LSP para IDEs. Configuración en VS Code:

```json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "rust-analyzer.cargo.features": "all"
}
```

### 6.4 build.rs

```rust
// build.rs - ejecuta pre-compilación
fn main() {
    // Generar código desde .proto
    tonic_build::compile_protos("proto/service.proto").unwrap();

    // Pasar variables a compilación
    println!("cargo:rustc-env=BUILD_TIME={}", chrono::Utc::now());

    // Re-run si cambia archivo
    println!("cargo:rerun-if-changed=proto/service.proto");
}
```

**Acceder en código**:

```rust
const BUILD_TIME: &str = env!("BUILD_TIME");
```

---

## Ejercicios

### Ejercicio 1: Benchmark

Benchmarkea diferentes implementaciones de suma:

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

### Ejercicio 2: Configurar Proyecto Seguro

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

## Autoevaluación

- [ ] Profilear con flamegraph
- [ ] Benchmarkear con criterion
- [ ] Optimizar allocaciones
- [ ] Usar unsafe justificadamente
- [ ] Auditar con cargo-audit y cargo-deny
- [ ] Organizar con workspaces y features
- [ ] Configurar clippy, rustfmt, rust-analyzer

---

## Fuentes Citadas

1. **Criterion.rs**. [bheisler.github.io/criterion.rs/book/](https://bheisler.github.io/criterion.rs/book/)
2. **cargo-flamegraph**. [github.com/flamegraph-rs/flamegraph](https://github.com/flamegraph-rs/flamegraph)
3. **Rustonomicon**. [doc.rust-lang.org/nomicon/](https://doc.rust-lang.org/nomicon/)
4. **RustSec**. [rustsec.org](https://rustsec.org/)
5. **Clippy**. [rust-lang.github.io/rust-clippy/](https://rust-lang.github.io/rust-clippy/)
6. **ztunnel/Cargo.toml**. [github.com/istio/ztunnel/blob/master/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)

---

[← Anterior: Testing & Observability](./05-testing-observability.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Architecture →](./07-ztunnel-architecture.md)
