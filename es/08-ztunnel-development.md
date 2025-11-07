# Módulo 08: Desarrollo en ztunnel

[← Anterior: ztunnel Architecture](./07-ztunnel-architecture.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Codebase →](./09-ztunnel-codebase.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Clonar** y configurar el repositorio ztunnel
2. **Compilar** ztunnel con diferentes features de TLS
3. **Ejecutar** ztunnel localmente (standalone e in-pod)
4. **Testear** con make test y cargo test
5. **Debuggear** con logs, RUST_LOG y herramientas
6. **Verificar** cambios con make presubmit antes de PR

**Duración estimada**: 5-7 horas

**Prerequisito**: Módulos 01-07

---

## 1. Configuración Inicial

### 1.1 Clonar Repositorio

```bash
# Clonar
git clone https://github.com/istio/ztunnel.git
cd ztunnel

# Verificar branch
git branch
# * master

# Ver estructura
ls -la
```

**Estructura principal**:

```
ztunnel/
├── src/              # Código fuente Rust
├── proto/            # Definiciones Protocol Buffers
├── tests/            # Integration tests
├── benches/          # Benchmarks
├── scripts/          # Scripts de desarrollo
├── Cargo.toml        # Configuración del proyecto
├── Makefile          # Comandos de desarrollo
└── README.md         # Documentación principal
```

### 1.2 Dependencias del Sistema

```bash
# Fedora/RHEL
sudo dnf install gcc make cmake perl-core protobuf-compiler

# Ubuntu/Debian
sudo apt-get install build-essential cmake pkg-config libssl-dev protobuf-compiler

# macOS
brew install protobuf cmake
```

**Verificar Rust**:

```bash
rustc --version
# Debería ser 1.90 o superior (verificar README)

# Actualizar si es necesario
rustup update stable
```

**Fuente**: [ztunnel/README.md](https://github.com/istio/ztunnel/blob/master/README.md)

---

## 2. Compilación

### 2.1 Build Básico

```bash
# Build debug (rápido, para desarrollo)
cargo build

# Build release (optimizado, para producción)
cargo build --release

# Verificar binario
./target/debug/ztunnel --help
```

### 2.2 Features de TLS

ztunnel soporta 4 providers de TLS:

```bash
# aws-lc (default)
cargo build

# ring
cargo build --features tls-ring --no-default-features

# boring (FIPS)
cargo build --features tls-boring --no-default-features

# openssl
cargo build --features tls-openssl --no-default-features
```

**Fuente**: [ztunnel/README.md - TLS Providers](https://github.com/istio/ztunnel#tlscrypto-provider)

### 2.3 Build con FIPS (boring)

Para FIPS, editar `.cargo/config.toml`:

```toml
# Para linux/x86_64
[env]
BORING_BSSL_FIPS_PATH = { value = "vendor/boringssl-fips/linux_x86_64", force = true, relative = true }
BORING_BSSL_FIPS_INCLUDE_PATH = { value = "vendor/boringssl-fips/include/", force = true, relative = true }
```

```bash
cargo build --features tls-boring --no-default-features
```

### 2.4 Build con Make

```bash
# Build con Make (usa config del proyecto)
make build

# Build para diferentes features
TLS_MODE=boring make build
TLS_MODE=ring make build
```

### 2.5 Profiles de Compilación

```toml
# Cargo.toml
[profile.release]
opt-level = 3
codegen-units = 1
lto = true

[profile.quick-release]  # Release rápido para desarrollo
inherits = "release"
codegen-units = 16
lto = false
incremental = true
```

```bash
# Build con profile específico
cargo build --profile quick-release
```

---

## 3. Ejecución Local

### 3.1 Modo Standalone (Sin Kubernetes)

El modo más simple para desarrollo:

```bash
# Variables de entorno para standalone
export FAKE_CA="true"                    # Certificados auto-firmados
export XDS_ADDRESS=""                    # Sin XDS (Istiod)
export LOCAL_XDS_PATH=./examples/localhost.yaml  # Config estática
export PROXY_MODE=dedicated              # Modo single-tenant
export PROXY_WORKLOAD_INFO=default/local/default

# Ejecutar (necesita sudo para networking)
sudo -E cargo run --features testing
```

**Output esperado**:

```
INFO ztunnel starting
INFO admin server listening on 127.0.0.1:15000
INFO metrics server listening on 127.0.0.1:15020
```

**Fuente**: [ztunnel/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)

### 3.2 Configuración LOCAL_XDS_PATH

```yaml
# examples/localhost.yaml (ejemplo)
workloads:
  - uid: "cluster1//v1/Pod/default/my-app"
    name: "my-app"
    namespace: "default"
    addresses: ["127.0.0.1"]
    service_account: "default"

services:
  - name: "my-service"
    namespace: "default"
    hostname: "my-service.default.svc.cluster.local"
    addresses: ["10.0.0.1"]
```

### 3.3 Modo In-Pod (Con Netns)

Para testing más realista con network namespaces:

```bash
# Crear netns
sudo ip netns add pod1
sudo ip -n pod1 link set lo up

# Setup veth
sudo ip link add pod1 type veth peer name pod1-eth0
sudo ip link set pod1-eth0 netns pod1
sudo ip link set pod1 up
sudo ip -n pod1 link set pod1-eth0 up
sudo ip addr add dev pod1 10.0.0.1/24
sudo ip -n pod1 addr add dev pod1-eth0 10.0.0.2/24

# Ejecutar ztunnel
PROXY_MODE=shared \
INPOD_UDS=/tmp/ztunnel \
FAKE_CA="true" \
XDS_ADDRESS="" \
LOCAL_XDS_PATH=./examples/localhost.yaml \
sudo -E cargo run --features testing
```

### 3.4 Variables de Entorno Útiles

```bash
# Logging
export RUST_LOG=debug                     # Nivel de log
export RUST_LOG=ztunnel::proxy=trace      # Trace solo en proxy
export LOG_FORMAT=json                    # Output en JSON

# Worker threads
export NUM_WORKER_THREADS=4               # Default: 2

# Puertos
export INBOUND_PLAINTEXT_ADDR=0.0.0.0:15006
export OUTBOUND_ADDR=0.0.0.0:15001
```

---

## 4. Testing

### 4.1 Ejecutar Tests

```bash
# Todos los tests
cargo test

# Con output detallado
cargo test -- --nocapture

# Test específico
cargo test test_workload_store

# Tests en módulo
cargo test proxy::inbound

# Tests de integración
cargo test --test integration_test
```

### 4.2 Make Test

```bash
# Tests con Makefile
make test

# Solo tests que compilan
make check

# Verificar todas las features compilan
make check-features
```

### 4.3 Filtrar Tests

```bash
# Solo tests con "workload" en nombre
cargo test workload

# Ignorar tests lentos
cargo test -- --skip slow_test

# Ejecutar tests ignorados
cargo test -- --ignored
```

### 4.4 Tests en ztunnel

```rust,ignore
// Ejemplo de test en ztunnel
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_proxy_connection() {
        let config = test_config();
        let proxy = Proxy::new(config).await.unwrap();

        // Test logic
        assert!(proxy.is_ready());
    }
}
```

---

## 5. Debugging

### 5.1 Logs con RUST_LOG

```bash
# Nivel global
RUST_LOG=info cargo run

# Por módulo
RUST_LOG=ztunnel::proxy=debug,ztunnel::xds=trace cargo run

# Formato JSON
LOG_FORMAT=json RUST_LOG=debug cargo run
```

**Niveles**: `error`, `warn`, `info`, `debug`, `trace`

### 5.2 Access Logs

```bash
# Habilitar access logs
RUST_LOG=access=info cargo run
```

**Output**:

```
INFO access: connection complete
  src.addr=10.0.0.1:45678
  dst.addr=10.0.0.2:8080
  bytes_sent=1234 bytes_recv=5678
  duration="50ms"
```

### 5.3 Debugger (rust-lldb/rust-gdb)

```bash
# Compilar con símbolos debug
cargo build

# LLDB (macOS)
rust-lldb ./target/debug/ztunnel

# GDB (Linux)
rust-gdb ./target/debug/ztunnel
```

**Comandos básicos**:

```
(lldb) breakpoint set --name main
(lldb) run
(lldb) bt          # Backtrace
(lldb) frame variable  # Variables locales
(lldb) continue
```

### 5.4 Debug con VSCode

`.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "lldb",
      "request": "launch",
      "name": "Debug ztunnel",
      "cargo": {
        "args": ["build", "--features", "testing"]
      },
      "args": [],
      "cwd": "${workspaceFolder}",
      "env": {
        "RUST_LOG": "debug",
        "FAKE_CA": "true",
        "XDS_ADDRESS": ""
      }
    }
  ]
}
```

---

## 6. Pre-Submit Checks

### 6.1 Make Presubmit

```bash
# Ejecutar todos los checks (ANTES de PR)
make presubmit
```

**Incluye**:

1. `check-features` - Verifica todas las features compilan
2. `test` - Todos los tests pasan
3. `lint` - Clippy y linters
4. `gen-check` - Código generado está actualizado

**Debe pasar** sin errores antes de crear PR.

### 6.2 Linting

```bash
# Clippy
make lint
# O directamente
cargo clippy --benches --tests --bins

# Fix automático
make fix
```

### 6.3 Formato

```bash
# Verificar formato
cargo fmt -- --check

# Formatear
cargo fmt
```

### 6.4 Licencias y Seguridad

```bash
# Verificar licencias
make license-check

# Vulnerabilidades
make cve-check
```

---

## 7. Desarrollo Iterativo

### 7.1 Workflow Típico

```bash
# 1. Hacer cambios en código
vim src/proxy/inbound.rs

# 2. Compilar rápido
cargo check

# 3. Ejecutar tests relacionados
cargo test inbound

# 4. Ejecutar localmente
RUST_LOG=debug cargo run --features testing

# 5. Ver logs
tail -f /tmp/ztunnel.log

# 6. Antes de commit
make presubmit
```

### 7.2 Cargo Watch (Auto-rebuild)

```bash
# Instalar
cargo install cargo-watch

# Auto-rebuild en cambios
cargo watch -x check -x test
```

### 7.3 Snippets Útiles

```bash
# Build incremental rápido
cargo build --features testing

# Test solo el modificado
cargo test --lib proxy::inbound::tests::test_connection

# Limpiar y rebuild
cargo clean && cargo build
```

---

## 8. Troubleshooting

### 8.1 Errores Comunes

**Error**: `protoc not found`

```bash
# Solución
sudo apt-get install protobuf-compiler  # Debian/Ubuntu
brew install protobuf                   # macOS
```

**Error**: `permission denied` al ejecutar

```bash
# Solución: ejecutar con sudo
sudo -E cargo run
```

**Error**: Features conflictivas

```bash
# Solución: usar --no-default-features
cargo build --no-default-features --features tls-ring
```

### 8.2 Limpiar Build

```bash
# Limpiar target/
cargo clean

# Limpiar y rebuild
cargo clean && cargo build --release
```

### 8.3 Verificar Versión de Rust

```bash
# Versión actual
rustc --version

# Actualizar
rustup update stable

# Versión requerida por ztunnel
cat rust-toolchain.toml
```

---

## Ejercicio Práctico

### Modificar y Testear ztunnel

1. **Clonar y compilar**:

```bash
git clone https://github.com/istio/ztunnel.git
cd ztunnel
cargo build
```

2. **Agregar un log**:

```rust
// src/proxy/inbound.rs
info!("MI LOG: Nueva conexión inbound");
```

3. **Ejecutar y verificar**:

```bash
RUST_LOG=info cargo run --features testing
# Verificar que aparece "MI LOG" en output
```

4. **Ejecutar tests**:

```bash
cargo test proxy::inbound
```

5. **Presubmit**:

```bash
make presubmit
```

---

## Autoevaluación

- [ ] Compilar ztunnel con diferentes features
- [ ] Ejecutar ztunnel en modo standalone
- [ ] Ejecutar tests con cargo test y make test
- [ ] Configurar logging con RUST_LOG
- [ ] Usar debugger (lldb/gdb)
- [ ] Pasar make presubmit

---

## Fuentes Citadas

1. **ztunnel/README.md**. [github.com/istio/ztunnel/blob/master/README.md](https://github.com/istio/ztunnel/blob/master/README.md)
2. **ztunnel/Development.md**. [github.com/istio/ztunnel/blob/master/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)
3. **ztunnel/Cargo.toml**. [github.com/istio/ztunnel/blob/master/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)
4. **Cargo Book**. [doc.rust-lang.org/cargo/](https://doc.rust-lang.org/cargo/)

---

[← Anterior: ztunnel Architecture](./07-ztunnel-architecture.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: ztunnel Codebase →](./09-ztunnel-codebase.md)
