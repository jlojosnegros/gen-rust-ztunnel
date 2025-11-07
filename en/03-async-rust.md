# Module 03: Async Rust and Tokio

[← Previous: Ownership Deep Dive](./02-ownership-deep-dive.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Networking & I/O →](./04-networking-io.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Understand** how Futures and the `Future` trait work in Rust
2. **Use** async/await correctly and understand its desugaring
3. **Explain** Pin/Unpin and why they are necessary
4. **Apply** Send/Sync in async contexts for thread-safe code
5. **Work** with the Tokio runtime: tasks, spawn, scheduling
6. **Implement** inter-task communication with channels (mpsc, oneshot, broadcast, watch)
7. **Handle** timeouts, cancellation, and select! for control flow
8. **Recognize** these patterns in ztunnel's async code

**Estimated duration**: 8-10 hours

**Prerequisite**: Modules 01-02 (especially ownership and lifetimes)

---

## 1. Introduction to Async in Rust

### 1.1 Why Async?

**Problem**: Blocking I/O wastes resources.

```rust
// Synchronous (blocking)
use std::net::TcpStream;
use std::io::Read;

fn main() {
    let mut stream = TcpStream::connect("example.com:80").unwrap();
    let mut buffer = [0; 1024];

    // Thread BLOCKED waiting for data
    stream.read(&mut buffer).unwrap();

    println!("Data received");
}
```

**Problem**: To handle 10,000 simultaneous connections you'd need 10,000 threads → unfeasible.

**Async solution**: One thread can handle multiple concurrent tasks without blocking.

### 1.2 Async vs Threads vs Goroutines

**Comparison**:

| Aspect        | Rust async                      | Threads (OS)         | Go goroutines |
| ------------- | ------------------------------- | -------------------- | ------------- |
| **Overhead**  | Very low (~KB)                  | High (MB per thread) | Low (~2KB)    |
| **Model**     | Cooperative (await points)      | Preemptive           | Preemptive    |
| **Runtime**   | Configurable (Tokio, async-std) | OS scheduler         | Go runtime    |
| **Zero-cost** | Yes (if unused, no overhead)    | No                   | No            |

**Source**: [Async Rust Book - Introduction](https://rust-lang.github.io/async-book/)

### 1.3 Async Execution Model in Rust

```
┌─────────────┐
│ async fn    │ ──compiles──> Future (state machine)
└─────────────┘
                                 ↓
                         ┌───────────────┐
                         │    Runtime    │
                         │   (Tokio)     │
                         └───────────────┘
                                 ↓
                         Executor polls Futures
                         until completion
```

**Key**: `async fn` **doesn't execute anything** until you `.await` it in an executor.

---

## 2. Futures: The Heart of Async

### 2.1 The Future Trait

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),      // Future completed
    Pending,       // Not ready yet, will be called again
}
```

**Source**: [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

### 2.2 Implement Future Manually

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
            // Re-schedule to be polled again
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

// Usage (needs runtime)
#[tokio::main]
async fn main() {
    let delay = Delay::new(Duration::from_secs(2));
    delay.await;
    println!("2 seconds later");
}
```

**Concepts**:

- `poll()`: Called by executor to advance the Future
- `Poll::Ready(val)`: Future complete, returns value
- `Poll::Pending`: Not ready, will be re-polled
- `Waker`: Notifies executor that Future can make progress

### 2.3 async/await: Syntactic Sugar

```rust
// Written by programmer
async fn fetch_data() -> String {
    let data = fetch_from_network().await;
    process(data).await
}

// Desugared (approximate)
fn fetch_data() -> impl Future<Output = String> {
    async move {
        let data = fetch_from_network().await;
        process(data).await
    }
}
```

**async fn** returns a `Future`, **await** consumes the Future and returns its Output.

**Source**: [Async Book - async/await](https://rust-lang.github.io/async-book/03_async_await/01_chapter.html)

### 2.4 Comparison with Go

```go
// Go: goroutine (function with 'go')
go func() {
    data := fetchFromNetwork()  // Blocking but in separate goroutine
    process(data)
}()
```

```rust
// Rust: async task
tokio::spawn(async {
    let data = fetch_from_network().await;  // Non-blocking
    process(data).await
});
```

**Differences**:

- Go: Goroutines are preemptive, any function can run in goroutine
- Rust: Async is cooperative, only `async` functions can `.await`
- Rust: Zero-cost if you don't use async

---

## 3. Pin and Unpin

### 3.1 Why Pin?

**Problem**: Futures can contain self-references (self-referential).

```rust,ignore
struct SelfReferential {
    data: String,
    pointer: *const String,  // Points to 'data'
}

// If we move the struct, pointer becomes invalid
let mut s = SelfReferential {
    data: "hello".to_string(),
    pointer: std::ptr::null(),
};
s.pointer = &s.data;  // pointer points to data

let s2 = s;  // MOVE: s2.pointer still points to s.data (INVALID)
```

**Solution**: `Pin<P>` guarantees the value won't move in memory.

### 3.2 Basic Pin

```rust
use std::pin::Pin;

fn main() {
    let value = String::from("hello");

    // Pin on stack (rare in application code)
    let mut value = Box::new(value);
    let pinned: Pin<&mut String> = Pin::new(&mut *value);

    // You can't move the pinned value
    // let moved = *pinned;  // Error: cannot move
}
```

**Rule**: If a Future is not `Unpin`, it must be pinned before polling.

### 3.3 Unpin Trait

```rust
// Most types are Unpin (safe to move)
fn is_unpin<T: Unpin>() {}

fn main() {
    is_unpin::<i32>();        // OK: i32 is Unpin
    is_unpin::<String>();     // OK: String is Unpin
    is_unpin::<Vec<u8>>();    // OK: Vec is Unpin

    // Futures generally are NOT Unpin
    // is_unpin::<impl Future>();  // Probably Error
}
```

**In practice**: The runtime (Tokio) handles Pin automatically when you `.await`.

**Source**: [std::pin](https://doc.rust-lang.org/std/pin/)

### 3.4 Pin in ztunnel

```rust,ignore
// ztunnel rarely uses Pin explicitly
// Tokio and async/await handle it internally

async fn handle_connection(stream: TcpStream) {
    // .await handles Pin automatically
    let result = process_stream(stream).await;
}
```

**Rule of thumb**: If you only use `async fn` and `.await`, you don't need to think about Pin. It only appears in:

- Manual Future implementations
- Low-level async APIs

---

## 4. Send and Sync in Async

### 4.1 Send: Transferable Ownership Between Threads

```rust
fn is_send<T: Send>() {}

fn main() {
    is_send::<i32>();         // OK
    is_send::<String>();      // OK
    is_send::<Vec<u8>>();     // OK

    use std::rc::Rc;
    // is_send::<Rc<i32>>();  // Error: Rc is not Send
}
```

**In async**: A Future is `Send` if it can be sent to another thread.

### 4.2 Futures and Send

```rust
use std::rc::Rc;

// NOT Send (uses Rc)
async fn not_send() {
    let rc = Rc::new(42);
    println!("{}", rc);
}

// Send (uses Arc)
async fn is_send() {
    let arc = std::sync::Arc::new(42);
    println!("{}", arc);
}

#[tokio::main]
async fn main() {
    // Error: not_send() returns Future that is not Send
    // tokio::spawn(not_send());  // Won't compile

    // OK: is_send() returns Future that is Send
    tokio::spawn(is_send());
}
```

**Rule**: `tokio::spawn` requires `Future + Send + 'static`.

**Source**: [Tokio - Send bound](https://tokio.rs/tokio/tutorial/spawning#send-bound)

### 4.3 .await and Send

```rust
use std::sync::Mutex;

async fn problematic() {
    let mutex = Mutex::new(0);
    let _guard = mutex.lock().unwrap();

    // Error: MutexGuard is not Send
    // some_async_fn().await;  // Won't compile if crossing .await

    drop(_guard);  // Solution: drop before .await
    some_async_fn().await;
}

async fn some_async_fn() {}
```

**Rule**: Don't hold `MutexGuard` (or other !Send types) across `.await`.

**Solution**: Use `tokio::sync::Mutex` (async-aware):

```rust
use tokio::sync::Mutex;

async fn correct() {
    let mutex = Mutex::new(0);
    let mut guard = mutex.lock().await;  // Async lock
    *guard += 1;

    some_async_fn().await;  // OK: tokio::Mutex's guard is Send
}

async fn some_async_fn() {}
```

### 4.4 In ztunnel

```rust,ignore
// ztunnel uses Arc + tokio::sync primitives extensively
use std::sync::Arc;
use tokio::sync::RwLock;

pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // Tokio's RwLock
}

impl ProxyState {
    pub async fn fetch_workload(&self, addr: &NetworkAddr) -> Option<Workload> {
        let store = self.workloads.read().await;  // Async read
        store.find_address(addr).cloned()
    }
}
```

**Source**: [ztunnel/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

---

## 5. Tokio: The Async Runtime

### 5.1 Create Runtime

```rust
// Option 1: Macro (most common)
#[tokio::main]
async fn main() {
    println!("Hello from async main");
}

// Option 2: Manual
fn main() {
    let runtime = tokio::runtime::Runtime::new().unwrap();
    runtime.block_on(async {
        println!("Hello from async");
    });
}

// Option 3: Custom multi-threaded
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

**Source**: [Tokio - Runtime](https://docs.rs/tokio/latest/tokio/runtime/)

### 5.2 Spawning Tasks

```rust
#[tokio::main]
async fn main() {
    // Spawn returns JoinHandle
    let handle = tokio::spawn(async {
        println!("Task 1");
        42
    });

    let handle2 = tokio::spawn(async {
        println!("Task 2");
        "done"
    });

    // Await on handles
    let result1 = handle.await.unwrap();
    let result2 = handle2.await.unwrap();

    println!("Results: {}, {}", result1, result2);
}
```

**Differences with threads**:

- `tokio::spawn`: Async task (lightweight, ~2KB)
- `std::thread::spawn`: OS thread (heavyweight, ~2MB)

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
│  Threads "steal" tasks from other  │
│  threads when idle                  │
└─────────────────────────────────────┘
```

**Benefit**: Automatic load balancing.

**Source**: [Tokio Internals](https://tokio.rs/blog/2019-10-scheduler)

### 5.4 Runtime in ztunnel

```rust,ignore
// src/app.rs - ztunnel uses TWO separate runtimes

// Admin runtime (single-threaded)
let admin_runtime = tokio::runtime::Builder::new_current_thread()
    .enable_all()
    .build()?;

// Worker runtime (multi-threaded for data plane)
let worker_runtime = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(config.num_worker_threads)
    .enable_all()
    .build()?;
```

**Reason**: Isolation between control plane (admin) and data plane (workers).

---

## 6. Channels: Inter-Task Communication

### 6.1 mpsc (Multi-Producer, Single-Consumer)

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(32);  // Buffer of 32 messages

    // Clone sender for multiple producers
    let tx2 = tx.clone();

    tokio::spawn(async move {
        tx.send("message 1").await.unwrap();
    });

    tokio::spawn(async move {
        tx2.send("message 2").await.unwrap();
    });

    // Receiver
    while let Some(msg) = rx.recv().await {
        println!("Received: {}", msg);
    }
}
```

**When to use**: Process stream of messages from multiple sources.

**Source**: [tokio::sync::mpsc](https://docs.rs/tokio/latest/tokio/sync/mpsc/)

### 6.2 oneshot (Single-Value Channel)

```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx, rx) = oneshot::channel();

    tokio::spawn(async move {
        // Process something...
        tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
        tx.send(42).unwrap();
    });

    // Wait for result
    let result = rx.await.unwrap();
    println!("Result: {}", result);
}
```

**When to use**: Request-response pattern, get a value from another task.

### 6.3 broadcast (Multi-Producer, Multi-Consumer)

```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() {
    let (tx, mut rx1) = broadcast::channel(16);
    let mut rx2 = tx.subscribe();

    tokio::spawn(async move {
        tx.send("event").unwrap();
    });

    // Both receivers get the message
    println!("rx1: {}", rx1.recv().await.unwrap());
    println!("rx2: {}", rx2.recv().await.unwrap());
}
```

**When to use**: Pub-sub pattern, notify multiple consumers.

### 6.4 watch (Single-Producer, Multi-Consumer)

```rust
use tokio::sync::watch;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = watch::channel("initial");

    tokio::spawn(async move {
        loop {
            // View current value without consuming
            println!("Current value: {}", *rx.borrow());

            // Wait for change
            rx.changed().await.unwrap();
        }
    });

    tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
    tx.send("updated").unwrap();

    tokio::time::sleep(tokio::time::Duration::from_secs(2)).await;
}
```

**When to use**: Share state that changes occasionally (config, global state).

### 6.5 Backpressure

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(2);  // Small buffer

    // Fast producer
    tokio::spawn(async move {
        for i in 0..10 {
            println!("Sending {}", i);
            tx.send(i).await.unwrap();  // Blocks if buffer full
            println!("Sent {}", i);
        }
    });

    // Slow consumer
    while let Some(msg) = rx.recv().await {
        println!("Processing {}", msg);
        sleep(Duration::from_secs(1)).await;  // Slow
    }
}
```

**Backpressure**: Producer automatically slows down if consumer is slow.

---

## 7. Control Flow: select!, timeout, cancellation

### 7.1 select! Macro

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let future1 = sleep(Duration::from_secs(1));
    let future2 = sleep(Duration::from_secs(2));

    tokio::select! {
        _ = future1 => {
            println!("Future 1 completed first");
        }
        _ = future2 => {
            println!("Future 2 completed first");
        }
    }
}
```

**Behavior**: Waits for the first to complete, cancels the others.

**Comparison with Go**:

```go
// Go: select statement
select {
case msg1 := <-chan1:
    fmt.Println("Received from chan1:", msg1)
case msg2 := <-chan2:
    fmt.Println("Received from chan2:", msg2)
}
```

### 7.2 Timeouts

```rust
use tokio::time::{timeout, Duration};

async fn slow_operation() -> String {
    tokio::time::sleep(Duration::from_secs(5)).await;
    "result".to_string()
}

#[tokio::main]
async fn main() {
    match timeout(Duration::from_secs(2), slow_operation()).await {
        Ok(result) => println!("OK: {}", result),
        Err(_) => println!("Timeout!"),
    }
}
```

### 7.3 Cancellation

```rust
use tokio::time::{sleep, Duration};
use tokio::sync::oneshot;

async fn cancelable_task(mut cancel: oneshot::Receiver<()>) {
    tokio::select! {
        _ = sleep(Duration::from_secs(10)) => {
            println!("Task completed");
        }
        _ = cancel => {
            println!("Task cancelled");
        }
    }
}

#[tokio::main]
async fn main() {
    let (cancel_tx, cancel_rx) = oneshot::channel();

    let handle = tokio::spawn(cancelable_task(cancel_rx));

    // Cancel after 2 seconds
    sleep(Duration::from_secs(2)).await;
    cancel_tx.send(()).unwrap();

    handle.await.unwrap();
}
```

### 7.4 select! in ztunnel

```rust,ignore
// Real usage example in ztunnel
tokio::select! {
    result = inbound_stream.read(&mut buffer) => {
        // Handle inbound data
    }
    result = outbound_stream.read(&mut buffer) => {
        // Handle outbound data
    }
    _ = shutdown_signal => {
        // Graceful shutdown
        break;
    }
}
```

---

## Guided Exercises

### Exercise 1: Async Echo Server

Implement an async TCP echo server.

```rust
use tokio::net::{TcpListener, TcpStream};
use tokio::io::{AsyncReadExt, AsyncWriteExt};

async fn handle_client(mut socket: TcpStream) {
    let mut buffer = [0; 1024];

    loop {
        match socket.read(&mut buffer).await {
            Ok(0) => break,  // EOF
            Ok(n) => {
                // Echo back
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
    println!("Server listening on 127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await.unwrap();
        println!("New connection from: {}", addr);

        tokio::spawn(handle_client(socket));
    }
}
```

**To test**:

```bash
# Terminal 1
cargo run

# Terminal 2
telnet localhost 8080
# Type something and you'll see the echo
```

### Exercise 2: Concurrent Downloads

```rust
use tokio::time::{sleep, Duration};

async fn download_url(url: &str) -> String {
    println!("Downloading {}...", url);
    sleep(Duration::from_secs(2)).await;  // Simulate download
    format!("Content from {}", url)
}

#[tokio::main]
async fn main() {
    let urls = vec![
        "https://example.com/1",
        "https://example.com/2",
        "https://example.com/3",
    ];

    // Launch all downloads concurrently
    let mut handles = vec![];

    for url in urls {
        let handle = tokio::spawn(async move {
            download_url(url).await
        });
        handles.push(handle);
    }

    // Wait for all
    for handle in handles {
        let result = handle.await.unwrap();
        println!("Result: {}", result);
    }
}
```

### Exercise 3: Rate Limiting with Channels

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, interval, Duration};

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(10);

    // Producer: generates requests
    tokio::spawn(async move {
        for i in 0..20 {
            tx.send(i).await.unwrap();
            println!("Request {} sent", i);
        }
    });

    // Rate limiter: processes max 2 per second
    let mut interval = interval(Duration::from_millis(500));

    while let Some(req) = rx.recv().await {
        interval.tick().await;  // Wait interval
        println!("Processing request {}", req);
    }
}
```

---

## Final Challenge: Async Chat Server

Implement a multi-user chat server with:

- Multiple clients connected simultaneously
- Messages broadcast to all clients
- Special commands: `/nick name`, `/quit`

**Skeleton**:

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

    println!("Chat server on 127.0.0.1:8080");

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

    // TODO: Implement chat logic
    // - Read messages from client
    // - Broadcast to others
    // - Handle /nick and /quit
}
```

<details>
<summary>Hints</summary>

1. Use `select!` to read from socket AND receive broadcasts simultaneously
2. For nicknames, consider `Arc<Mutex<HashMap<Addr, String>>>`
3. Broadcast format: `[nickname]: message`

</details>

---

## Common Mistakes

### 1. Forgetting .await

```rust
async fn fetch() -> i32 { 42 }

#[tokio::main]
async fn main() {
    let result = fetch();  // ❌ Result is Future, not i32
    // println!("{}", result);  // Error

    let result = fetch().await;  // ✅ Correct
    println!("{}", result);
}
```

### 2. Blocking in Async Context

```rust
use std::thread::sleep;
use std::time::Duration;

#[tokio::main]
async fn main() {
    // ❌ BAD: blocks runtime thread
    sleep(Duration::from_secs(1));

    // ✅ GOOD: yields back to runtime
    tokio::time::sleep(Duration::from_secs(1)).await;
}
```

### 3. Not Making Future Send

```rust
use std::rc::Rc;

async fn not_send() {
    let rc = Rc::new(42);
    some_async_fn().await;  // rc crosses .await
}

#[tokio::main]
async fn main() {
    // tokio::spawn(not_send());  // Error: Future is not Send
}

async fn some_async_fn() {}
```

**Solution**: Use `Arc` instead of `Rc`.

### 4. Deadlock with Standard Mutex

```rust
use std::sync::Mutex;

async fn bad() {
    let m = Mutex::new(0);
    let _guard = m.lock().unwrap();
    some_async().await;  // Holding lock across .await = possible deadlock
}

async fn some_async() {}
```

**Solution**: Use `tokio::sync::Mutex` or release before `.await`.

---

## Self-Assessment

- [ ] Explain what a Future is and how `poll()` works
- [ ] Use async/await correctly
- [ ] Understand when and why Pin is needed
- [ ] Apply Send/Sync in async code
- [ ] Create and configure Tokio runtime
- [ ] Use appropriate channels (mpsc, oneshot, broadcast, watch)
- [ ] Implement timeouts and cancellation with select!
- [ ] Identify and avoid common mistakes (blocking, !Send)

---

## Readings and Resources

### Official Documentation

1. [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/)
2. [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
3. [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)
4. [std::pin](https://doc.rust-lang.org/std/pin/)

### Crates

5. [tokio](https://docs.rs/tokio/)
6. [tokio::sync](https://docs.rs/tokio/latest/tokio/sync/)

### Technical Articles

7. [Pin, Unpin, and why Rust needs them](https://blog.cloudflare.com/pin-and-unpin-in-rust/)
8. [Async: What is blocking?](https://ryhl.io/blog/async-what-is-blocking/)

---

## Cited Sources

1. **Async Rust Book**. [rust-lang.github.io/async-book/](https://rust-lang.github.io/async-book/) - Official book on async/await
2. **std::future::Future**. [doc.rust-lang.org/std/future/trait.Future.html](https://doc.rust-lang.org/std/future/trait.Future.html) - "A Future represents an asynchronous computation"
3. **Tokio Tutorial**. [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial) - Official Tokio runtime tutorial
4. **Tokio - Send bound**. [tokio.rs/tokio/tutorial/spawning#send-bound](https://tokio.rs/tokio/tutorial/spawning#send-bound) - Explanation of Send in spawn
5. **Tokio Scheduler**. [tokio.rs/blog/2019-10-scheduler](https://tokio.rs/blog/2019-10-scheduler) - Work-stealing scheduler design
6. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs) - Async usage in ztunnel
7. **std::pin Module**. [doc.rust-lang.org/std/pin/](https://doc.rust-lang.org/std/pin/) - Documentation on Pin/Unpin
8. **Cloudflare - Pin and Unpin**. [blog.cloudflare.com/pin-and-unpin-in-rust/](https://blog.cloudflare.com/pin-and-unpin-in-rust/) - Clear explanation of Pin

---

[← Previous: Ownership Deep Dive](./02-ownership-deep-dive.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Networking & I/O →](./04-networking-io.md)
