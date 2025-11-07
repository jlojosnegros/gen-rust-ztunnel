# Module 02: Ownership, Borrowing, and Lifetimes in Depth

[← Previous: Rust Foundations](./01-rust-foundations.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Async Rust →](./03-async-rust.md)

## Module Objectives

Upon completing this module, you will be able to:

1. **Master** ownership and borrowing rules in complex cases
2. **Compare** Rust ownership with C++ RAII and understand critical differences
3. **Apply** lifetimes correctly, including advanced cases (HRTB)
4. **Use** interior mutability (Cell, RefCell, Mutex, RwLock) appropriately
5. **Select** the correct smart pointer (Box, Rc, Arc) for each situation
6. **Recognize** these patterns in ztunnel and apply them in contributions

**Estimated duration**: 6-8 hours

**Prerequisite**: Module 01 or equivalent basic Rust knowledge

---

## 1. Ownership: Beyond RAII

### 1.1 Ownership vs C++ RAII

**RAII (Resource Acquisition Is Initialization)** in C++:

```cpp
// C++: Basic RAII
{
    std::unique_ptr<Resource> r = std::make_unique<Resource>();
    // r is automatically destroyed when leaving scope
}

// Explicit move
std::unique_ptr<Resource> r1 = std::make_unique<Resource>();
std::unique_ptr<Resource> r2 = std::move(r1);  // r1 is now nullptr
```

**Ownership in Rust**:

```rust
// Rust: Automatic ownership
{
    let r = Resource::new();
    // r is automatically dropped when leaving scope
}

// Implicit move (move semantics by default)
let r1 = Resource::new();
let r2 = r1;  // r1 is no longer valid (moved)
// println!("{:?}", r1);  // ❌ Compile error

struct Resource {
    data: String,
}

impl Resource {
    fn new() -> Self {
        Resource { data: String::from("resource") }
    }
}
```

**Key differences**:

| Aspect                    | C++                      | Rust                          |
| ------------------------- | ------------------------ | ----------------------------- |
| **Move by default**       | No (copy by default)     | Yes (for non-Copy types)      |
| **Verification**          | Runtime (nullptr checks) | Compile-time (borrow checker) |
| **Use after move**        | Undefined behavior       | Compile error                 |
| **Aliasing + mutability** | Allowed (dangerous)      | Forbidden by borrow checker   |

**Source**: [Rust Book - Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

### 1.2 The Three Rules of Ownership

1. **Each value in Rust has exactly one owner**
2. **There can only be one owner at a time**
3. **When the owner goes out of scope, the value is dropped**

```rust
fn main() {
    let s1 = String::from("hello");  // s1 is owner

    let s2 = s1;  // Ownership moves to s2
                  // s1 is NO longer valid

    // println!("{}", s1);  // ❌ Error: value borrowed after move

    println!("{}", s2);  // ✅ OK
}  // s2 is dropped here
```

### 1.3 Copy vs Move Semantics

**Types that implement `Copy`** (stack-only, fixed size):

```rust
fn main() {
    let x = 5;        // i32 implements Copy
    let y = x;        // x is copied, not moved
    println!("{} {}", x, y);  // ✅ Both valid

    let (a, b) = (true, 3.14);  // bool and f64 are also Copy
    let (c, d) = (a, b);
    println!("{} {} {} {}", a, b, c, d);  // ✅ OK
}
```

**Types that do NOT implement `Copy`** (heap, or contain heap):

```rust
fn main() {
    let s1 = String::from("hello");  // String is NOT Copy
    let s2 = s1;  // Move, not copy
    // println!("{}", s1);  // ❌ Error

    let v1 = vec![1, 2, 3];  // Vec is NOT Copy
    let v2 = v1;  // Move
    // println!("{:?}", v1);  // ❌ Error
}
```

**How to make a type Copy**:

```rust
#[derive(Copy, Clone)]  // Copy requires Clone
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = p1;  // Copy (not move)
    println!("{} {}", p1.x, p2.x);  // ✅ Both valid
}
```

**Rule**: You can only implement `Copy` if **all** fields implement `Copy`.

```rust
// ❌ Won't compile: String is not Copy
// #[derive(Copy, Clone)]
// struct User {
//     name: String,  // Error!
// }

// ✅ OK: use &str (reference, which is Copy)
#[derive(Copy, Clone)]
struct User<'a> {
    name: &'a str,
}
```

---

## 2. Borrowing: Shared and Mutable References

### 2.1 Borrowing Rules

1. **You can have**:
   - **Any number** of immutable references (`&T`), **OR**
   - **Exactly one** mutable reference (`&mut T`)
2. **References must always be valid** (no dangling)

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;  // OK: immutable reference
    let r2 = &s;  // OK: another immutable reference
    println!("{} {}", r1, r2);
    // r1 and r2 go out of scope here (Non-Lexical Lifetimes)

    let r3 = &mut s;  // OK: now we can take exclusive mutation
    r3.push_str(" world");
    println!("{}", r3);
}
```

**Common error** (violating rules):

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;      // Immutable borrow
    let r2 = &mut s;  // ❌ Error: cannot mutate while there's immutable borrow

    println!("{} {}", r1, r2);
}
```

**Error message**:

```
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
```

### 2.2 Non-Lexical Lifetimes (NLL)

Since Rust 2018, references are considered "active" only until their **last use**:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;
    println!("{} {}", r1, r2);
    // r1 and r2 are NOT used anymore after here

    let r3 = &mut s;  // ✅ OK: r1 and r2 are no longer active
    r3.push_str(" world");
    println!("{}", r3);
}
```

**Before NLL (Rust 2015)**: `r1` and `r2` lasted until the end of scope, causing an error.

**Source**: [RFC 2094 - Non-Lexical Lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html)

### 2.3 Borrowing in Functions

```rust
fn calculate_length(s: &String) -> usize {  // Immutable borrow
    s.len()
}  // s goes out of scope, but is NOT dropped (not the owner)

fn append_world(s: &mut String) {  // Mutable borrow
    s.push_str(" world");
}

fn main() {
    let mut s = String::from("hello");

    let len = calculate_length(&s);  // Borrow s
    println!("Length of '{}' is {}", s, len);  // s still valid

    append_world(&mut s);  // Borrow mutably
    println!("{}", s);  // hello world
}
```

**Comparison with C++**:

```cpp
// C++: references don't have special syntax at call sites
void append_world(std::string& s) {
    s += " world";
}

int main() {
    std::string s = "hello";
    append_world(s);  // Implicit that it's a reference
}
```

In Rust, `&` and `&mut` are **explicit** in both signature and call site.

### 2.4 Borrowing in ztunnel

**Real example** (`src/proxy/connection_manager.rs`):

```rust,ignore
impl ConnectionManager {
    pub async fn proxy(
        &self,                    // Immutable borrow of self
        source_addr: SocketAddr,
        stream: TcpStream,
    ) -> Result<(), Box<dyn std::error::Error>> {
        // Uses self without taking ownership
        let upstream = self.state.fetch_upstream(&destination)?;
        // ...
    }
}
```

**Why `&self`**: The connection manager must survive to handle multiple concurrent connections.

---

## 3. Lifetimes: Annotations and Elision

### 3.1 Why Lifetimes?

The compiler needs to verify that **references never outlive their referent**.

```rust
// ❌ Error: dangling reference
fn dangle() -> &String {  // Missing lifetime!
    let s = String::from("hello");
    &s  // s is dropped when exiting, reference is invalid
}
```

**Fix**: Return ownership, not reference:

```rust
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // Move ownership to caller
}
```

### 3.2 Lifetime Annotations

When there are **multiple references**, the compiler may need help:

```rust
// ❌ Error: needs lifetimes
// fn longest(x: &str, y: &str) -> &str {
//     if x.len() > y.len() { x } else { y }
// }

// ✅ With lifetime annotation
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("short");
        result = longest(s1.as_str(), s2.as_str());
        println!("{}", result);  // OK: s2 still alive
    }
    // println!("{}", result);  // ❌ Error: s2 no longer alive
}
```

**Interpretation of `'a`**:

> The returned reference lives **at least as long as** the minimum of `x` and `y`.

### 3.3 Lifetime Elision

The compiler **infers** lifetimes in common cases:

**Elision rules**:

1. Each reference parameter gets its own lifetime
2. If there's exactly one input lifetime, it's assigned to output
3. If there's `&self` or `&mut self`, its lifetime is assigned to output

```rust
// Written by programmer:
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap()
}

// Interpreted by compiler:
fn first_word<'a>(s: &'a str) -> &'a str {
    s.split_whitespace().next().unwrap()
}
```

**Source**: [Rust Reference - Lifetime Elision](https://doc.rust-lang.org/reference/lifetime-elision.html)

### 3.4 Lifetimes in Structs

When a struct contains references, it needs lifetimes:

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,  // Reference with lifetime
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }

    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention: {}", announcement);
        self.part  // Returns the part with struct's lifetime
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("Could not find '.'");

    let excerpt = ImportantExcerpt {
        part: first_sentence,
    };

    println!("{}", excerpt.part);
}  // excerpt goes out of scope before novel (OK)
```

**Rule**: The struct **cannot** outlive the reference it contains.

### 3.5 Lifetime Bounds in Generics

```rust
use std::fmt::Display;

// T must live at least as long as 'a
fn longest_with_announcement<'a, T>(
    x: &'a str,
    y: &'a str,
    ann: T,
) -> &'a str
where
    T: Display,
{
    println!("Announcement: {}", ann);
    if x.len() > y.len() { x } else { y }
}
```

### 3.6 Static Lifetime

`'static` means the reference lives **for the entire program**:

```rust
// String literals have 'static lifetime
let s: &'static str = "I have a static lifetime.";

// References to global constants
static GREETING: &str = "Hello, world!";

fn get_greeting() -> &'static str {
    GREETING
}
```

**Usage in ztunnel**: String literals for metric keys, protocol names, etc.

### 3.7 Higher-Rank Trait Bounds (HRTB)

HRTB are polymorphic lifetimes: `for<'a>`.

```rust
// Trait that works for any lifetime
trait DoSomething {
    fn do_it<'a>(&self, x: &'a str) -> &'a str;
}

// Function that accepts any type that implements DoSomething
// for ANY lifetime
fn apply<F>(f: F, x: &str) -> &str
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    f(x)
}

fn main() {
    let result = apply(|s| s, "hello");
    println!("{}", result);
}
```

**When they appear**:

- Closures working with references
- Complex trait objects
- Advanced generic APIs

**Source**: [Rust Nomicon - HRTB](https://doc.rust-lang.org/nomicon/hrtb.html)

---

## 4. Interior Mutability

Sometimes you need mutability **through an immutable reference**. This is "interior mutability".

### 4.1 Cell<T> (Single-threaded, Copy types)

```rust
use std::cell::Cell;

struct Counter {
    count: Cell<u32>,  // Internally mutable
}

impl Counter {
    fn new() -> Self {
        Counter { count: Cell::new(0) }
    }

    fn increment(&self) {  // &self, not &mut self!
        let current = self.count.get();
        self.count.set(current + 1);
    }

    fn get(&self) -> u32 {
        self.count.get()
    }
}

fn main() {
    let counter = Counter::new();  // No mut
    counter.increment();
    counter.increment();
    println!("Count: {}", counter.get());  // 2
}
```

**`Cell` restrictions**:

- Only for `Copy` types
- Single-threaded
- Doesn't give references to interior

### 4.2 RefCell<T> (Single-threaded, runtime borrow checking)

```rust
use std::cell::RefCell;

struct Database {
    data: RefCell<Vec<String>>,
}

impl Database {
    fn new() -> Self {
        Database {
            data: RefCell::new(Vec::new()),
        }
    }

    fn add(&self, item: String) {  // &self, not &mut self
        self.data.borrow_mut().push(item);  // Mutable borrow at runtime
    }

    fn get(&self, index: usize) -> Option<String> {
        self.data.borrow().get(index).cloned()
    }
}

fn main() {
    let db = Database::new();
    db.add("Item 1".to_string());
    db.add("Item 2".to_string());

    println!("{:?}", db.get(0));  // Some("Item 1")
}
```

**Runtime panic** if you violate rules:

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(vec![1, 2, 3]);

    let r1 = data.borrow();  // Immutable borrow
    // let r2 = data.borrow_mut();  // ❌ PANIC: already borrowed

    drop(r1);  // End immutable borrow
    let r2 = data.borrow_mut();  // ✅ OK now
}
```

**When to use `RefCell`**:

- You know borrowing rules are followed, but compiler can't verify it
- Mocking/testing
- Complex data structures (e.g., graphs)

**Comparison with C++**:

```cpp
// C++: mutable keyword
class Counter {
    mutable int count = 0;  // Can mutate in const methods
public:
    void increment() const {  // const method
        ++count;  // OK: count is mutable
    }
};
```

Rust `RefCell` is similar but with **runtime checking**.

### 4.3 Mutex<T> and RwLock<T> (Multi-threaded)

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter_clone = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter_clone.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap());  // 10
}
```

**`Mutex` vs `RefCell`**:

| Aspect             | RefCell              | Mutex                    |
| ------------------ | -------------------- | ------------------------ |
| **Thread safety**  | No (single-threaded) | Yes (multi-threaded)     |
| **Overhead**       | Low                  | High (syscalls)          |
| **Panic or block** | Panic if violates    | Blocks thread until lock |

**`RwLock`**: Allows multiple readers OR one writer (similar to `RefCell` but thread-safe).

```rust
use std::sync::{Arc, RwLock};

fn main() {
    let data = Arc::new(RwLock::new(vec![1, 2, 3]));

    // Multiple concurrent readers
    let r1 = data.read().unwrap();
    let r2 = data.read().unwrap();
    println!("{:?} {:?}", *r1, *r2);
    drop(r1);
    drop(r2);

    // One exclusive writer
    let mut w = data.write().unwrap();
    w.push(4);
}
```

**In ztunnel**: `Mutex` and `RwLock` are used to share state between threads of the async runtime.

**Example** (`src/state.rs`):

```rust,ignore
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // Frequent reads, rare writes
    // ...
}
```

**Sources**:

- [std::cell documentation](https://doc.rust-lang.org/std/cell/)
- [std::sync::Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html)

---

## 5. Smart Pointers

### 5.1 Box<T> (Heap Allocation)

`Box<T>` allocates `T` on the heap instead of the stack.

**When to use**:

- Types of unknown size at compile-time
- Large data you don't want to copy
- Trait objects (`Box<dyn Trait>`)

```rust
fn main() {
    // Heap allocation
    let b = Box::new(5);
    println!("b = {}", b);

    // Recursive types (need indirection)
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }

    use List::{Cons, Nil};
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
}
```

**Comparison with C++**:

```cpp
// C++: unique_ptr (equivalent to Box)
auto b = std::make_unique<int>(5);
```

### 5.2 Rc<T> (Reference Counting, single-threaded)

`Rc<T>` allows **multiple owners** via reference counting.

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(vec![1, 2, 3]);
    println!("Count after creating a: {}", Rc::strong_count(&a));  // 1

    let b = Rc::clone(&a);  // Increment counter, does NOT copy data
    println!("Count after creating b: {}", Rc::strong_count(&a));  // 2

    {
        let c = Rc::clone(&a);
        println!("Count after creating c: {}", Rc::strong_count(&a));  // 3
    }  // c is dropped, counter decrements

    println!("Count after c goes out of scope: {}", Rc::strong_count(&a));  // 2
}
```

**Restrictions**:

- **Only immutable** (use `Rc<RefCell<T>>` for mutability)
- **Not thread-safe** (use `Arc` for multi-threading)

**Comparison with C++**:

```cpp
// C++: shared_ptr
auto a = std::make_shared<std::vector<int>>({1, 2, 3});
auto b = a;  // Increment ref count
```

### 5.3 Arc<T> (Atomic Reference Counting, multi-threaded)

`Arc<T>` is the thread-safe version of `Rc<T>`.

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3, 4, 5]);

    let mut handles = vec![];

    for i in 0..3 {
        let data_clone = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("Thread {}: {:?}", i, data_clone);
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }
}
```

**In ztunnel**: `Arc` is used EXTENSIVELY to share immutable state between async tasks.

**Example** (`src/state.rs`):

```rust,ignore
pub struct Upstream {
    pub workload: Arc<Workload>,  // Shared between connections
    // ...
}
```

**Source**: [std::sync::Arc documentation](https://doc.rust-lang.org/std/sync/struct.Arc.html)

### 5.4 Rc vs Arc vs Box

| Pointer  | Ownership | Thread-safe | Mutability                | Usage                        |
| -------- | --------- | ----------- | ------------------------- | ---------------------------- |
| `Box<T>` | Unique    | N/A         | Yes (with `mut`)          | Simple heap allocation       |
| `Rc<T>`  | Shared    | No          | No (use `Rc<RefCell<T>>`) | DAGs, single-threaded graphs |
| `Arc<T>` | Shared    | Yes         | No (use `Arc<Mutex<T>>`)  | Multi-threaded shared state  |

### 5.5 Weak<T> (Reference Cycles)

`Weak<T>` is a reference without ownership (doesn't increment ref count).

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,  // Not owner
    children: RefCell<Vec<Rc<Node>>>,  // Owners
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });

    *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    println!("Leaf parent: {:?}", leaf.parent.borrow().upgrade());
}
```

**Without `Weak`**: Reference cycle → memory leak (ref count never reaches 0).

---

## Guided Exercises

### Exercise 1: Implement Cache with Interior Mutability

```rust
use std::cell::RefCell;
use std::collections::HashMap;

struct Cache<K, V> {
    store: RefCell<HashMap<K, V>>,
}

impl<K: Eq + std::hash::Hash, V: Clone> Cache<K, V> {
    fn new() -> Self {
        Cache {
            store: RefCell::new(HashMap::new()),
        }
    }

    fn get(&self, key: &K) -> Option<V> {
        self.store.borrow().get(key).cloned()
    }

    fn insert(&self, key: K, value: V) {
        self.store.borrow_mut().insert(key, value);
    }
}

fn main() {
    let cache = Cache::new();  // No mut
    cache.insert("key1", 100);
    cache.insert("key2", 200);

    println!("{:?}", cache.get(&"key1"));  // Some(100)
    println!("{:?}", cache.get(&"key3"));  // None
}
```

### Exercise 2: Share State Between Threads

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let data = Arc::new(Mutex::new(Vec::new()));
    let mut handles = vec![];

    for i in 0..5 {
        let data_clone = Arc::clone(&data);
        let handle = thread::spawn(move || {
            let mut vec = data_clone.lock().unwrap();
            vec.push(i);
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {:?}", *data.lock().unwrap());
}
```

### Exercise 3: Complex Lifetime

```rust
struct Context<'a> {
    message: &'a str,
}

impl<'a> Context<'a> {
    fn new(message: &'a str) -> Self {
        Context { message }
    }

    fn get_message(&self) -> &str {  // Inferred lifetime: &'a str
        self.message
    }
}

fn create_context<'a>(message: &'a str) -> Context<'a> {
    Context::new(message)
}

fn main() {
    let message = String::from("Hello, lifetimes!");
    let ctx = create_context(&message);
    println!("{}", ctx.get_message());
}  // OK: message outlives ctx
```

---

## Final Challenge: Implement Bidirectional Graph with Rc/Weak

Implement a graph where nodes have references to parents (weak) and children (strong).

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    id: usize,
    children: RefCell<Vec<Rc<Node>>>,
    parent: RefCell<Weak<Node>>,
}

impl Node {
    fn new(id: usize) -> Rc<Self> {
        Rc::new(Node {
            id,
            children: RefCell::new(vec![]),
            parent: RefCell::new(Weak::new()),
        })
    }

    fn add_child(parent: &Rc<Node>, child: &Rc<Node>) {
        parent.children.borrow_mut().push(Rc::clone(child));
        *child.parent.borrow_mut() = Rc::downgrade(parent);
    }
}

fn main() {
    let root = Node::new(1);
    let child1 = Node::new(2);
    let child2 = Node::new(3);

    Node::add_child(&root, &child1);
    Node::add_child(&root, &child2);

    println!("Root has {} children", root.children.borrow().len());

    if let Some(parent) = child1.parent.borrow().upgrade() {
        println!("Child 1's parent is node {}", parent.id);
    }
}
```

---

## Common Mistakes

1. **Using Rc in multi-threading** → Won't compile (`Rc<T>` is not `Send`)
   - Solution: Use `Arc<T>`

2. **Reference cycles with Rc** → Memory leak
   - Solution: Use `Weak<T>` to break cycles

3. **Runtime panic with RefCell**
   - Solution: Ensure borrows don't overlap; use `try_borrow()`

4. **Deadlock with Mutex**
   - Solution: Acquire locks in consistent order; use timeout

---

## Self-Assessment

- [ ] Explain differences between Rust ownership and C++ RAII
- [ ] Apply borrowing rules in complex cases
- [ ] Annotate lifetimes correctly, including structs
- [ ] Select Cell/RefCell/Mutex/RwLock appropriately
- [ ] Use Box/Rc/Arc according to use case
- [ ] Avoid reference cycles with Weak

---

## Cited Sources

1. **Rust Book - Ownership**. [doc.rust-lang.org/book/ch04-00-understanding-ownership.html](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
2. **RFC 2094 - NLL**. [rust-lang.github.io/rfcs/2094-nll.html](https://rust-lang.github.io/rfcs/2094-nll.html)
3. **Rust Reference - Lifetime Elision**. [doc.rust-lang.org/reference/lifetime-elision.html](https://doc.rust-lang.org/reference/lifetime-elision.html)
4. **Rust Nomicon - HRTB**. [doc.rust-lang.org/nomicon/hrtb.html](https://doc.rust-lang.org/nomicon/hrtb.html)
5. **std::cell Module**. [doc.rust-lang.org/std/cell/](https://doc.rust-lang.org/std/cell/)
6. **std::sync::Arc**. [doc.rust-lang.org/std/sync/struct.Arc.html](https://doc.rust-lang.org/std/sync/struct.Arc.html)
7. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

---

[← Previous: Rust Foundations](./01-rust-foundations.md) | [Back to Roadmap](./00-roadmap.md) | [Next: Async Rust →](./03-async-rust.md)
