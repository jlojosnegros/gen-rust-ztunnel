# Módulo 10: Proyecto Capstone

[← Anterior: ztunnel Codebase](./09-ztunnel-codebase.md) | [Volver al Roadmap](./00-roadmap.md)

## Objetivos del Módulo

Al completar este módulo, habrás:

1. **Seleccionado** un issue apropiado o propuesto una mejora
2. **Implementado** una contribución de calidad a ztunnel
3. **Testeado** exhaustivamente tus cambios
4. **Creado** un PR siguiendo las convenciones del proyecto
5. **Respondido** a code review de forma profesional
6. **Completado** tu primera contribución a Istio/ztunnel

**Duración estimada**: 10-15 horas

**Prerequisito**: Módulos 01-09

---

## 1. Tipos de Contribuciones

### 1.1 Opciones de Proyecto

Selecciona UNA de estas categorías según tu nivel de confianza:

#### Nivel 1: Agregar Tests (Beginner-Friendly)

**Beneficio**: Mejora coverage, aprende el código sin cambiar lógica

**Ejemplos**:

- Agregar unit tests a módulo con bajo coverage
- Agregar integration test para escenario no cubierto
- Agregar property-based test con proptest

**Tiempo**: 6-10 horas

#### Nivel 2: Mejorar Observabilidad (Intermediate)

**Beneficio**: Ayuda a debugging, aprendes internals

**Ejemplos**:

- Agregar nueva métrica Prometheus
- Mejorar access logs con campos adicionales
- Agregar tracing spans en código crítico

**Tiempo**: 8-12 horas

#### Nivel 3: Refactor o Mejora (Intermediate-Advanced)

**Beneficio**: Mejora calidad del código

**Ejemplos**:

- Refactorizar módulo para mejor legibilidad
- Optimizar hot path identificado en profiling
- Mejorar manejo de errores en módulo específico

**Tiempo**: 10-15 horas

#### Nivel 4: Nueva Feature Pequeña (Advanced)

**Beneficio**: Máximo aprendizaje, impacto directo

**Ejemplos**:

- Implementar nuevo filtro o política
- Agregar soporte para nuevo protocolo
- Mejorar existing feature con nueva funcionalidad

**Tiempo**: 15-20 horas

---

## 2. Encontrar un Issue

### 2.1 Good First Issues

```bash
# Buscar issues etiquetados
open https://github.com/istio/ztunnel/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22
```

**Al 2025-01-07**, algunos ejemplos típicos:

- "Add test coverage for RBAC module"
- "Improve error messages in XDS client"
- "Add metric for DNS queries"

### 2.2 Evaluar un Issue

**Checklist**:

- [ ] Issue está **abierto** y **sin assignee**
- [ ] Entiendes el problema descrito
- [ ] Tienes idea de cómo resolverlo
- [ ] Scope es razonable (no toma >20 horas)

**Comentar en issue**:

```
Hi! I'd like to work on this issue as part of learning ztunnel.

My approach would be:
1. [Brief description of plan]

Does this sound reasonable? Thanks!
```

### 2.3 Proponer Tu Propia Mejora

Si no encuentras issue apropiado, propón uno:

**Template**:

```markdown
## Description

[Qué quieres mejorar y por qué]

## Current Behavior

[Estado actual]

## Proposed Behavior

[Cómo quedaría después de tu cambio]

## Implementation Plan

1. [Paso 1]
2. [Paso 2]

## Scope

Small/Medium - estimated X hours

Label: good-first-issue / observability / refactoring
```

---

## 3. Proyecto Ejemplo: Agregar Métrica

Vamos a implementar un ejemplo completo: **Agregar métrica de upstream lookup latency**.

### 3.1 Issue (Hipotético)

```
Title: Add metric for upstream lookup latency
Label: observability, good-first-issue

Description:
Currently we don't measure how long it takes to lookup upstream workload
in ProxyState. This would be valuable for debugging performance issues.

Proposed metric:
- Name: istio_upstream_lookup_duration_seconds
- Type: Histogram
- Labels: result (found/notfound)

Implementation should be in src/state.rs
```

### 3.2 Paso 1: Diseño

**Preguntas**:

1. ¿Dónde se hace el lookup? → `ProxyState::fetch_upstream()`
2. ¿Cómo medir tiempo? → `tokio::time::Instant`
3. ¿Dónde se definen métricas? → `src/metrics/`
4. ¿Cómo testear? → Unit test con mock

**Diseño**:

```rust,ignore
// Agregar en src/metrics/metrics.rs
pub struct Metrics {
    // ... existing
    pub upstream_lookup_duration: Family<UpstreamLookupLabels, Histogram>,
}

#[derive(Clone, Hash, PartialEq, Eq, Encode)]
pub struct UpstreamLookupLabels {
    result: UpstreamLookupResult,
}

#[derive(Clone, Hash, PartialEq, Eq, Encode)]
pub enum UpstreamLookupResult {
    Found,
    NotFound,
}
```

### 3.3 Paso 2: Implementación

**1. Definir métrica** (`src/metrics/metrics.rs`):

```rust,ignore
// Agregar después de otras métricas
pub upstream_lookup_duration: Family<UpstreamLookupLabels, Histogram>,

// En impl Metrics::new()
let upstream_lookup_duration = Family::new_with_constructor(|| {
    Histogram::new([0.0001, 0.0005, 0.001, 0.005, 0.01, 0.05, 0.1].into_iter())
});

registry.register(
    "upstream_lookup_duration",
    "Duration of upstream workload lookups in seconds",
    upstream_lookup_duration.clone(),
);
```

**2. Instrumentar código** (`src/state.rs`):

```rust,ignore
impl ProxyState {
    pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
        let start = tokio::time::Instant::now();

        let result = self.fetch_upstream_inner(addr).await;

        let duration = start.elapsed().as_secs_f64();
        let label = UpstreamLookupLabels {
            result: if result.is_some() {
                UpstreamLookupResult::Found
            } else {
                UpstreamLookupResult::NotFound
            },
        };
        self.metrics.upstream_lookup_duration
            .get_or_create(&label)
            .observe(duration);

        result
    }

    // Mover lógica existente aquí
    async fn fetch_upstream_inner(&self, addr: &SocketAddr) -> Option<Upstream> {
        // ... existing logic
    }
}
```

**3. Agregar test** (`src/state.rs` en mod tests):

```rust,ignore
#[tokio::test]
async fn test_upstream_lookup_metric() {
    let state = ProxyState::new_for_test();

    // Lookup que no existe
    let result = state.fetch_upstream(&"10.0.0.1:80".parse().unwrap()).await;
    assert!(result.is_none());

    // Verificar métrica
    let metrics = state.metrics.upstream_lookup_duration;
    // TODO: verificar que se registró con result=NotFound
}
```

### 3.4 Paso 3: Testing Local

```bash
# 1. Compilar
cargo build

# 2. Ejecutar tests
cargo test upstream_lookup

# 3. Ejecutar ztunnel localmente
RUST_LOG=debug cargo run --features testing

# 4. Hacer request y verificar métrica
curl http://localhost:15020/metrics | grep upstream_lookup
```

**Output esperado**:

```
# HELP upstream_lookup_duration Duration of upstream workload lookups in seconds
# TYPE upstream_lookup_duration histogram
upstream_lookup_duration_bucket{result="found",le="0.0001"} 15
upstream_lookup_duration_bucket{result="found",le="0.001"} 28
...
```

### 3.5 Paso 4: Presubmit

```bash
# Ejecutar todos los checks
make presubmit

# Si pasan todos:
# ✓ check-features
# ✓ test
# ✓ lint
# ✓ gen-check

# Estás listo para PR!
```

---

## 4. Crear Pull Request

### 4.1 Commits

**Estructura de commit**:

```bash
git add src/metrics/metrics.rs src/state.rs
git commit -m "Add upstream lookup latency metric

Adds histogram metric 'upstream_lookup_duration_seconds' to measure
time spent looking up upstream workloads in ProxyState.

Labels:
- result: found/notfound

This helps identify performance issues in state lookups.

Fixes #1234

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>
"
```

**Convenciones**:

- Imperativo: "Add" no "Added"
- Cuerpo explica "por qué", no "qué" (el diff muestra qué)
- Referencia issue: `Fixes #1234`
- Máximo 72 caracteres en línea de subject

### 4.2 Push y Crear PR

```bash
# Crear branch
git checkout -b add-upstream-lookup-metric

# Push
git push origin add-upstream-lookup-metric

# Crear PR via web o gh CLI
gh pr create --title "Add upstream lookup latency metric" --body "
## Description
Adds histogram metric to measure upstream lookup latency in ProxyState.

## Changes
- New metric: \`upstream_lookup_duration_seconds\`
- Labels: result (found/notfound)
- Instrumented \`ProxyState::fetch_upstream()\`

## Testing
- Added unit test
- Verified locally with manual testing
- All presubmit checks pass

Fixes #1234

🤖 Generated with Claude Code
"
```

### 4.3 Checklist de PR

Antes de crear PR, verifica:

- [ ] **Código**
  - [ ] Implementación correcta
  - [ ] Sigue estilo del proyecto
  - [ ] Sin warnings de clippy
  - [ ] Comentarios donde necesario

- [ ] **Tests**
  - [ ] Nuevos tests para nueva funcionalidad
  - [ ] Tests existentes pasan
  - [ ] Coverage adecuado

- [ ] **Documentación**
  - [ ] Doc comments en funciones públicas
  - [ ] README actualizado si necesario
  - [ ] Comentarios en código complejo

- [ ] **Checks automáticos**
  - [ ] `make presubmit` pasa
  - [ ] `cargo clippy` sin warnings
  - [ ] `cargo fmt` aplicado

- [ ] **Git**
  - [ ] Commit message descriptivo
  - [ ] Referencia a issue (Fixes #1234)
  - [ ] Branch con nombre descriptivo

---

## 5. Code Review

### 5.1 Qué Esperar

**Timeline**:

- Primera revisión: 1-3 días (voluntarios ocupados)
- Iteraciones: Varias rondas de feedback son normales
- Merge: Después de aprobaciones (usualmente 1-2 reviewers)

**Tipos de comentarios**:

1. **Nits**: Pequeños cambios de estilo
2. **Preguntas**: Clarificación de diseño
3. **Cambios requeridos**: Bugs o problemas de diseño
4. **Sugerencias**: Mejoras opcionales

### 5.2 Responder a Feedback

**Ejemplo de comentario**:

```
> Reviewer: Should we also add a label for 'error' case when lookup fails?

Response:
Good point! I've added an 'error' result variant and instrumented the
error paths. Updated in commit abc123.
```

**Principios**:

- Agradece el feedback
- Explica tus decisiones si difieren
- Haz cambios en nuevos commits (no force-push)
- Marca conversaciones como resueltas después de fix

### 5.3 Actualizar PR

```bash
# Hacer cambios basados en review
vim src/state.rs

# Commit
git add src/state.rs
git commit -m "Address review feedback: add error case to metric"

# Push
git push origin add-upstream-lookup-metric
# PR se actualiza automáticamente
```

---

## 6. Proyectos Alternativos

### Proyecto A: Agregar Test de RBAC

**Issue**: Mejorar coverage de módulo rbac

**Tareas**:

1. Identificar casos no testeados en `src/rbac.rs`
2. Agregar unit tests para esos casos
3. Verificar coverage aumenta

**Ejemplo de test**:

```rust,ignore
#[test]
fn test_rbac_deny_unauthorized_source() {
    let policy = AuthorizationPolicy {
        rules: vec![
            Rule {
                from_identity: vec!["spiffe://cluster.local/ns/default/sa/frontend"],
                to_workload: vec!["backend"],
                action: Action::Allow,
            }
        ],
    };

    let connection = Connection {
        source_identity: "spiffe://cluster.local/ns/default/sa/attacker",
        destination_workload: "backend",
    };

    assert_eq!(policy.check(&connection), Decision::Deny);
}
```

### Proyecto B: Mejorar Access Logs

**Issue**: Agregar campos adicionales a access logs

**Tareas**:

1. Identificar campos útiles (ej: request duration breakdown)
2. Modificar `src/telemetry.rs` para incluirlos
3. Verificar formato de output

**Ejemplo**:

```rust,ignore
// Antes
info!(
    "connection complete",
    src = %source_addr,
    dst = %dest_addr,
);

// Después
info!(
    "connection complete",
    src = %source_addr,
    dst = %dest_addr,
    lookup_duration_ms = lookup_duration.as_millis(),
    connect_duration_ms = connect_duration.as_millis(),
);
```

### Proyecto C: Documentar Módulo

**Issue**: Mejorar documentación de módulo complejo

**Tareas**:

1. Agregar doc comments a funciones públicas
2. Agregar ejemplos en documentación
3. Crear diagrama de flujo si ayuda

**Ejemplo**:

````rust,ignore
/// Fetches the upstream workload for a given destination address.
///
/// This function performs the following steps:
/// 1. Looks up the destination in the service store (by VIP)
/// 2. If found, selects an endpoint from the service
/// 3. Looks up the workload for the selected endpoint
/// 4. Returns an `Upstream` with workload details and routing info
///
/// # Arguments
/// * `addr` - The destination socket address
///
/// # Returns
/// * `Some(Upstream)` if a workload is found
/// * `None` if no matching workload exists
///
/// # Example
/// ```ignore
/// let upstream = state.fetch_upstream(&"10.96.0.1:80".parse()?).await;
/// if let Some(up) = upstream {
///     println!("Routing to workload: {}", up.workload.name);
/// }
/// ```
pub async fn fetch_upstream(&self, addr: &SocketAddr) -> Option<Upstream> {
    // ...
}
````

---

## 7. Evaluación y Rúbrica

### 7.1 Criterios de Éxito

Tu contribución es exitosa si:

| Criterio          | Peso | Descripción                     |
| ----------------- | ---- | ------------------------------- |
| **Funcionalidad** | 30%  | Código hace lo que debe hacer   |
| **Tests**         | 20%  | Coverage adecuado, tests pasan  |
| **Calidad**       | 20%  | Estilo, claridad, performance   |
| **Proceso**       | 15%  | Commits, PR, respuesta a review |
| **Documentación** | 15%  | Comments, docs, mensajes claros |

### 7.2 Rúbrica Detallada

**Excelente (90-100%)**:

- Implementación completa y eficiente
- Tests exhaustivos con edge cases
- Código limpio y idiomático
- PR bien estructurado con contexto
- Responde rápido a feedback

**Bueno (75-89%)**:

- Funcionalidad correcta
- Tests básicos cubren happy path
- Código legible
- PR describe cambios
- Incorpora feedback

**Aceptable (60-74%)**:

- Funcionalidad mayormente correcta
- Algunos tests
- Código funcional pero mejorable
- PR mínimo pero suficiente
- Eventualmente incorpora feedback

**Necesita Mejora (<60%)**:

- Bugs en implementación
- Sin tests o tests fallan
- Código difícil de leer
- PR sin contexto
- No responde a feedback

---

## 8. Reflexión Post-Contribución

Después de que tu PR sea mergeado (o closed), reflexiona:

### Preguntas

1. **¿Qué aprendí?**
   - Técnicamente (Rust, ztunnel, Istio)
   - Proceso (Git, PR, code review)

2. **¿Qué fue más difícil?**
   - Entender el código existente
   - Implementar la solución
   - Testing
   - Proceso de review

3. **¿Qué haría diferente?**
   - Planificación inicial
   - Testing approach
   - Comunicación con reviewers

4. **Próximos pasos**
   - Qué otro issue quiero abordar
   - Qué áreas de ztunnel explorar
   - Qué skills de Rust mejorar

### Documentar Aprendizajes

Crea un documento personal:

```markdown
# Mi Primera Contribución a ztunnel

## PR

- Enlace: https://github.com/istio/ztunnel/pull/XXXX
- Título: [Tu título]
- Estado: Merged/Closed

## Qué Hice

[Breve descripción]

## Aprendizajes Técnicos

- [Aprendizaje 1]
- [Aprendizaje 2]

## Aprendizajes de Proceso

- [Aprendizaje 1]
- [Aprendizaje 2]

## Próximos Pasos

- [ ] [Próximo issue]
- [ ] [Área para explorar]
```

---

## Conclusión del Curso

**¡Felicitaciones!** 🎉

Has completado el curso de Rust y ztunnel. Ahora tienes:

✅ Dominio de Rust (ownership, async, networking)
✅ Comprensión profunda de ztunnel y Ambient
✅ Experiencia práctica con contribución real
✅ Skills para continuar contribuyendo

### Continuar Tu Viaje

**En ztunnel**:

- Abordar issues más complejos
- Reviewear PRs de otros
- Participar en discusiones de diseño

**En Istio**:

- Explorar otros componentes (Istiod, gateway)
- Participar en working groups
- Contribuir a documentación

**En Rust**:

- Proyectos propios usando lo aprendido
- Contribuir a otros proyectos del ecosistema
- Compartir conocimiento (blogs, talks)

### Recursos para Continuar

1. **Istio Community**: [github.com/istio/community](https://github.com/istio/community)
2. **Slack #ambient**: Preguntas y discusiones
3. **Istio Community Meetings**: Participar en calls
4. **Rust User Groups**: Comunidad local de Rust

---

## Autoevaluación Final

- [ ] Seleccioné issue apropiado
- [ ] Implementé solución completa
- [ ] Agregué tests exhaustivos
- [ ] Creé PR de calidad
- [ ] Respondí a code review
- [ ] PR mergeado o aprendí del feedback
- [ ] Documenté mis aprendizajes
- [ ] Tengo plan para próxima contribución

---

## Fuentes Citadas

1. **Istio Contributing Guide**. [github.com/istio/community/blob/master/CONTRIBUTING.md](https://github.com/istio/community/blob/master/CONTRIBUTING.md)
2. **ztunnel Issues**. [github.com/istio/ztunnel/issues](https://github.com/istio/ztunnel/issues)
3. **GitHub PR Best Practices**. [docs.github.com/en/pull-requests](https://docs.github.com/en/pull-requests)

---

[← Anterior: ztunnel Codebase](./09-ztunnel-codebase.md) | [Volver al Roadmap](./00-roadmap.md)

**¡Gracias por completar el curso y bienvenido a la comunidad de contribuidores de ztunnel!**
