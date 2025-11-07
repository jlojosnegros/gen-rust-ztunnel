# Curso Completo: De Rust Intermedio a Contribuidor de ztunnel

## 📚 Descripción

Este es un curso completo y riguroso diseñado para llevar a programadores experimentados (C++, Go, Java) con conocimientos básicos de Rust hasta el nivel necesario para contribuir efectivamente al proyecto **ztunnel**, el proxy de nodo de Istio Ambient Mesh.

**Repositorio objetivo**: [github.com/istio/ztunnel](https://github.com/istio/ztunnel)

## 🌍 Idiomas Disponibles

- **Español**: [curso-ztunnel/es/](./es/00-roadmap.md)
- **English**: [curso-ztunnel/en/](./en/00-roadmap.md)

## 📖 Estructura del Curso

### Parte I: Fundamentos de Rust (Módulos 01-02)

- **01**: Fundamentos de Rust (repaso acelerado)
- **02**: Ownership, Borrowing y Lifetimes en profundidad

### Parte II: Rust Avanzado y Ecosistema (Módulos 03-06)

- **03**: Async Rust y Tokio
- **04**: Networking e I/O
- **05**: Testing y Observabilidad
- **06**: Performance, Seguridad y Tooling

### Parte III: ztunnel (Módulos 07-10)

- **07**: Arquitectura de ztunnel e Istio Ambient
- **08**: Desarrollo en ztunnel
- **09**: Tour guiado del código de ztunnel
- **10**: Proyecto Capstone (contribución real)

### Recursos

- **resources.md**: Lista curada de recursos externos
- **glossary.md**: Glosario de términos técnicos

## 🎯 Perfil del Estudiante

**Prerequisitos**:

- ~20 años experiencia en C++ (dominio de RAII, templates, concurrencia)
- Familiaridad con Go, Python o Java
- Conocimientos básicos de Rust (haber leído "The Rust Programming Language")
- Comprensión de sistemas y redes (TCP/IP, TLS, HTTP)

**Al completar el curso**:

- Dominio de async/await, ownership complejo, lifetimes
- Comprensión profunda de arquitectura de ztunnel
- Capacidad para navegar, compilar, depurar y contribuir
- PRs de calidad a ztunnel (small-medium features)

## ⏱️ Duración Estimada

- **Mínimo** (saltando módulos conocidos): 30-40 horas
- **Completo** (todos los módulos + capstone): 60-80 horas
- **Ritmo sugerido**: 4-6 semanas a tiempo parcial (10-15h/semana)

## 🚀 Cómo Empezar

### 1. Configurar Entorno

```bash
# Instalar Rust (rustup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# Componentes esenciales
rustup component add clippy rustfmt rust-src rust-analyzer

# Herramientas adicionales
cargo install cargo-watch cargo-edit cargo-audit cargo-deny
```

### 2. Clonar ztunnel

```bash
git clone https://github.com/istio/ztunnel.git
cd ztunnel

# Verificar que compila
cargo build

# Ejecutar tests
cargo test
```

### 3. Comenzar el Curso

Selecciona tu idioma:

- **Español**: [es/00-roadmap.md](./es/00-roadmap.md)
- **English**: [en/00-roadmap.md](./en/00-roadmap.md)

Cada módulo incluye:

- Objetivos claros
- Explicaciones rigurosas con fuentes verificables
- Ejemplos ejecutables
- Ejercicios guiados
- Desafío final
- Autoevaluación

## 📋 Política de Rigor y Verificación

Este curso sigue estrictos estándares de calidad:

✅ **Solo información verificable** de fuentes oficiales
✅ **Citas con atribución** al final de cada módulo
✅ **Enlaces a documentación** oficial y recursos reconocidos
✅ **Ejemplos que compilan** (o indican explícitamente si son fragmentos)
❌ **Sin especulación** ni información no verificada
❌ **Sin invención de APIs** o comportamientos

## 🔗 Recursos Principales

### Documentación Oficial

- [Rust Documentation](https://doc.rust-lang.org)
- [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
- [Istio Documentation](https://istio.io/latest/docs)
- [ztunnel README](https://github.com/istio/ztunnel/blob/master/README.md)

### Comunidad

- [Istio Slack](https://istio.slack.com) - Canal #ambient
- [ztunnel Issues](https://github.com/istio/ztunnel/issues)
- [Rust Users Forum](https://users.rust-lang.org)

## 🤝 Contribuir al Curso

Si encuentras errores, información desactualizada, o tienes sugerencias:

1. Abre un issue en el repositorio de ztunnel
2. Proporciona referencias para correcciones
3. Mantén el estándar de rigor del curso

## 📄 Licencia

Este material educativo se proporciona bajo licencia Apache 2.0 (misma que ztunnel).
El código fuente de ztunnel está © Istio Authors.

## ✨ Estado del Curso

### ✅ CURSO COMPLETO EN ESPAÑOL E INGLÉS

| Módulo | Español                                                         | English                                                         | Líneas | Contenido                                            |
| ------ | --------------------------------------------------------------- | --------------------------------------------------------------- | ------ | ---------------------------------------------------- |
| 00     | [00-roadmap.md](./es/00-roadmap.md)                             | [00-roadmap.md](./en/00-roadmap.md)                             | 464    | Roadmap, configuración, metodología                  |
| 01     | [01-rust-foundations.md](./es/01-rust-foundations.md)           | [01-rust-foundations.md](./en/01-rust-foundations.md)           | 1,210  | Fundamentos de Rust (traits, error handling, macros) |
| 02     | [02-ownership-deep-dive.md](./es/02-ownership-deep-dive.md)     | [02-ownership-deep-dive.md](./en/02-ownership-deep-dive.md)     | 994    | Ownership, lifetimes, smart pointers                 |
| 03     | [03-async-rust.md](./es/03-async-rust.md)                       | [03-async-rust.md](./en/03-async-rust.md)                       | 1,046  | Async/await, Tokio, Future, Pin, canales             |
| 04     | [04-networking-io.md](./es/04-networking-io.md)                 | [04-networking-io.md](./en/04-networking-io.md)                 | 972    | TCP/UDP, TLS/mTLS, Serde, Protobuf, gRPC             |
| 05     | [05-testing-observability.md](./es/05-testing-observability.md) | [05-testing-observability.md](./en/05-testing-observability.md) | 686    | Testing, tracing, Prometheus metrics                 |
| 06     | [06-performance-security.md](./es/06-performance-security.md)   | [06-performance-security.md](./en/06-performance-security.md)   | 577    | Profiling, benchmarks, unsafe, auditorías            |
| 07     | [07-ztunnel-architecture.md](./es/07-ztunnel-architecture.md)   | [07-ztunnel-architecture.md](./en/07-ztunnel-architecture.md)   | 679    | Arquitectura ztunnel e Istio Ambient                 |
| 08     | [08-ztunnel-development.md](./es/08-ztunnel-development.md)     | [08-ztunnel-development.md](./en/08-ztunnel-development.md)     | 620    | Build, testing, debugging, presubmit                 |
| 09     | [09-ztunnel-codebase.md](./es/09-ztunnel-codebase.md)           | [09-ztunnel-codebase.md](./en/09-ztunnel-codebase.md)           | 652    | Tour del código, patrones, flujos E2E                |
| 10     | [10-capstone.md](./es/10-capstone.md)                           | [10-capstone.md](./en/10-capstone.md)                           | 739    | Proyecto final, contribución real                    |
| -      | [resources.md](./es/resources.md)                               | [resources.md](./en/resources.md)                               | 307    | 36 recursos curados y verificados                    |
| -      | [glossary.md](./es/glossary.md)                                 | [glossary.md](./en/glossary.md)                                 | 371    | 60+ términos técnicos con fuentes                    |

**Total**: ~9,317 líneas de contenido técnico riguroso + ejemplos ejecutables (por idioma)

### 🎯 El Curso Está COMPLETO en Ambos Idiomas

✅ **Todos los módulos** (00-10) completados en español e inglés
✅ **Traducción profesional** manteniendo calidad técnica
✅ **Ejemplos ejecutables** en cada módulo
✅ **Ejercicios y desafíos** progresivos
✅ **Fuentes verificadas** para cada afirmación técnica
✅ **Proyecto capstone** guiado para contribución real

### 📖 Cómo Empezar

1. **Lee** [es/00-roadmap.md](./es/00-roadmap.md) - Configuración y visión general
2. **Sigue** los módulos en orden (01 → 10)
3. **Practica** con ejercicios de cada módulo
4. **Contribuye** con el proyecto capstone (módulo 10)

### ✅ Traducción al Inglés - COMPLETADA

La traducción completa al inglés está disponible en el directorio `en/` con todos los 13 módulos traducidos profesionalmente manteniendo:

- ✅ Todos los bloques de código intactos
- ✅ Todos los enlaces y URLs funcionales
- ✅ Toda la estructura markdown
- ✅ Terminología técnica apropiada

**Total en inglés**: ~9,318 líneas de contenido técnico

### 📝 Futuras Mejoras (Opcionales)

- [ ] Módulos adicionales avanzados (según feedback)
- [ ] Videos complementarios
- [ ] Ejercicios interactivos

---

**Última actualización**: 2025-11-07
**Versión**: 1.0.0 (Completo - Español e Inglés)
**Mantenedores**: Comunidad ztunnel/Istio

---

## 🗺️ Navegación Rápida

| Módulo | Título                  | Español                                | English                                | Duración |
| ------ | ----------------------- | -------------------------------------- | -------------------------------------- | -------- |
| 00     | Roadmap                 | [📖](./es/00-roadmap.md)               | [📖](./en/00-roadmap.md)               | -        |
| 01     | Rust Foundations        | [📖](./es/01-rust-foundations.md)      | [📖](./en/01-rust-foundations.md)      | 4-6h     |
| 02     | Ownership Deep Dive     | [📖](./es/02-ownership-deep-dive.md)   | [📖](./en/02-ownership-deep-dive.md)   | 6-8h     |
| 03     | Async Rust              | [📖](./es/03-async-rust.md)            | [📖](./en/03-async-rust.md)            | 8-10h    |
| 04     | Networking & I/O        | [📖](./es/04-networking-io.md)         | [📖](./en/04-networking-io.md)         | 6-8h     |
| 05     | Testing & Observability | [📖](./es/05-testing-observability.md) | [📖](./en/05-testing-observability.md) | 6-8h     |
| 06     | Performance & Security  | [📖](./es/06-performance-security.md)  | [📖](./en/06-performance-security.md)  | 5-7h     |
| 07     | ztunnel Architecture    | [📖](./es/07-ztunnel-architecture.md)  | [📖](./en/07-ztunnel-architecture.md)  | 4-6h     |
| 08     | ztunnel Development     | [📖](./es/08-ztunnel-development.md)   | [📖](./en/08-ztunnel-development.md)   | 5-7h     |
| 09     | ztunnel Codebase Tour   | [📖](./es/09-ztunnel-codebase.md)      | [📖](./en/09-ztunnel-codebase.md)      | 8-10h    |
| 10     | Capstone Project        | [📖](./es/10-capstone.md)              | [📖](./en/10-capstone.md)              | 10-15h   |
| -      | Resources               | [📖](./es/resources.md)                | [📖](./en/resources.md)                | -        |
| -      | Glossary                | [📖](./es/glossary.md)                 | [📖](./en/glossary.md)                 | -        |
