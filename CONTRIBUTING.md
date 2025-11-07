# Guía para Extender el Curso

## Estado Actual del Curso

### ✅ Módulos Completados (Español) - CURSO COMPLETO

| Módulo | Archivo                          | Estado      | Líneas | Contenido                                                 |
| ------ | -------------------------------- | ----------- | ------ | --------------------------------------------------------- |
| 00     | `es/00-roadmap.md`               | ✅ Completo | 464    | Visión general, configuración, estructura                 |
| 01     | `es/01-rust-foundations.md`      | ✅ Completo | 1,210  | Traits, pattern matching, error handling, módulos, macros |
| 02     | `es/02-ownership-deep-dive.md`   | ✅ Completo | 994    | Ownership, borrowing, lifetimes, smart pointers           |
| 03     | `es/03-async-rust.md`            | ✅ Completo | 1,046  | Async/await, Tokio, Future, Pin, canales                  |
| 04     | `es/04-networking-io.md`         | ✅ Completo | 972    | TCP/UDP, TLS/mTLS, Serde, Protobuf, gRPC                  |
| 05     | `es/05-testing-observability.md` | ✅ Completo | 686    | Testing, tracing, Prometheus metrics                      |
| 06     | `es/06-performance-security.md`  | ✅ Completo | 577    | Profiling, benchmarks, unsafe, auditorías                 |
| 07     | `es/07-ztunnel-architecture.md`  | ✅ Completo | 679    | Ambient Mesh, HBONE, threading, flujos de tráfico         |
| 08     | `es/08-ztunnel-development.md`   | ✅ Completo | 620    | Build, testing, debugging, presubmit                      |
| 09     | `es/09-ztunnel-codebase.md`      | ✅ Completo | 652    | Tour del código, patrones, flujos E2E                     |
| 10     | `es/10-capstone.md`              | ✅ Completo | 739    | Proyecto final, contribución real                         |
| -      | `es/resources.md`                | ✅ Completo | 307    | Lista curada de 36 recursos verificados                   |
| -      | `es/glossary.md`                 | ✅ Completo | 371    | 60+ términos con definiciones y fuentes                   |

**Total**: 9,317 líneas de contenido técnico riguroso

### 🌍 Traducción al Inglés - ✅ COMPLETADA

Todos los módulos han sido traducidos profesionalmente al inglés manteniendo:

- ✅ Rigor técnico
- ✅ Enlaces a fuentes
- ✅ Estructura de ejercicios
- ✅ Ejemplos ejecutables
- ✅ Bloques de código intactos
- ✅ Terminología técnica apropiada

**Ubicación**: `/en/` - 13 archivos (9,318 líneas)
**Fecha completada**: 2025-11-07

---

## Cómo Extender el Curso (Módulos Adicionales)

### Principios Fundamentales (OBLIGATORIOS)

1. **Rigor absoluto**: Solo información verificable de fuentes oficiales
2. **Citas con atribución**: Toda afirmación técnica debe tener fuente al final del módulo
3. **Ejemplos ejecutables**: Todo código debe compilar o indicar explícitamente si es fragmento parcial
4. **Puentes conceptuales**: Comparar con C++/Go/Java cuando acelere comprensión
5. **Foco en ztunnel**: Anclar conceptos en casos de uso reales del proyecto

### Estructura de Cada Módulo

````markdown
# Módulo XX: Título

[← Anterior](./XX.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente →](./XX.md)

## Objetivos del Módulo

- Lista numerada de objetivos específicos y medibles
- 5-7 objetivos máximo

**Duración estimada**: X-Y horas
**Prerequisito**: Módulos previos

---

## 1. Primera Sección Principal

### 1.1 Subsección

Explicación clara y concisa.

**Ejemplo ejecutable**:

```rust
// Código que compila
fn main() {
    println!("Hello");
}
```
````

**Comparación con C++/Go** (cuando sea relevante):

```cpp
// C++: Equivalente
```

**Fuente**: [Enlace a documentación oficial](https://...)

### 1.2 Siguiente Subsección

...

---

## 2. Segunda Sección Principal

...

---

## Ejercicios Guiados

### Ejercicio 1: Título Descriptivo

Descripción del ejercicio.

```rust
// Código inicial o esqueleto
```

<details>
<summary>Solución</summary>

```rust
// Solución completa
```

**Aprendizajes**:

- Punto clave 1
- Punto clave 2

</details>

---

## Desafío Final

Proyecto integrador que use conceptos del módulo.

**Especificaciones**:

1. Requisito claro
2. Criterios de éxito
3. Pistas si es necesario

---

## Errores Comunes y Cómo Evitarlos

1. **Error típico**: Descripción
   - ❌ Código incorrecto
   - ✅ Código correcto

---

## Autoevaluación

- [ ] Checklist de conceptos que debes dominar
- [ ] 5-10 items verificables

---

## Lecturas y Recursos

### Documentación Oficial

1. [Título](URL) - Descripción breve

### Artículos Técnicos

...

---

## Fuentes Citadas

1. **Título**. [URL](URL) - "Cita breve ≤25 palabras si aplica"
2. ...

---

[← Anterior](./XX.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente →](./XX.md)

````

---

## Referencia de Contenido por Módulo (Ya Completados)

Esta sección sirve como referencia para entender qué cubre cada módulo completado, o para crear módulos adicionales opcionales en el futuro.

### Módulo 03: Async Rust y Tokio ✅

**Secciones cubiertas**:
1. Futures y el trait Future
   - `poll()`, `Pin<&mut Self>`, `Context`
   - Ejemplo: implementar Future manual
2. async/await syntax
   - Desugaring de async fn
   - Comparación con Go goroutines, C++20 coroutines
3. Pin y Unpin
   - Por qué existe Pin
   - Self-referential structs
4. Send y Sync en async
   - `.await` across threads
   - Common pitfalls
5. Tokio runtime
   - `#[tokio::main]`, `tokio::spawn`
   - Work-stealing scheduler
6. Canales: mpsc, oneshot, broadcast, watch
7. select!, timeouts, cancellation
8. Backpressure

**Fuentes clave**:
- [Async Rust Book](https://rust-lang.github.io/async-book/)
- [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
- [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

**Ejemplo de ztunnel**: `src/proxy/inbound.rs` - async handlers

---

### Módulo 04: Networking e I/O ✅

**Secciones cubiertas**:
1. TCP/UDP con Tokio
   - `TcpListener`, `TcpStream`, `UdpSocket`
   - Ejemplo: echo server async
2. TLS con rustls
   - `rustls::ClientConfig`, `ServerConfig`
   - Certificados, cipher suites
3. mTLS
   - Client certificates
   - Verificación de identidad
4. Serialización con Serde
   - JSON, YAML, custom formats
5. Protobuf con prost
   - `.proto` files, code generation
   - `build.rs` setup
6. gRPC con tonic
   - Service definitions
   - Client y server
7. HTTP/2 con hyper/h2
   - CONNECT method (para HBONE)

**Fuentes clave**:
- [Tokio TCP](https://tokio.rs/tokio/tutorial/io)
- [rustls documentation](https://docs.rs/rustls/)
- [prost](https://docs.rs/prost/), [tonic](https://docs.rs/tonic/)
- [hyper](https://hyper.rs)

**Ejemplo de ztunnel**: `src/proxy/h2/` - HTTP/2 CONNECT implementation

---

### Módulo 05: Testing y Observabilidad ✅

**Secciones cubiertas**:
1. Unit tests, integration tests
   - `#[cfg(test)]`, `#[test]`
   - `tests/` directory
2. Testing async
   - `#[tokio::test]`
   - Mock async I/O
3. Property-based testing (proptest)
4. tracing
   - Spans, events, subscribers
   - `#[instrument]`
5. Structured logging
   - JSON output
   - Log levels y filtering
6. Métricas con prometheus-client
   - Counters, gauges, histograms
   - Exporting /metrics endpoint
7. Correlación de requests
   - Trace IDs, baggage

**Fuentes clave**:
- [Rust Book - Testing](https://doc.rust-lang.org/book/ch11-00-testing.html)
- [tracing documentation](https://docs.rs/tracing/)
- [prometheus-client](https://docs.rs/prometheus-client/)

**Ejemplo de ztunnel**: `src/telemetry.rs`, `src/metrics/`

---

### Módulo 06: Performance, Seguridad y Tooling ✅

**Secciones cubiertas**:
1. Profiling
   - `perf`, `flamegraph`
   - Criterion benchmarks
2. Identificar allocaciones
   - `cargo-flamegraph`, heap profiling
3. unsafe Rust
   - Cuándo es necesario
   - Invariantes y documentación
4. Auditorías de seguridad
   - `cargo-audit`, `cargo-deny`
   - Revisión de advisories
5. Workspaces
   - Multi-crate projects
   - Shared dependencies
6. Features
   - Conditional compilation
   - Feature flags
7. build.rs
   - Code generation
   - Proto compilation
8. Clippy, rustfmt, rust-analyzer

**Fuentes clave**:
- [Rust Performance Book](https://nnethercote.github.io/perf-book/)
- [Cargo Book - Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [cargo-audit](https://github.com/rustsec/rustsec)

**Ejemplo de ztunnel**: `Cargo.toml` features, `build.rs`

---

### Módulo 08: Desarrollo en ztunnel ✅

**Secciones cubiertas**:
1. Clonar y setup del repo
2. Compilación
   - Features de TLS (aws-lc, ring, boring, openssl)
   - `cargo build --features ...`
3. Ejecución local
   - Modo standalone (FAKE_CA, XDS_ADDRESS="")
   - In-pod mode (netns setup)
4. Testing
   - `make test`, `cargo test`
   - Tests específicos
5. Debugging
   - RUST_LOG levels
   - rust-lldb/gdb
   - Tracing en producción
6. Pre-submit checks
   - `make presubmit`
   - Clippy, tests, format

**Fuentes clave**:
- [ztunnel Development.md](https://github.com/istio/ztunnel/blob/master/Development.md)
- [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md)

---

### Módulo 09: Tour Guiado del Código ✅

**Secciones cubiertas**:
1. Mapa de directorios
   - `src/proxy/`, `src/state/`, `src/xds/`, etc.
2. Puntos de entrada
   - `main.rs` → `app.rs` → runtimes
3. Flujo end-to-end de request
   - Diagrama de secuencia con archivos
4. Módulos core detallados
   - `proxy/inbound.rs`, `proxy/outbound.rs`
   - `state.rs`, `xds/client.rs`
5. Patrones idiomáticos
   - Uso de Arc, RwLock
   - Error handling con thiserror
6. Convenciones de estilo
   - Naming, modules, docs
7. Cómo leer PRs y issues

**Fuentes clave**:
- Código fuente de ztunnel: [github.com/istio/ztunnel/tree/master/src](https://github.com/istio/ztunnel/tree/master/src)

---

### Módulo 10: Proyecto Capstone ✅

**Secciones cubiertas**:
1. Opciones de contribución
   - Agregar test
   - Mejorar observabilidad (nueva métrica)
   - Refactor pequeño
   - Documentación
2. Elegir un issue
   - "good first issue" verificados
   - Evaluar complejidad
3. Implementación guiada
   - Setup local
   - Cambios de código
   - Tests
4. Checklist de PR
   - Tests pasan
   - Clippy sin warnings
   - Formato correcto
   - Commit message
   - CI pasa
5. Code review
   - Cómo responder a feedback
6. Evaluación con rúbrica

**Fuentes clave**:
- [ztunnel Issues](https://github.com/istio/ztunnel/issues)
- [Istio Contribution Guide](https://github.com/istio/community/blob/master/CONTRIBUTING.md)

---

## Plantilla para Ejemplos Ejecutables

### Proyecto Rust Standalone

```bash
# Crear proyecto nuevo
cargo new --bin ejemplo-modulo-03
cd ejemplo-modulo-03

# Agregar dependencias (Cargo.toml)
````

```toml
[dependencies]
tokio = { version = "1.44", features = ["full"] }
```

```rust
// src/main.rs
#[tokio::main]
async fn main() {
    println!("Ejemplo ejecutable");
}
```

```bash
# Compilar y ejecutar
cargo run
```

### Snippet en Módulo (Fragmento Parcial)

```rust,ignore
// Fragmento parcial (no compila solo)
impl Future for MyFuture {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<()> {
        // ...
    }
}
```

**Nota**: Usar `,ignore` cuando el código no compila standalone.

---

## Herramientas Recomendadas

### Para Escribir Módulos

1. **VS Code** con extensiones:
   - Markdown All in One
   - Code Spell Checker (español/inglés)
   - Mermaid Preview (para diagramas)

2. **Verificación de links**:

   ```bash
   # Instalar markdown-link-check
   npm install -g markdown-link-check

   # Verificar todos los links
   find . -name "*.md" -exec markdown-link-check {} \;
   ```

3. **Formateo de código Rust**:
   ```bash
   # Formatear ejemplos
   rustfmt --edition 2024 ejemplo.rs
   ```

### Para Verificar Fuentes

1. **Archive.org Wayback Machine**
   - Guardar snapshots de fuentes web: [web.archive.org](https://web.archive.org)

2. **Verificar que los ejemplos compilan**:
   - Extraer bloques ```rust y compilarlos
   - Script: `scripts/verify-examples.sh`

---

## Checklist para Completar un Módulo

- [ ] Estructura completa según template
- [ ] Objetivos claros y medibles (5-7)
- [ ] Secciones principales con subsecciones
- [ ] Al menos 3 ejemplos ejecutables
- [ ] Comparaciones con C++/Go donde sea relevante
- [ ] Ejercicios guiados (3-5) con soluciones
- [ ] Desafío final integrador
- [ ] Sección "Errores Comunes"
- [ ] Checklist de autoevaluación
- [ ] Sección "Lecturas y Recursos"
- [ ] Sección "Fuentes Citadas" (mínimo 5 fuentes)
- [ ] Enlaces de navegación (anterior/roadmap/siguiente)
- [ ] Verificar que todos los links funcionan
- [ ] Compilar todos los ejemplos Rust
- [ ] Revisar ortografía y gramática
- [ ] Mapeo a ztunnel (al menos 2 ejemplos del código real)

---

## Estándares de Calidad

### Longitud

- **Módulos técnicos (03-06, 09)**: 600-1000 líneas
- **Módulos prácticos (08, 10)**: 400-600 líneas
- **Roadmap, Resources, Glossary**: 300-500 líneas

### Fuentes

- **Mínimo 5 fuentes** por módulo técnico
- **Preferencia**: Documentación oficial > Papers/RFCs > Blogs técnicos reconocidos
- **Evitar**: Blogs personales sin peer review, Stack Overflow answers

### Ejemplos

- **Ejecutables**: 70% de ejemplos deben compilar standalone
- **Fragmentos**: 30% pueden ser fragmentos (marcar con `,ignore`)
- **Longitud**: 10-50 líneas por ejemplo (no muy triviales, no muy complejos)

---

## Flujo de Trabajo Sugerido

### Para un Módulo Individual

1. **Research** (1-2 horas)
   - Leer fuentes oficiales
   - Revisar código de ztunnel relevante
   - Identificar conceptos clave

2. **Outline** (30 min)
   - Crear estructura de secciones
   - Listar ejemplos necesarios

3. **Escribir** (3-5 horas)
   - Secciones principales
   - Ejemplos ejecutables
   - Ejercicios

4. **Revisar** (1 hora)
   - Compilar ejemplos
   - Verificar links
   - Ortografía

5. **Iterar** (30 min)
   - Incorporar feedback
   - Pulir

**Total**: 6-9 horas por módulo

---

## Traducción al Inglés

### Proceso Recomendado

1. **Traducción automática inicial**:
   - DeepL (mejor para contexto técnico que Google Translate)
   - ChatGPT con prompt: "Translate this technical Rust documentation to English, maintaining all code blocks, links, and technical terms accurate."

2. **Revisión técnica**:
   - Verificar términos técnicos (use glossary)
   - Mantener consistency (e.g., "ownership" no "property")

3. **Verificación de links**:
   - Reemplazar links a docs en español por equivalentes en inglés cuando existan

### Términos que NO traducir

- **Nombres propios**: Rust, Tokio, Istio, ztunnel
- **Términos técnicos sin traducción**: trait, ownership, borrowing, lifetime
- **Comandos**: `cargo build`, `make test`
- **Nombres de tipos**: `Result`, `Option`, `Arc`, `Mutex`

### Términos con traducción específica

| Español             | English       |
| ------------------- | ------------- |
| Compilador          | Compiler      |
| Puntero inteligente | Smart pointer |
| Préstamo            | Borrowing     |
| Propietario         | Owner         |
| Tiempo de vida      | Lifetime      |
| Concurrencia        | Concurrency   |
| Asincrónico         | Asynchronous  |

---

## Contacto y Colaboración

Para preguntas o propuestas sobre completar el curso:

1. **GitHub Issues**: [github.com/istio/ztunnel/issues](https://github.com/istio/ztunnel/issues)
2. **Istio Slack**: [istio.slack.com](https://istio.slack.com) - Canal #ambient

---

## Licencia

El curso completo se publica bajo Apache 2.0 (misma que ztunnel).
Contribuciones implican acuerdo con esta licencia.

---

**Última actualización**: 2025-11-07
**Versión del documento**: 2.0 - Curso Completo
