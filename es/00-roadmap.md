# Curso ztunnel: De Rust Intermedio a Contribuidor de Istio Ambient

## Visión General

Este curso te llevará desde un conocimiento intermedio de Rust hasta la capacidad de contribuir efectivamente al proyecto **ztunnel**, el proxy de nodo de Istio Ambient Mesh. Está diseñado específicamente para programadores con experiencia sustancial en C++, familiaridad con Go/Python/Java, y conocimientos básicos de Rust (equivalente a haber leído "The Rust Programming Language" y realizado proyectos pequeños).

**Repositorio objetivo:** [github.com/istio/ztunnel](https://github.com/istio/ztunnel)

## Objetivos de Aprendizaje

Al completar este curso, serás capaz de:

1. **Dominar conceptos avanzados de Rust** necesarios para ztunnel: ownership complejo, lifetimes, async/await, programación de red, manejo de errores idiomático
2. **Comprender la arquitectura de ztunnel** y su rol en Istio Ambient Mesh
3. **Navegar y entender el código base** de ztunnel con confianza
4. **Compilar, ejecutar, depurar y testear** ztunnel localmente
5. **Contribuir con PRs** de calidad al proyecto (desde pequeñas mejoras hasta características medianas)
6. **Aplicar herramientas del ecosistema Rust** para desarrollo, testing, observabilidad y performance

## Perfil del Estudiante

### Prerequisitos

- **Experiencia en C++**: ~20 años, dominio de RAII, templates, concurrencia
- **Familiaridad con Go, Python o Java**: al menos proyectos de tamaño medio
- **Rust básico**:
  - Has leído "The Rust Programming Language" (o equivalente)
  - Has completado algunos pet projects en Rust
  - Entiendes conceptos básicos: ownership, borrowing, pattern matching, Result/Option
- **Sistemas y redes**: comprensión de TCP/IP, TLS, protocolos HTTP
- **Línea de comandos**: fluidez con bash, git, make

### Lo que NO necesitas saber previamente

- Async en Rust (lo cubriremos en profundidad)
- Istio o service meshes (lo explicaremos desde cero)
- Desarrollo de proxies o proyectos de networking complejos en Rust

## Estructura del Curso

El curso está organizado en 10 módulos progresivos más recursos de referencia:

### Módulo 00: Roadmap y Configuración

**Archivo:** [00-roadmap.md](./00-roadmap.md) (este documento)

- Visión general del curso
- Instalación del entorno de desarrollo
- Cómo usar este curso

### Módulo 01: Fundamentos de Rust (Repaso Acelerado)

**Archivo:** [01-rust-foundations.md](./01-rust-foundations.md)
**Duración estimada:** 4-6 horas
**Objetivos:**

- Repaso rápido de sintaxis y conceptos core con enfoque en diferencias vs C++/Go
- Traits vs interfaces/templates
- Pattern matching avanzado
- Error handling idiomático (Result, ?, thiserror, anyhow)
- Módulos y visibilidad
- Macros declarativas básicas

### Módulo 02: Ownership, Borrowing y Lifetimes en Profundidad

**Archivo:** [02-ownership-deep-dive.md](./02-ownership-deep-dive.md)
**Duración estimada:** 6-8 horas
**Objetivos:**

- Ownership vs RAII de C++: similitudes y diferencias críticas
- Borrowing: reglas, lifetime elision, casos complejos
- Lifetimes: anotaciones, bounds, higher-rank trait bounds (HRTB)
- Interior mutability: Cell, RefCell, Mutex, RwLock
- Smart pointers: Box, Rc, Arc y cuándo usarlos
- Casos comunes en ztunnel

### Módulo 03: Async Rust y Tokio

**Archivo:** [03-async-rust.md](./03-async-rust.md)
**Duración estimada:** 8-10 horas
**Objetivos:**

- Futures, async/await: modelo de ejecución
- Pin y por qué existe
- Send/Sync: thread safety en async
- Tokio: runtime, tasks, spawn
- Canales: mpsc, oneshot, broadcast, watch
- Timeouts, select!, backpressure, cancelación
- Comparación con async en Go/C++20

### Módulo 04: Networking e I/O en Rust

**Archivo:** [04-networking-io.md](./04-networking-io.md)
**Duración estimada:** 6-8 horas
**Objetivos:**

- TCP/UDP con Tokio
- TLS/mTLS: rustls, certificados, identidades
- Serialización: Serde (JSON, YAML)
- Protobuf y gRPC: prost, tonic
- HTTP/2: hyper, h2
- Mini-proyecto: servicio echo con TLS

### Módulo 05: Testing y Observabilidad

**Archivo:** [05-testing-observability.md](./05-testing-observability.md)
**Duración estimada:** 6-8 horas
**Objetivos:**

- Unit tests, integration tests, doc tests
- Testing async: tokio::test
- Mocks y fakes para I/O de red
- Property-based testing: proptest
- Tracing: spans, events, structured logging
- Métricas: Prometheus, prometheus-client
- Correlación de requests

### Módulo 06: Performance, Seguridad y Tooling

**Archivo:** [06-performance-security.md](./06-performance-security.md)
**Duración estimada:** 5-7 horas
**Objetivos:**

- Profiling: perf, flamegraph, criterion
- Identificar hot paths de allocación
- Uso justificado de unsafe (y cuándo evitarlo)
- Auditorías de seguridad: cargo-audit, cargo-deny
- Workspaces, features, build.rs
- Clippy, rustfmt, rust-analyzer
- CI/CD patterns

### Módulo 07: Arquitectura de ztunnel e Istio Ambient

**Archivo:** [07-ztunnel-architecture.md](./07-ztunnel-architecture.md)
**Duración estimada:** 4-6 horas
**Objetivos:**

- Istio Ambient Mesh: qué resuelve, arquitectura general
- Rol de ztunnel como node proxy Layer 4
- HBONE: HTTP-Based Overlay Network Encapsulation
- Interacción con Istiod (XDS), waypoints, CNI
- Threading model: admin vs worker runtimes
- Puertos y flujos de tráfico
- Manejo de identidades y certificados

### Módulo 08: Desarrollo en ztunnel

**Archivo:** [08-ztunnel-development.md](./08-ztunnel-development.md)
**Duración estimada:** 5-7 horas
**Objetivos:**

- Clonar y configurar el repositorio
- Compilación: features de TLS (aws-lc, ring, boring/FIPS, openssl)
- Ejecución local: modo standalone vs in-pod
- Testing: make test, cargo test, tests específicos
- Debugging: logs, RUST_LOG, tracing, rust-lldb/gdb
- Pre-submit checks: make presubmit

### Módulo 09: Tour Guiado del Código de ztunnel

**Archivo:** [09-ztunnel-codebase.md](./09-ztunnel-codebase.md)
**Duración estimada:** 8-10 horas
**Objetivos:**

- Mapa de directorios y módulos principales
- Puntos de entrada: main.rs, app.rs
- Flujo end-to-end de un request
- Módulos core: proxy (inbound/outbound), state, xds, identity, rbac
- Patrones idiomáticos de Rust en ztunnel
- Convenciones de estilo y documentación
- Cómo leer PRs y issues

### Módulo 10: Proyecto Capstone

**Archivo:** [10-capstone.md](./10-capstone.md)
**Duración estimada:** 10-15 horas
**Objetivos:**

- Realizar una contribución real o simulada
- Opciones: agregar test, mejorar observabilidad, refactor pequeño, documentación
- Checklist de PR: tests, benchmarks, linting, CI
- Code review: cómo responder a feedback
- Issues "good first" verificados
- Evaluación con rúbrica

### Recursos de Referencia

- **[resources.md](./resources.md)**: Lista curada y anotada de recursos externos
- **[glossary.md](./glossary.md)**: Glosario de términos (Rust/Istio/ztunnel) con fuentes

## Cómo Usar Este Curso

### Modalidad de Estudio Recomendada

1. **Progresión lineal** (recomendado para la primera pasada): Módulos 01→10 en orden
2. **Módulos independientes** (si ya tienes experiencia en algunas áreas): Puedes saltar módulos que domines, pero **Módulo 02 (Ownership)** y **Módulo 03 (Async)** son críticos
3. **Referencia rápida**: Usa resources.md y glossary.md cuando necesites consultar conceptos

### Tiempo Total Estimado

- **Tiempo mínimo** (si saltas módulos conocidos): 30-40 horas
- **Tiempo completo** (todos los módulos + capstone): 60-80 horas
- **Ritmo sugerido**: 4-6 semanas a tiempo parcial (10-15h/semana)

### Ejercicios y Evaluación

Cada módulo incluye:

- **Ejemplos ejecutables**: todos los ejemplos compilan (o indican explícitamente cómo ejecutarlos)
- **Ejercicios guiados**: problemas paso a paso con soluciones
- **Desafío final**: proyecto pequeño que integra conceptos del módulo
- **Autoevaluación**: checklist de conceptos que debes dominar antes de continuar

### Convenciones del Curso

#### Bloques de Código

```rust
// Ejemplo completo y ejecutable
fn main() {
    println!("Compila y ejecuta sin errores");
}
```

```rust,ignore
// Fragmento parcial (no compila solo, necesita contexto)
impl SomeTrait for SomeType {
    // ...
}
```

#### Comparaciones con Otros Lenguajes

Se usan bloques con etiquetas para comparar:

```cpp
// C++: RAII manual
std::unique_ptr<Resource> r = std::make_unique<Resource>();
```

```rust
// Rust: Ownership automático
let r = Resource::new(); // Drop al salir de scope
```

#### Fuentes y Verificación

Cada afirmación técnica está respaldada por fuentes verificables. Al final de cada módulo:

```
## Fuentes Citadas
1. [Rust Reference - Ownership](https://doc.rust-lang.org/reference/...)
2. [Tokio Documentation](https://tokio.rs/...)
```

#### Errores Comunes

Cada módulo incluye sección "Errores Comunes y Cómo Evitarlos" con casos reales.

## Configuración del Entorno de Desarrollo

### Instalación de Rust

```bash
# Instalar rustup (gestor de toolchains)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Configurar PATH (agregar a ~/.bashrc o ~/.zshrc)
source "$HOME/.cargo/env"

# Verificar instalación
rustc --version  # Debería mostrar 1.90 o superior
cargo --version

# Instalar toolchain estable (ztunnel usa Rust 2024 edition)
rustup default stable
rustup update
```

### Herramientas Esenciales

```bash
# Componentes del toolchain
rustup component add clippy      # Linter
rustup component add rustfmt     # Formateador
rustup component add rust-src    # Código fuente (para rust-analyzer)
rustup component add rust-analyzer  # Language server

# Herramientas adicionales via cargo
cargo install cargo-watch        # Auto-recompilación
cargo install cargo-edit         # Gestión de dependencias (cargo add/rm)
cargo install cargo-audit        # Auditoría de seguridad
cargo install cargo-deny         # Validación de licencias/advisories
cargo install flamegraph         # Profiling (Linux)
cargo install cargo-expand       # Expansión de macros
```

### Editor / IDE

**Recomendaciones** (con rust-analyzer):

- **VS Code** con extensión "rust-analyzer"
- **Neovim** con LSP + rust-analyzer
- **IntelliJ IDEA** con plugin Rust

**Configuración mínima de VS Code**:

```json
// .vscode/settings.json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "editor.formatOnSave": true,
  "[rust]": {
    "editor.defaultFormatter": "rust-lang.rust-analyzer"
  }
}
```

### Entorno para ztunnel

```bash
# Clonar el repositorio
git clone https://github.com/istio/ztunnel.git
cd ztunnel

# Verificar que compila (usa aws-lc por defecto)
cargo build

# Ejecutar tests
cargo test

# Verificar pre-submit
make presubmit
```

**Dependencias del sistema** (Linux):

```bash
# Fedora/RHEL
sudo dnf install gcc make cmake perl-core protobuf-compiler

# Ubuntu/Debian
sudo apt-get install build-essential cmake pkg-config libssl-dev protobuf-compiler
```

### Entorno Opcional: Contenedores y Kubernetes

Para ejecutar ztunnel en un entorno completo de Istio:

```bash
# kind (Kubernetes in Docker)
GO111MODULE="on" go install sigs.k8s.io/kind@latest

# kubectl
# Sigue https://kubernetes.io/docs/tasks/tools/

# istioctl (opcional, para deploy de Istio Ambient)
curl -L https://istio.io/downloadIstio | sh -
```

**Nota**: Los módulos 07-09 incluyen instrucciones detalladas para setup de entorno de desarrollo local.

## Estructura de Archivos del Curso

```
curso-ztunnel/
├── es/                          # Versión en español
│   ├── 00-roadmap.md           # Este archivo
│   ├── 01-rust-foundations.md
│   ├── 02-ownership-deep-dive.md
│   ├── 03-async-rust.md
│   ├── 04-networking-io.md
│   ├── 05-testing-observability.md
│   ├── 06-performance-security.md
│   ├── 07-ztunnel-architecture.md
│   ├── 08-ztunnel-development.md
│   ├── 09-ztunnel-codebase.md
│   ├── 10-capstone.md
│   ├── resources.md
│   └── glossary.md
└── en/                          # Versión en inglés
    ├── 00-roadmap.md
    ├── ...
    └── glossary.md
```

## Metodología Pedagógica

### Principios

1. **Rigor absoluto**: toda afirmación verificable con fuentes oficiales
2. **Ejemplos significativos**: código ejecutable relevante a ztunnel/networking/seguridad
3. **Puentes conceptuales**: conexiones explícitas entre Rust y C++/Go/Java
4. **Progresión medible**: hitos claros y autoevaluación en cada módulo
5. **Foco en ztunnel**: todos los conceptos se anclan en casos de uso reales del proyecto

### Ritmo de Aprendizaje

**Módulos 01-02** (Repaso Rust básico):

- Si ya dominas ownership/borrowing: 1-2 días
- Si necesitas refuerzo: 3-5 días

**Módulos 03-06** (Async, networking, tooling):

- Núcleo del curso: 2-3 semanas
- No saltarlos; son críticos para ztunnel

**Módulos 07-09** (ztunnel específico):

- 1-2 semanas con experimentación práctica

**Módulo 10** (Capstone):

- 1-2 semanas para contribución de calidad

## Recursos de Ayuda

### Comunidad

- **Istio Slack**: [istio.slack.com](https://istio.slack.com) - Canal #ambient
- **GitHub Issues**: [github.com/istio/ztunnel/issues](https://github.com/istio/ztunnel/issues)
- **Rust Users Forum**: [users.rust-lang.org](https://users.rust-lang.org)

### Documentación Oficial

- **Rust**: [doc.rust-lang.org](https://doc.rust-lang.org)
- **Tokio**: [tokio.rs](https://tokio.rs)
- **Istio**: [istio.io/latest/docs](https://istio.io/latest/docs)
- **ztunnel README**: [github.com/istio/ztunnel/blob/master/README.md](https://github.com/istio/ztunnel/blob/master/README.md)

## Política de Verificación

Este curso sigue estricta política de verificación:

- ✅ **Solo información verificable** de fuentes oficiales (docs, repos, RFCs, artículos técnicos reconocidos)
- ✅ **Citas con atribución** cuando se usan ideas/ejemplos de terceros
- ✅ **Enlaces a fuentes** al final de cada módulo
- ❌ **No hay especulación** ni información no verificada
- ❌ **No se inventan APIs** ni comportamientos

Si encuentras errores o información desactualizada, por favor reporta via issues.

## Siguientes Pasos

1. ✅ **Verifica tu entorno**: [Configuración del Entorno](#configuración-del-entorno-de-desarrollo)
2. ✅ **Evalúa tus conocimientos**: Lee el [Perfil del Estudiante](#perfil-del-estudiante)
3. ➡️ **Comienza el Módulo 01**: [Fundamentos de Rust](./01-rust-foundations.md)

---

## Fuentes Citadas

1. **The Rust Programming Language** (The Book). [doc.rust-lang.org/book/](https://doc.rust-lang.org/book/) - Referencia base para conceptos de Rust
2. **ztunnel Repository**. [github.com/istio/ztunnel](https://github.com/istio/ztunnel) - Repositorio oficial del proyecto
3. **Istio Ambient Mesh Documentation**. [istio.io/latest/docs/ambient/](https://istio.io/latest/docs/ambient/) - Documentación oficial de Ambient
4. **Rust Edition Guide - 2024**. [doc.rust-lang.org/edition-guide/](https://doc.rust-lang.org/edition-guide/) - Información sobre ediciones de Rust
5. **Tokio Tutorial**. [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial) - Tutorial oficial de async Rust con Tokio

---

**Licencia del Curso**: Este material educativo se proporciona bajo la misma licencia que ztunnel (Apache 2.0). El código fuente de ztunnel está © Istio Authors.

**Última actualización**: 2025-01-07
