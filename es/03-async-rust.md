# Módulo 03: Async Rust y Tokio

[← Anterior: Ownership Deep Dive](./02-ownership-deep-dive.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Networking & I/O →](./04-networking-io.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Comprender** cómo funcionan Futures y el trait `Future` en Rust
2. **Usar** async/await correctamente y entender su desugaring
3. **Explicar** Pin/Unpin y por qué son necesarios
4. **Aplicar** Send/Sync en contextos async para code thread-safe
5. **Trabajar** con el runtime Tokio: tasks, spawn, scheduling
6. **Implementar** comunicación entre tasks con canales (mpsc, oneshot, broadcast, watch)
7. **Manejar** timeouts, cancelación y select! para control de flujo
8. **Reconocer** estos patrones en el código async de ztunnel

**Duración estimada**: 8-10 horas

**Prerequisito**: Módulos 01-02 (especialmente ownership y lifetimes)

---

## 1. Introducción a Async en Rust

### 1.1 ¿Por Qué Async?

**Problema**: I/O bloqueante desperdicia recursos.

```rust
// Síncrono (bloqueante)
use std::net::TcpStream;
use std::io::Read;

fn main() {
    let mut stream = TcpStream::connect("example.com:80").unwrap();
    let mut buffer = [0; 1024];

    // Thread BLOQUEADO esperando datos
    stream.read(&mut buffer).unwrap();

    println!("Datos recibidos");
}
```

**Problema**: Para manejar 10,000 conexiones simultáneas necesitarías 10,000 threads → inviable.

**Solución async**: Un thread puede manejar múltiples tareas concurrentes sin bloquear.

### 1.2 Async vs Threads vs Goroutines

**Comparación**:

| Aspecto       | Rust async                         | Threads (OS)         | Go goroutines |
| ------------- | ---------------------------------- | -------------------- | ------------- |
| **Overhead**  | Muy bajo (~KB)                     | Alto (MB por thread) | Bajo (~2KB)   |
| **Modelo**    | Cooperative (await points)         | Preemptive           | Preemptive    |
| **Runtime**   | Configurable (Tokio, async-std)    | OS scheduler         | Go runtime    |
| **Zero-cost** | Sí (si no se usa, no hay overhead) | No                   | No            |

**Fuente**: [Async Rust Book - Introduction](https://rust-lang.github.io/async-book/)

### 1.3 Modelo de Ejecución Async en Rust

```
┌─────────────┐
│ async fn    │ ──compila──> Future (state machine)
└─────────────┘
                                 ↓
                         ┌───────────────┐
                         │    Runtime    │
                         │   (Tokio)     │
                         └───────────────┘
                                 ↓
                         Executor polls Futures
                         hasta completion
```

**Clave**: `async fn` **no ejecuta nada** hasta que se hace `.await` en un executor.

---

## 2. Futures: El Corazón de Async

### 2.1 El Trait Future

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),      // Future completado
    Pending,       // Aún no listo, será llamado de nuevo
}
```

**Fuente**: [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

### 2.2 Implementar Future Manual

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::{Duration, Instant};

struct Delay {
    when: Instant,
}

impl Delay {
    fn new(duration: Duration) -> Self {
        Delay {
            when: Instant::now() + duration,
        }
    }
}

impl Future for Delay {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if Instant::now() >= self.when {
            Poll::Ready(())
        } else {
            // Re-schedule para ser polled de nuevo
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

// Uso (necesita runtime)
#[tokio::main]
async fn main() {
    let delay = Delay::new(Duration::from_secs(2));
    delay.await;
    println!("2 segundos después");
}
```

**Conceptos**:

- `poll()`: Llamado por el executor para avanzar el Future
- `Poll::Ready(val)`: Future completo, retorna valor
- `Poll::Pending`: No listo, será re-polled
- `Waker`: Notifica al executor que el Future puede hacer progreso

### 2.3 async/await: Syntactic Sugar

```rust
// Escrito por el programador
async fn fetch_data() -> String {
    let data = fetch_from_network().await;
    process(data).await
}

// Desugared (aproximado)
fn fetch_data() -> impl Future<Output = String> {
    async move {
        let data = fetch_from_network().await;
        process(data).await
    }
}
```

**async fn** retorna un `Future`, **await** consume el Future y retorna su Output.

**Fuente**: [Async Book - async/await](https://rust-lang.github.io/async-book/03_async_await/01_chapter.html)

### 2.4 Comparación con Go

```go
// Go: goroutine (función con 'go')
go func() {
    data := fetchFromNetwork()  // Bloqueante pero en goroutine separada
    process(data)
}()
```

```rust
// Rust: async task
tokio::spawn(async {
    let data = fetch_from_network().await;  // No bloqueante
    process(data).await
});
```

**Diferencias**:

- Go: Goroutines son preemptive, cualquier función puede ejecutarse en goroutine
- Rust: Async es cooperative, solo funciones `async` pueden hacer `.await`
- Rust: Zero-cost si no usas async

---

## 3. Pin y Unpin

### 3.1 ¿Por Qué Pin?

**Problema**: Futures pueden contener referencias a sí mismos (self-referential).

```rust,ignore
struct SelfReferential {
    data: String,
    pointer: *const String,  // Apunta a 'data'
}

// Si movemos la struct, el pointer queda inválido
let mut s = SelfReferential {
    data: "hello".to_string(),
    pointer: std::ptr::null(),
};
s.pointer = &s.data;  // pointer apunta a data

let s2 = s;  // MOVE: s2.pointer aún apunta a s.data (INVÁLIDO)
```

**Solución**: `Pin<P>` garantiza que el valor no se moverá en memoria.

### 3.2 Pin Básico

```rust
use std::pin::Pin;

fn main() {
    let value = String::from("hello");

    // Pin en stack (raro en código de aplicación)
    let mut value = Box::new(value);
    let pinned: Pin<&mut String> = Pin::new(&mut *value);

    // No puedes mover el valor pinneado
    // let moved = *pinned;  // Error: cannot move
}
```

**Regla**: Si un Future no es `Unpin`, debe estar pinneado antes de pollearlo.

### 3.3 Unpin Trait

```rust
// La mayoría de tipos son Unpin (seguros de mover)
fn is_unpin<T: Unpin>() {}

fn main() {
    is_unpin::<i32>();        // OK: i32 es Unpin
    is_unpin::<String>();     // OK: String es Unpin
    is_unpin::<Vec<u8>>();    // OK: Vec es Unpin

    // Futures generalmente NO son Unpin
    // is_unpin::<impl Future>();  // Probablemente Error
}
```

**En la práctica**: El runtime (Tokio) maneja Pin automáticamente al hacer `.await`.

**Fuente**: [std::pin](https://doc.rust-lang.org/std/pin/)

### 3.4 Pin en ztunnel

```rust,ignore
// ztunnel raramente usa Pin explícitamente
// Tokio y async/await lo manejan internamente

async fn handle_connection(stream: TcpStream) {
    // .await maneja Pin automáticamente
    let result = process_stream(stream).await;
}
```

**Regla práctica**: Si solo usas `async fn` y `.await`, no necesitas pensar en Pin. Solo aparece en:

- Implementaciones manuales de Future
- APIs de bajo nivel de async

---

## 4. Send y Sync en Async

### 4.1 Send: Ownership Transferible entre Threads

```rust
fn is_send<T: Send>() {}

fn main() {
    is_send::<i32>();         // OK
    is_send::<String>();      // OK
    is_send::<Vec<u8>>();     // OK

    use std::rc::Rc;
    // is_send::<Rc<i32>>();  // Error: Rc no es Send
}
```

**En async**: Un Future es `Send` si puede enviarse a otro thread.

### 4.2 Futures y Send

```rust
use std::rc::Rc;

// NO Send (usa Rc)
async fn not_send() {
    let rc = Rc::new(42);
    println!("{}", rc);
}

// Send (usa Arc)
async fn is_send() {
    let arc = std::sync::Arc::new(42);
    println!("{}", arc);
}

#[tokio::main]
async fn main() {
    // Error: not_send() retorna Future que no es Send
    // tokio::spawn(not_send());  // No compila

    // OK: is_send() retorna Future que es Send
    tokio::spawn(is_send());
}
```

**Regla**: `tokio::spawn` requiere `Future + Send + 'static`.

**Fuente**: [Tokio - Send bound](https://tokio.rs/tokio/tutorial/spawning#send-bound)

### 4.3 .await y Send

```rust
use std::sync::Mutex;

async fn problematic() {
    let mutex = Mutex::new(0);
    let _guard = mutex.lock().unwrap();

    // Error: MutexGuard no es Send
    // some_async_fn().await;  // No compila si se cruza .await

    drop(_guard);  // Solución: drop antes de .await
    some_async_fn().await;
}

async fn some_async_fn() {}
```

**Regla**: No mantener `MutexGuard` (u otros tipos !Send) cruzando `.await`.

**Solución**: Usa `tokio::sync::Mutex` (async-aware):

```rust
use tokio::sync::Mutex;

async fn correcto() {
    let mutex = Mutex::new(0);
    let mut guard = mutex.lock().await;  // Async lock
    *guard += 1;

    some_async_fn().await;  // OK: tokio::Mutex's guard es Send
}

async fn some_async_fn() {}
```

### 4.4 En ztunnel

```rust,ignore
// ztunnel usa Arc + tokio::sync primitives extensivamente
use std::sync::Arc;
use tokio::sync::RwLock;

pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // RwLock de Tokio
}

impl ProxyState {
    pub async fn fetch_workload(&self, addr: &NetworkAddr) -> Option<Workload> {
        let store = self.workloads.read().await;  // Async read
        store.find_address(addr).cloned()
    }
}
```

**Fuente**: [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

---

## 5. Tokio: El Runtime Async

### 5.1 Crear Runtime

```rust
// Opción 1: Macro (más común)
#[tokio::main]
async fn main() {
    println!("Hello from async main");
}

// Opción 2: Manual
fn main() {
    let runtime = tokio::runtime::Runtime::new().unwrap();
    runtime.block_on(async {
        println!("Hello from async");
    });
}

// Opción 3: Multi-threaded customizado
fn main() {
    let runtime = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    runtime.block_on(async {
        println!("Hello from custom runtime");
    });
}
```

**Fuente**: [Tokio - Runtime](https://docs.rs/tokio/latest/tokio/runtime/)

### 5.2 Spawning Tasks

```rust
#[tokio::main]
async fn main() {
    // Spawn devuelve JoinHandle
    let handle = tokio::spawn(async {
        println!("Task 1");
        42
    });

    let handle2 = tokio::spawn(async {
        println!("Task 2");
        "done"
    });

    // Await en los handles
    let result1 = handle.await.unwrap();
    let result2 = handle2.await.unwrap();

    println!("Results: {}, {}", result1, result2);
}
```

**Diferencias con threads**:

- `tokio::spawn`: Task async (lightweight, ~2KB)
- `std::thread::spawn`: Thread OS (heavyweight, ~2MB)

### 5.3 Work-Stealing Scheduler

```
┌─────────────────────────────────────┐
│      Tokio Runtime                  │
│                                     │
│  ┌──────┐  ┌──────┐  ┌──────┐      │
│  │Thread│  │Thread│  │Thread│      │
│  │  1   │  │  2   │  │  3   │      │
│  └───┬──┘  └───┬──┘  └───┬──┘      │
│      │         │         │          │
│  ┌───▼─────────▼─────────▼───┐     │
│  │    Shared Task Queue      │     │
│  │  [Task][Task][Task][Task] │     │
│  └───────────────────────────┘     │
│                                     │
│  Threads "steal" tasks de otros    │
│  threads cuando están idle          │
└─────────────────────────────────────┘
```

**Beneficio**: Balanceo de carga automático.

**Fuente**: [Tokio Internals](https://tokio.rs/blog/2019-10-scheduler)

### 5.4 Runtime en ztunnel

```rust,ignore
// src/app.rs - ztunnel usa DOS runtimes separados

// Admin runtime (single-threaded)
let admin_runtime = tokio::runtime::Builder::new_current_thread()
    .enable_all()
    .build()?;

// Worker runtime (multi-threaded para data plane)
let worker_runtime = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(config.num_worker_threads)
    .enable_all()
    .build()?;
```

**Razón**: Aislamiento entre control plane (admin) y data plane (workers).

---

## 6. Canales: Comunicación entre Tasks

### 6.1 mpsc (Multi-Producer, Single-Consumer)

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(32);  // Buffer de 32 mensajes

    // Clonar sender para múltiples productores
    let tx2 = tx.clone();

    tokio::spawn(async move {
        tx.send("mensaje 1").await.unwrap();
    });

    tokio::spawn(async move {
        tx2.send("mensaje 2").await.unwrap();
    });

    // Receiver
    while let Some(msg) = rx.recv().await {
        println!("Recibido: {}", msg);
    }
}
```

**Cuándo usar**: Procesar stream de mensajes de múltiples fuentes.

**Fuente**: [tokio::sync::mpsc](https://docs.rs/tokio/latest/tokio/sync/mpsc/)

### 6.2 oneshot (Single-Value Channel)

```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx, rx) = oneshot::channel();

    tokio::spawn(async move {
        // Procesar algo...
        tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
        tx.send(42).unwrap();
    });

    // Esperar resultado
    let result = rx.await.unwrap();
    println!("Resultado: {}", result);
}
```

**Cuándo usar**: Request-response pattern, obtener un valor de otra task.

### 6.3 broadcast (Multi-Producer, Multi-Consumer)

```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() {
    let (tx, mut rx1) = broadcast::channel(16);
    let mut rx2 = tx.subscribe();

    tokio::spawn(async move {
        tx.send("evento").unwrap();
    });

    // Ambos receivers reciben el mensaje
    println!("rx1: {}", rx1.recv().await.unwrap());
    println!("rx2: {}", rx2.recv().await.unwrap());
}
```

**Cuándo usar**: Pub-sub pattern, notificar múltiples consumidores.

### 6.4 watch (Single-Producer, Multi-Consumer)

```rust
use tokio::sync::watch;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = watch::channel("inicial");

    tokio::spawn(async move {
        loop {
            // Ver valor actual sin consumir
            println!("Valor actual: {}", *rx.borrow());

            // Esperar cambio
            rx.changed().await.unwrap();
        }
    });

    tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
    tx.send("actualizado").unwrap();

    tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
}
```

**Cuándo usar**: Compartir estado que cambia ocasionalmente (config, estado global).

### 6.5 Backpressure

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(2);  // Buffer pequeño

    // Productor rápido
    tokio::spawn(async move {
        for i in 0..10 {
            println!("Enviando {}", i);
            tx.send(i).await.unwrap();  // Se bloquea si buffer lleno
            println!("Enviado {}", i);
        }
    });

    // Consumidor lento
    while let Some(msg) = rx.recv().await {
        println!("Procesando {}", msg);
        sleep(Duration::from_secs(1)).await;  // Lento
    }
}
```

**Backpressure**: Productor se ralentiza automáticamente si consumidor es lento.

---

## 7. Control de Flujo: select!, timeout, cancelación

### 7.1 select! Macro

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let future1 = sleep(Duration::from_secs(1));
    let future2 = sleep(Duration::from_secs(2));

    tokio::select! {
        _ = future1 => {
            println!("Future 1 completó primero");
        }
        _ = future2 => {
            println!("Future 2 completó primero");
        }
    }
}
```

**Comportamiento**: Espera el primero en completar, cancela los otros.

**Comparación con Go**:

```go
// Go: select statement
select {
case msg1 := <-chan1:
    fmt.Println("Recibido de chan1:", msg1)
case msg2 := <-chan2:
    fmt.Println("Recibido de chan2:", msg2)
}
```

### 7.2 Timeouts

```rust
use tokio::time::{timeout, Duration};

async fn slow_operation() -> String {
    tokio::time::sleep(Duration::from_secs(5)).await;
    "resultado".to_string()
}

#[tokio::main]
async fn main() {
    match timeout(Duration::from_secs(2), slow_operation()).await {
        Ok(result) => println!("OK: {}", result),
        Err(_) => println!("Timeout!"),
    }
}
```

### 7.3 Cancelación

```rust
use tokio::time::{sleep, Duration};
use tokio::sync::oneshot;

async fn cancelable_task(mut cancel: oneshot::Receiver<()>) {
    tokio::select! {
        _ = sleep(Duration::from_secs(10)) => {
            println!("Task completada");
        }
        _ = cancel => {
            println!("Task cancelada");
        }
    }
}

#[tokio::main]
async fn main() {
    let (cancel_tx, cancel_rx) = oneshot::channel();

    let handle = tokio::spawn(cancelable_task(cancel_rx));

    // Cancelar después de 2 segundos
    sleep(Duration::from_secs(2)).await;
    cancel_tx.send(()).unwrap();

    handle.await.unwrap();
}
```

### 7.4 select! en ztunnel

```rust,ignore
// Ejemplo de uso real en ztunnel
tokio::select! {
    result = inbound_stream.read(&mut buffer) => {
        // Manejar datos inbound
    }
    result = outbound_stream.read(&mut buffer) => {
        // Manejar datos outbound
    }
    _ = shutdown_signal => {
        // Graceful shutdown
        break;
    }
}
```

---

## Ejercicios Guiados

### Ejercicio 1: Echo Server Async

Implementa un servidor echo TCP async.

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt};

async fn handle_client(mut socket: TcpStream) {
    let mut buffer = [0; 1024];

    loop {
        match socket.read(&mut buffer).await {
            Ok(0) => break,  // EOF
            Ok(n) => {
                // Echo de vuelta
                if socket.write_all(&buffer[..n]).await.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }
}

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").await.unwrap();
    println!("Servidor escuchando en 127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await.unwrap();
        println!("Nueva conexión de: {}", addr);

        tokio::spawn(handle_client(socket));
    }
}
```

**Para probar**:

```bash
# Terminal 1
cargo run

# Terminal 2
telnet localhost 8080
# Escribe algo y verás el echo
```

### Ejercicio 2: Concurrent Downloads

```rust
use tokio::time::{sleep, Duration};

async fn download_url(url: &str) -> String {
    println!("Descargando {}...", url);
    sleep(Duration::from_secs(2)).await;  // Simula descarga
    format!("Contenido de {}", url)
}

#[tokio::main]
async fn main() {
    let urls = vec![
        "https://example.com/1",
        "https://example.com/2",
        "https://example.com/3",
    ];

    // Lanzar todas las descargas concurrentemente
    let mut handles = vec![];

    for url in urls {
        let handle = tokio::spawn(async move {
            download_url(url).await
        });
        handles.push(handle);
    }

    // Esperar todas
    for handle in handles {
        let result = handle.await.unwrap();
        println!("Resultado: {}", result);
    }
}
```

### Ejercicio 3: Rate Limiting con Canales

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, interval, Duration};

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(10);

    // Productor: genera requests
    tokio::spawn(async move {
        for i in 0..20 {
            tx.send(i).await.unwrap();
            println!("Request {} enviado", i);
        }
    });

    // Rate limiter: procesa max 2 por segundo
    let mut interval = interval(Duration::from_millis(500));

    while let Some(req) = rx.recv().await {
        interval.tick().await;  // Espera intervalo
        println!("Procesando request {}", req);
    }
}
```

---

## Desafío Final: Chat Server Async

Implementa un servidor de chat multiusuario con:

- Múltiples clientes conectados simultáneamente
- Mensajes broadcasted a todos los clientes
- Comandos especiales: `/nick nombre`, `/quit`

**Esqueleto**:

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::sync::{broadcast, mpsc};
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;

type Tx = broadcast::Sender<String>;
type Rx = broadcast::Receiver<String>;

#[tokio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").await.unwrap();
    let (tx, _rx) = broadcast::channel(100);

    println!("Chat server en 127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await.unwrap();
        let tx = tx.clone();
        let rx = tx.subscribe();

        tokio::spawn(handle_client(socket, addr.to_string(), tx, rx));
    }
}

async fn handle_client(socket: TcpStream, addr: String, tx: Tx, mut rx: Rx) {
    let (reader, mut writer) = socket.into_split();
    let mut reader = BufReader::new(reader);
    let mut line = String::new();

    // TODO: Implementar lógica de chat
    // - Leer mensajes del cliente
    // - Broadcast a otros
    // - Manejar /nick y /quit
}
```

<details>
<summary>Pistas</summary>

1. Usa `select!` para leer del socket Y recibir broadcasts simultáneamente
2. Para nicknames, considera `Arc<Mutex<HashMap<Addr, String>>>`
3. Formato de broadcast: `[nickname]: mensaje`

</details>

---

## Errores Comunes

### 1. Olvidar .await

```rust
async fn fetch() -> i32 { 42 }

#[tokio::main]
async fn main() {
    let result = fetch();  // ❌ Result es Future, no i32
    // println!("{}", result);  // Error

    let result = fetch().await;  // ✅ Correcto
    println!("{}", result);
}
```

### 2. Bloquear en Async Context

```rust
use std::thread::sleep;
use std::time::Duration;

#[tokio::main]
async fn main() {
    // ❌ MAL: bloquea el thread del runtime
    sleep(Duration::from_secs(1));

    // ✅ BIEN: yield back al runtime
    tokio::time::sleep(Duration::from_secs(1)).await;
}
```

### 3. No hacer Future Send

```rust
use std::rc::Rc;

async fn not_send() {
    let rc = Rc::new(42);
    some_async_fn().await;  // rc cruza .await
}

#[tokio::main]
async fn main() {
    // tokio::spawn(not_send());  // Error: Future no es Send
}

async fn some_async_fn() {}
```

**Solución**: Usa `Arc` en lugar de `Rc`.

### 4. Deadlock con Mutex estándar

```rust
use std::sync::Mutex;

async fn bad() {
    let m = Mutex::new(0);
    let _guard = m.lock().unwrap();
    some_async().await;  // Mantiene lock cruzando .await = posible deadlock
}

async fn some_async() {}
```

**Solución**: Usa `tokio::sync::Mutex` o libera antes de `.await`.

---

## Autoevaluación

- [ ] Explicar qué es un Future y cómo funciona `poll()`
- [ ] Usar async/await correctamente
- [ ] Entender cuándo y por qué se necesita Pin
- [ ] Aplicar Send/Sync en código async
- [ ] Crear y configurar runtime Tokio
- [ ] Usar canales apropiados (mpsc, oneshot, broadcast, watch)
- [ ] Implementar timeouts y cancelación con select!
- [ ] Identificar y evitar errores comunes (bloqueo, !Send)

---

## Lecturas y Recursos

### Documentación Oficial

1. [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/)
2. [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
3. [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)
4. [std::pin](https://doc.rust-lang.org/std/pin/)

### Crates

5. [tokio](https://docs.rs/tokio/)
6. [tokio::sync](https://docs.rs/tokio/latest/tokio/sync/)

### Artículos Técnicos

7. [Pin, Unpin, and why Rust needs them](https://blog.cloudflare.com/pin-and-unpin-in-rust/)
8. [Async: What is blocking?](https://ryhl.io/blog/async-what-is-blocking/)

---

## Fuentes Citadas

1. **Async Rust Book**. [rust-lang.github.io/async-book/](https://rust-lang.github.io/async-book/) - Libro oficial sobre async/await
2. **std::future::Future**. [doc.rust-lang.org/std/future/trait.Future.html](https://doc.rust-lang.org/std/future/trait.Future.html) - "A Future represents an asynchronous computation"
3. **Tokio Tutorial**. [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial) - Tutorial oficial de Tokio runtime
4. **Tokio - Send bound**. [tokio.rs/tokio/tutorial/spawning#send-bound](https://tokio.rs/tokio/tutorial/spawning#send-bound) - Explicación de Send en spawn
5. **Tokio Scheduler**. [tokio.rs/blog/2019-10-scheduler](https://tokio.rs/blog/2019-10-scheduler) - Work-stealing scheduler design
6. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs) - Uso de async en ztunnel
7. **std::pin Module**. [doc.rust-lang.org/std/pin/](https://doc.rust-lang.org/std/pin/) - Documentación de Pin/Unpin
8. **Cloudflare - Pin and Unpin**. [blog.cloudflare.com/pin-and-unpin-in-rust/](https://blog.cloudflare.com/pin-and-unpin-in-rust/) - Explicación clara de Pin

---

[← Anterior: Ownership Deep Dive](./02-ownership-deep-dive.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Networking & I/O →](./04-networking-io.md)
