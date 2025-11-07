# Module 08: Development in ztunnel

[← Previous: ztunnel Architecture](./07-ztunnel-architecture.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Codebase →](./09-ztunnel-codebase.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Clone** and configure the ztunnel repository
2. **Compile** ztunnel with different TLS features
3. **Execute** ztunnel locally (standalone and in-pod)
4. **Test** with make test and cargo test
5. **Debug** with logs, RUST_LOG and tools
6. **Verify** changes with make presubmit before PR

**Estimated duration**: 5-7 hours

**Prerequisite**: Modules 01-07

---

## 1. Initial Setup

### 1.1 Clone Repository

```bash
# Clone
git clone https://github.com/istio/ztunnel.git
cd ztunnel

# Verify branch
git branch
# * master

# View structure
ls -la
```

**Main structure**:

```
ztunnel/
├── src/              # Rust source code
├── proto/            # Protocol Buffer definitions
├── tests/            # Integration tests
├── benches/          # Benchmarks
├── scripts/          # Development scripts
├── Cargo.toml        # Project configuration
├── Makefile          # Development commands
└── README.md         # Main documentation
```

### 1.2 System Dependencies

```bash
# Fedora/RHEL
sudo dnf install gcc make cmake perl-core protobuf-compiler

# Ubuntu/Debian
sudo apt-get install build-essential cmake pkg-config libssl-dev protobuf-compiler

# macOS
brew install protobuf cmake
```

**Verify Rust**:

```bash
rustc --version
# Should be 1.90 or higher (check README)

# Update if necessary
rustup update stable
```

**Source**: [ztunnel/README.md](https://github.com/istio/ztunnel/blob/master/README.md)

---

## 2. Compilation

### 2.1 Basic Build

```bash
# Debug build (fast, for development)
cargo build

# Release build (optimized, for production)
cargo build --release

# Verify binary
./target/debug/ztunnel --help
```

### 2.2 TLS Features

ztunnel supports 4 TLS providers:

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

**Source**: [ztunnel/README.md - TLS Providers](https://github.com/istio/ztunnel#tlscrypto-provider)

### 2.3 Build with FIPS (boring)

For FIPS, edit `.cargo/config.toml`:

```toml
# For linux/x86_64
[env]
BORING_BSSL_FIPS_PATH = { value = "vendor/boringssl-fips/linux_x86_64", force = true, relative = true }
BORING_BSSL_FIPS_INCLUDE_PATH = { value = "vendor/boringssl-fips/include/", force = true, relative = true }
```

```bash
cargo build --features tls-boring --no-default-features
```

### 2.4 Build with Make

```bash
# Build with Make (uses project config)
make build

# Build for different features
TLS_MODE=boring make build
TLS_MODE=ring make build
```

### 2.5 Compilation Profiles

```toml
# Cargo.toml
[profile.release]
opt-level = 3
codegen-units = 1
lto = true

[profile.quick-release]  # Fast release for development
inherits = "release"
codegen-units = 16
lto = false
incremental = true
```

```bash
# Build with specific profile
cargo build --profile quick-release
```

---

## 3. Local Execution

### 3.1 Standalone Mode (Without Kubernetes)

The simplest mode for development:

```bash
# Environment variables for standalone
export FAKE_CA="true"                    # Self-signed certificates
export XDS_ADDRESS=""                    # Without XDS (Istiod)
export LOCAL_XDS_PATH=./examples/localhost.yaml  # Static config
export PROXY_MODE=dedicated              # Single-tenant mode
export PROXY_WORKLOAD_INFO=default/local/default

# Execute (needs sudo for networking)
sudo -E cargo run --features testing
```

**Expected output**:

```
INFO ztunnel starting
INFO admin server listening on 127.0.0.1:15000
INFO metrics server listening on 127.0.0.1:15020
```

**Source**: [ztunnel/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)

### 3.2 LOCAL_XDS_PATH Configuration

```yaml
# examples/localhost.yaml (example)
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

### 3.3 In-Pod Mode (With Netns)

For more realistic testing with network namespaces:

```bash
# Create netns
sudo ip netns add pod1
sudo ip -n pod1 link set lo up

# Setup veth
sudo ip link add pod1 type veth peer name pod1-eth0
sudo ip link set pod1-eth0 netns pod1
sudo ip link set pod1 up
sudo ip -n pod1 link set pod1-eth0 up
sudo ip addr add dev pod1 10.0.0.1/24
sudo ip -n pod1 addr add dev pod1-eth0 10.0.0.2/24

# Execute ztunnel
PROXY_MODE=shared \
INPOD_UDS=/tmp/ztunnel \
FAKE_CA="true" \
XDS_ADDRESS="" \
LOCAL_XDS_PATH=./examples/localhost.yaml \
sudo -E cargo run --features testing
```

### 3.4 Useful Environment Variables

```bash
# Logging
export RUST_LOG=debug                     # Log level
export RUST_LOG=ztunnel::proxy=trace      # Trace only in proxy
export LOG_FORMAT=json                    # JSON output

# Worker threads
export NUM_WORKER_THREADS=4               # Default: 2

# Ports
export INBOUND_PLAINTEXT_ADDR=0.0.0.0:15006
export OUTBOUND_ADDR=0.0.0.0:15001
```

---

## 4. Testing

### 4.1 Execute Tests

```bash
# All tests
cargo test

# With detailed output
cargo test -- --nocapture

# Specific test
cargo test test_workload_store

# Tests in module
cargo test proxy::inbound

# Integration tests
cargo test --test integration_test
```

### 4.2 Make Test

```bash
# Tests with Makefile
make test

# Only tests that compile
make check

# Verify all features compile
make check-features
```

### 4.3 Filter Tests

```bash
# Only tests with "workload" in name
cargo test workload

# Ignore slow tests
cargo test -- --skip slow_test

# Execute ignored tests
cargo test -- --ignored
```

### 4.4 Tests in ztunnel

```rust,ignore
// Example test in ztunnel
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

### 5.1 Logs with RUST_LOG

```bash
# Global level
RUST_LOG=info cargo run

# By module
RUST_LOG=ztunnel::proxy=debug,ztunnel::xds=trace cargo run

# JSON format
LOG_FORMAT=json RUST_LOG=debug cargo run
```

**Levels**: `error`, `warn`, `info`, `debug`, `trace`

### 5.2 Access Logs

```bash
# Enable access logs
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
# Compile with debug symbols
cargo build

# LLDB (macOS)
rust-lldb ./target/debug/ztunnel

# GDB (Linux)
rust-gdb ./target/debug/ztunnel
```

**Basic commands**:

```
(lldb) breakpoint set --name main
(lldb) run
(lldb) bt          # Backtrace
(lldb) frame variable  # Local variables
(lldb) continue
```

### 5.4 Debug with VSCode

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
# Execute all checks (BEFORE PR)
make presubmit
```

**Includes**:

1. `check-features` - Verifies all features compile
2. `test` - All tests pass
3. `lint` - Clippy and linters
4. `gen-check` - Generated code is up to date

**Must pass** without errors before creating PR.

### 6.2 Linting

```bash
# Clippy
make lint
# Or directly
cargo clippy --benches --tests --bins

# Auto fix
make fix
```

### 6.3 Format

```bash
# Verify format
cargo fmt -- --check

# Format
cargo fmt
```

### 6.4 Licenses and Security

```bash
# Verify licenses
make license-check

# Vulnerabilities
make cve-check
```

---

## 7. Iterative Development

### 7.1 Typical Workflow

```bash
# 1. Make code changes
vim src/proxy/inbound.rs

# 2. Fast compile
cargo check

# 3. Execute related tests
cargo test inbound

# 4. Execute locally
RUST_LOG=debug cargo run --features testing

# 5. View logs
tail -f /tmp/ztunnel.log

# 6. Before commit
make presubmit
```

### 7.2 Cargo Watch (Auto-rebuild)

```bash
# Install
cargo install cargo-watch

# Auto-rebuild on changes
cargo watch -x check -x test
```

### 7.3 Useful Snippets

```bash
# Fast incremental build
cargo build --features testing

# Test only the modified one
cargo test --lib proxy::inbound::tests::test_connection

# Clean and rebuild
cargo clean && cargo build
```

---

## 8. Troubleshooting

### 8.1 Common Errors

**Error**: `protoc not found`

```bash
# Solution
sudo apt-get install protobuf-compiler  # Debian/Ubuntu
brew install protobuf                   # macOS
```

**Error**: `permission denied` when executing

```bash
# Solution: execute with sudo
sudo -E cargo run
```

**Error**: Conflicting features

```bash
# Solution: use --no-default-features
cargo build --no-default-features --features tls-ring
```

### 8.2 Clean Build

```bash
# Clean target/
cargo clean

# Clean and rebuild
cargo clean && cargo build --release
```

### 8.3 Verify Rust Version

```bash
# Current version
rustc --version

# Update
rustup update stable

# Version required by ztunnel
cat rust-toolchain.toml
```

---

## Practical Exercise

### Modify and Test ztunnel

1. **Clone and compile**:

```bash
git clone https://github.com/istio/ztunnel.git
cd ztunnel
cargo build
```

2. **Add a log**:

```rust
// src/proxy/inbound.rs
info!("MY LOG: New inbound connection");
```

3. **Execute and verify**:

```bash
RUST_LOG=info cargo run --features testing
# Verify "MY LOG" appears in output
```

4. **Execute tests**:

```bash
cargo test proxy::inbound
```

5. **Presubmit**:

```bash
make presubmit
```

---

## Self-Assessment

- [ ] Compile ztunnel with different features
- [ ] Execute ztunnel in standalone mode
- [ ] Execute tests with cargo test and make test
- [ ] Configure logging with RUST_LOG
- [ ] Use debugger (lldb/gdb)
- [ ] Pass make presubmit

---

## Cited Sources

1. **ztunnel/README.md**. [github.com/istio/ztunnel/blob/master/README.md](https://github.com/istio/ztunnel/blob/master/README.md)
2. **ztunnel/Development.md**. [github.com/istio/ztunnel/blob/master/Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)
3. **ztunnel/Cargo.toml**. [github.com/istio/ztunnel/blob/master/Cargo.toml](https://github.com/istio/ztunnel/blob/master/Cargo.toml)
4. **Cargo Book**. [doc.rust-lang.org/cargo/](https://doc.rust-lang.org/cargo/)

---

[← Previous: ztunnel Architecture](./07-ztunnel-architecture.md) | [Back to Roadmap](./00-roadmap.md) | [Next: ztunnel Codebase →](./09-ztunnel-codebase.md)
