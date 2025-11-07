# Módulo 02: Ownership, Borrowing y Lifetimes en Profundidad

[← Anterior: Rust Foundations](./01-rust-foundations.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Async Rust →](./03-async-rust.md)

## Objetivos del Módulo

Al completar este módulo, serás capaz de:

1. **Dominar** las reglas de ownership y borrowing en casos complejos
2. **Comparar** ownership de Rust con RAII de C++ y entender las diferencias críticas
3. **Aplicar** lifetimes correctamente, incluyendo casos avanzados (HRTB)
4. **Usar** interior mutability (Cell, RefCell, Mutex, RwLock) apropiadamente
5. **Seleccionar** el smart pointer correcto (Box, Rc, Arc) para cada situación
6. **Reconocer** estos patrones en ztunnel y aplicarlos en contribuciones

**Duración estimada**: 6-8 horas

**Prerequisito**: Módulo 01 o conocimiento equivalente de Rust básico

---

## 1. Ownership: Más Allá de RAII

### 1.1 Ownership vs RAII de C++

**RAII (Resource Acquisition Is Initialization)** en C++:

```cpp
// C++: RAII básico
{
    std::unique_ptr<Resource> r = std::make_unique<Resource>();
    // r se destruye automáticamente al salir del scope
}

// Movimiento explícito
std::unique_ptr<Resource> r1 = std::make_unique<Resource>();
std::unique_ptr<Resource> r2 = std::move(r1);  // r1 ahora es nullptr
```

**Ownership en Rust**:

```rust
// Rust: Ownership automático
{
    let r = Resource::new();
    // r se droppea automáticamente al salir del scope
}

// Movimiento implícito (move semantics por defecto)
let r1 = Resource::new();
let r2 = r1;  // r1 ya no es válido (moved)
// println!("{:?}", r1);  // ❌ Error de compilación

struct Resource {
    data: String,
}

impl Resource {
    fn new() -> Self {
        Resource { data: String::from("resource") }
    }
}
```

**Diferencias clave**:

| Aspecto                    | C++                      | Rust                          |
| -------------------------- | ------------------------ | ----------------------------- |
| **Move por defecto**       | No (copia por defecto)   | Sí (para tipos no-Copy)       |
| **Verificación**           | Runtime (nullptr checks) | Compile-time (borrow checker) |
| **Uso después de move**    | Undefined behavior       | Error de compilación          |
| **Aliasing + mutabilidad** | Permitido (peligroso)    | Prohibido por borrow checker  |

**Fuente**: [Rust Book - Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

### 1.2 Las Tres Reglas de Ownership

1. **Cada valor en Rust tiene exactamente un owner**
2. **Solo puede haber un owner a la vez**
3. **Cuando el owner sale de scope, el valor se dropea**

```rust
fn main() {
    let s1 = String::from("hello");  // s1 es owner

    let s2 = s1;  // Ownership se mueve a s2
                  // s1 ya NO es válido

    // println!("{}", s1);  // ❌ Error: value borrowed after move

    println!("{}", s2);  // ✅ OK
}  // s2 se dropea aquí
```

### 1.3 Copy vs Move Semantics

**Tipos que implementan `Copy`** (stack-only, tamaño fijo):

```rust
fn main() {
    let x = 5;        // i32 implementa Copy
    let y = x;        // x se copia, no se mueve
    println!("{} {}", x, y);  // ✅ Ambos válidos

    let (a, b) = (true, 3.14);  // bool y f64 también son Copy
    let (c, d) = (a, b);
    println!("{} {} {} {}", a, b, c, d);  // ✅ OK
}
```

**Tipos que NO implementan `Copy`** (heap, o contienen heap):

```rust
fn main() {
    let s1 = String::from("hello");  // String NO es Copy
    let s2 = s1;  // Move, no copy
    // println!("{}", s1);  // ❌ Error

    let v1 = vec![1, 2, 3];  // Vec NO es Copy
    let v2 = v1;  // Move
    // println!("{:?}", v1);  // ❌ Error
}
```

**Cómo hacer un tipo Copy**:

```rust
#[derive(Copy, Clone)]  // Copy requiere Clone
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 5, y: 10 };
    let p2 = p1;  // Copy (no move)
    println!("{} {}", p1.x, p2.x);  // ✅ Ambos válidos
}
```

**Regla**: Solo puedes implementar `Copy` si **todos** los campos implementan `Copy`.

```rust
// ❌ No compila: String no es Copy
// #[derive(Copy, Clone)]
// struct User {
//     name: String,  // Error!
// }

// ✅ OK: usa &str (referencia, que es Copy)
#[derive(Copy, Clone)]
struct User<'a> {
    name: &'a str,
}
```

---

## 2. Borrowing: Referencias Compartidas e Inmutables

### 2.1 Reglas de Borrowing

1. **Puedes tener**:
   - **Cualquier número** de referencias inmutables (`&T`), **O**
   - **Exactamente una** referencia mutable (`&mut T`)
2. **Las referencias deben ser siempre válidas** (no dangling)

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;  // OK: referencia inmutable
    let r2 = &s;  // OK: otra referencia inmutable
    println!("{} {}", r1, r2);
    // r1 y r2 salen de scope aquí (Non-Lexical Lifetimes)

    let r3 = &mut s;  // OK: ahora podemos tomar mutación exclusiva
    r3.push_str(" world");
    println!("{}", r3);
}
```

**Error común** (violar reglas):

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;      // Inmutable borrow
    let r2 = &mut s;  // ❌ Error: no puedes mutar mientras hay borrow inmutable

    println!("{} {}", r1, r2);
}
```

**Mensaje de error**:

```
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
```

### 2.2 Non-Lexical Lifetimes (NLL)

Desde Rust 2018, las referencias se consideran "activas" solo hasta su **último uso**:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;
    println!("{} {}", r1, r2);
    // r1 y r2 NO se usan más después de aquí

    let r3 = &mut s;  // ✅ OK: r1 y r2 ya no están activas
    r3.push_str(" world");
    println!("{}", r3);
}
```

**Antes de NLL (Rust 2015)**: `r1` y `r2` duraban hasta el final del scope, causando error.

**Fuente**: [RFC 2094 - Non-Lexical Lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html)

### 2.3 Borrowing en Funciones

```rust
fn calculate_length(s: &String) -> usize {  // Borrow inmutable
    s.len()
}  // s sale de scope, pero NO se dropea (no es owner)

fn append_world(s: &mut String) {  // Borrow mutable
    s.push_str(" world");
}

fn main() {
    let mut s = String::from("hello");

    let len = calculate_length(&s);  // Prestamos s
    println!("Length of '{}' is {}", s, len);  // s todavía válido

    append_world(&mut s);  // Prestamos mutably
    println!("{}", s);  // hello world
}
```

**Comparación con C++**:

```cpp
// C++: referencias no tienen sintaxis especial en llamadas
void append_world(std::string& s) {
    s += " world";
}

int main() {
    std::string s = "hello";
    append_world(s);  // Implícito que es referencia
}
```

En Rust, `&` y `&mut` son **explícitos** tanto en firma como en call site.

### 2.4 Borrowing en ztunnel

**Ejemplo real** (`src/proxy/connection_manager.rs`):

```rust,ignore
impl ConnectionManager {
    pub async fn proxy(
        &self,                    // Borrow inmutable de self
        source_addr: SocketAddr,
        stream: TcpStream,
    ) -> Result<(), Box<dyn std::error::Error>> {
        // Usa self sin tomar ownership
        let upstream = self.state.fetch_upstream(&destination)?;
        // ...
    }
}
```

**Por qué `&self`**: El connection manager debe sobrevivir para manejar múltiples conexiones concurrentes.

---

## 3. Lifetimes: Anotaciones y Elision

### 3.1 ¿Por Qué Lifetimes?

El compilador necesita verificar que **referencias nunca outliven su referent**.

```rust
// ❌ Error: dangling reference
fn dangle() -> &String {  // Falta lifetime!
    let s = String::from("hello");
    &s  // s se dropea al salir, referencia es inválida
}
```

**Corrección**: Devolver ownership, no referencia:

```rust
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // Movemos ownership al caller
}
```

### 3.2 Lifetime Annotations

Cuando hay **múltiples referencias**, el compilador puede necesitar ayuda:

```rust
// ❌ Error: necesita lifetimes
// fn longest(x: &str, y: &str) -> &str {
//     if x.len() > y.len() { x } else { y }
// }

// ✅ Con anotación de lifetime
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("short");
        result = longest(s1.as_str(), s2.as_str());
        println!("{}", result);  // OK: s2 aún vive
    }
    // println!("{}", result);  // ❌ Error: s2 ya no vive
}
```

**Interpretación de `'a`**:

> La referencia devuelta vive **al menos tanto como** el mínimo de `x` e `y`.

### 3.3 Lifetime Elision

El compilador **infiere** lifetimes en casos comunes:

**Reglas de elision**:

1. Cada parámetro referencia obtiene su propio lifetime
2. Si hay exactamente un input lifetime, se asigna al output
3. Si hay `&self` o `&mut self`, su lifetime se asigna al output

```rust
// Escrito por el programador:
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap()
}

// Interpretado por el compilador:
fn first_word<'a>(s: &'a str) -> &'a str {
    s.split_whitespace().next().unwrap()
}
```

**Fuente**: [Rust Reference - Lifetime Elision](https://doc.rust-lang.org/reference/lifetime-elision.html)

### 3.4 Lifetimes en Structs

Cuando un struct contiene referencias, necesita lifetimes:

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,  // Referencia con lifetime
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }

    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention: {}", announcement);
        self.part  // Devuelve la parte con lifetime del struct
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("Could not find '.'");

    let excerpt = ImportantExcerpt {
        part: first_sentence,
    };

    println!("{}", excerpt.part);
}  // excerpt sale de scope antes que novel (OK)
```

**Regla**: El struct **no puede** outlive la referencia que contiene.

### 3.5 Lifetime Bounds en Generics

```rust
use std::fmt::Display;

// T debe vivir al menos tanto como 'a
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

`'static` significa que la referencia vive **durante todo el programa**:

```rust
// String literals tienen lifetime 'static
let s: &'static str = "I have a static lifetime.";

// Referencias a constantes globales
static GREETING: &str = "Hello, world!";

fn get_greeting() -> &'static str {
    GREETING
}
```

**Uso en ztunnel**: Strings literales para claves de métricas, nombres de protocolos, etc.

### 3.7 Higher-Rank Trait Bounds (HRTB)

HRTB son lifetimes polimórficos: `for<'a>`.

```rust
// Trait que funciona para cualquier lifetime
trait DoSomething {
    fn do_it<'a>(&self, x: &'a str) -> &'a str;
}

// Función que acepta cualquier tipo que implemente DoSomething
// para CUALQUIER lifetime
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

**Cuándo aparecen**:

- Closures que trabajan con referencias
- Trait objects complejos
- APIs genéricas avanzadas

**Fuente**: [Rust Nomicon - HRTB](https://doc.rust-lang.org/nomicon/hrtb.html)

---

## 4. Interior Mutability

A veces necesitas mutabilidad **a través de referencia inmutable**. Esto es "interior mutability".

### 4.1 Cell<T> (Single-threaded, Copy types)

```rust
use std::cell::Cell;

struct Counter {
    count: Cell<u32>,  // Mutable internamente
}

impl Counter {
    fn new() -> Self {
        Counter { count: Cell::new(0) }
    }

    fn increment(&self) {  // ¡&self, no &mut self!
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

**Restricciones de `Cell`**:

- Solo para tipos `Copy`
- Single-threaded
- No da referencias al interior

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

    fn add(&self, item: String) {  // &self, no &mut self
        self.data.borrow_mut().push(item);  // Borrow mutable en runtime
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

**Panic en runtime** si violas reglas:

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(vec![1, 2, 3]);

    let r1 = data.borrow();  // Inmutable borrow
    // let r2 = data.borrow_mut();  // ❌ PANIC: already borrowed

    drop(r1);  // Termina borrow inmutable
    let r2 = data.borrow_mut();  // ✅ OK ahora
}
```

**Cuándo usar `RefCell`**:

- Sabes que las reglas de borrowing se cumplen, pero el compilador no puede verificarlo
- Mocking/testing
- Estructuras de datos complejas (e.g., grafos)

**Comparación con C++**:

```cpp
// C++: mutable keyword
class Counter {
    mutable int count = 0;  // Puede mutar en métodos const
public:
    void increment() const {  // const method
        ++count;  // OK: count es mutable
    }
};
```

Rust `RefCell` es similar pero con **runtime checking**.

### 4.3 Mutex<T> y RwLock<T> (Multi-threaded)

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

| Aspecto           | RefCell               | Mutex                             |
| ----------------- | --------------------- | --------------------------------- |
| **Thread safety** | No (single-threaded)  | Sí (multi-threaded)               |
| **Overhead**      | Bajo                  | Alto (syscalls)                   |
| **Panic o block** | Panic si viola reglas | Bloquea thread hasta obtener lock |

**`RwLock`**: Permite múltiples lectores O un escritor (similar a `RefCell` pero thread-safe).

```rust
use std::sync::{Arc, RwLock};

fn main() {
    let data = Arc::new(RwLock::new(vec![1, 2, 3]));

    // Múltiples lectores concurrentes
    let r1 = data.read().unwrap();
    let r2 = data.read().unwrap();
    println!("{:?} {:?}", *r1, *r2);
    drop(r1);
    drop(r2);

    // Un escritor exclusivo
    let mut w = data.write().unwrap();
    w.push(4);
}
```

**En ztunnel**: `Mutex` y `RwLock` se usan para compartir estado entre threads del runtime async.

**Ejemplo** (`src/state.rs`):

```rust,ignore
pub struct ProxyState {
    workloads: Arc<RwLock<WorkloadStore>>,  // Lecturas frecuentes, escrituras raras
    // ...
}
```

**Fuentes**:

- [std::cell documentation](https://doc.rust-lang.org/std/cell/)
- [std::sync::Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html)

---

## 5. Smart Pointers

### 5.1 Box<T> (Heap Allocation)

`Box<T>` asigna `T` en el heap en lugar del stack.

**Cuándo usar**:

- Tipos de tamaño desconocido en compile-time
- Datos grandes que no quieres copiar
- Trait objects (`Box<dyn Trait>`)

```rust
fn main() {
    // Asignación en heap
    let b = Box::new(5);
    println!("b = {}", b);

    // Recursive types (necesitan indirección)
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }

    use List::{Cons, Nil};
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
}
```

**Comparación con C++**:

```cpp
// C++: unique_ptr (equivalente a Box)
auto b = std::make_unique<int>(5);
```

### 5.2 Rc<T> (Reference Counting, single-threaded)

`Rc<T>` permite **múltiples owners** mediante reference counting.

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(vec![1, 2, 3]);
    println!("Count after creating a: {}", Rc::strong_count(&a));  // 1

    let b = Rc::clone(&a);  // Incrementa counter, NO copia datos
    println!("Count after creating b: {}", Rc::strong_count(&a));  // 2

    {
        let c = Rc::clone(&a);
        println!("Count after creating c: {}", Rc::strong_count(&a));  // 3
    }  // c se dropea, counter decrementa

    println!("Count after c goes out of scope: {}", Rc::strong_count(&a));  // 2
}
```

**Restricciones**:

- **Solo inmutable** (usa `Rc<RefCell<T>>` para mutabilidad)
- **No thread-safe** (usa `Arc` para multi-threading)

**Comparación con C++**:

```cpp
// C++: shared_ptr
auto a = std::make_shared<std::vector<int>>({1, 2, 3});
auto b = a;  // Incrementa ref count
```

### 5.3 Arc<T> (Atomic Reference Counting, multi-threaded)

`Arc<T>` es la versión thread-safe de `Rc<T>`.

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

**En ztunnel**: `Arc` se usa EXTENSIVAMENTE para compartir estado inmutable entre async tasks.

**Ejemplo** (`src/state.rs`):

```rust,ignore
pub struct Upstream {
    pub workload: Arc<Workload>,  // Compartido entre conexiones
    // ...
}
```

**Fuente**: [std::sync::Arc documentation](https://doc.rust-lang.org/std/sync/struct.Arc.html)

### 5.4 Rc vs Arc vs Box

| Pointer  | Ownership  | Thread-safe | Mutabilidad               | Uso                              |
| -------- | ---------- | ----------- | ------------------------- | -------------------------------- |
| `Box<T>` | Único      | N/A         | Sí (con `mut`)            | Heap allocation simple           |
| `Rc<T>`  | Compartido | No          | No (usa `Rc<RefCell<T>>`) | DAGs, grafos single-threaded     |
| `Arc<T>` | Compartido | Sí          | No (usa `Arc<Mutex<T>>`)  | Estado compartido multi-threaded |

### 5.5 Weak<T> (Ciclos de Referencias)

`Weak<T>` es referencia sin ownership (no incrementa ref count).

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,  // No owner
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

**Sin `Weak`**: Ciclo de referencias → memory leak (ref count nunca llega a 0).

---

## Ejercicios Guiados

### Ejercicio 1: Implementar Cache con Interior Mutability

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

### Ejercicio 2: Compartir Estado entre Threads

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

### Ejercicio 3: Lifetime Complejo

```rust
struct Context<'a> {
    message: &'a str,
}

impl<'a> Context<'a> {
    fn new(message: &'a str) -> Self {
        Context { message }
    }

    fn get_message(&self) -> &str {  // Lifetime inferido: &'a str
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

## Desafío Final: Implementar Grafo Bidireccional con Rc/Weak

Implementa un grafo donde nodos tengan referencias a padres (weak) e hijos (strong).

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

## Errores Comunes

1. **Usar Rc en multi-threading** → No compila (`Rc<T>` no es `Send`)
   - Solución: Usa `Arc<T>`

2. **Ciclos de referencias con Rc** → Memory leak
   - Solución: Usa `Weak<T>` para romper ciclos

3. **Panic con RefCell en runtime**
   - Solución: Asegura que borrows no se solapen; usa `try_borrow()`

4. **Deadlock con Mutex**
   - Solución: Adquiere locks en orden consistente; usa timeout

---

## Autoevaluación

- [ ] Explicar diferencias entre ownership de Rust y RAII de C++
- [ ] Aplicar reglas de borrowing en casos complejos
- [ ] Anotar lifetimes correctamente, incluyendo structs
- [ ] Seleccionar Cell/RefCell/Mutex/RwLock apropiadamente
- [ ] Usar Box/Rc/Arc según el caso de uso
- [ ] Evitar ciclos de referencias con Weak

---

## Fuentes Citadas

1. **Rust Book - Ownership**. [doc.rust-lang.org/book/ch04-00-understanding-ownership.html](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
2. **RFC 2094 - NLL**. [rust-lang.github.io/rfcs/2094-nll.html](https://rust-lang.github.io/rfcs/2094-nll.html)
3. **Rust Reference - Lifetime Elision**. [doc.rust-lang.org/reference/lifetime-elision.html](https://doc.rust-lang.org/reference/lifetime-elision.html)
4. **Rust Nomicon - HRTB**. [doc.rust-lang.org/nomicon/hrtb.html](https://doc.rust-lang.org/nomicon/hrtb.html)
5. **std::cell Module**. [doc.rust-lang.org/std/cell/](https://doc.rust-lang.org/std/cell/)
6. **std::sync::Arc**. [doc.rust-lang.org/std/sync/struct.Arc.html](https://doc.rust-lang.org/std/sync/struct.Arc.html)
7. **ztunnel/src/state.rs**. [github.com/istio/ztunnel/blob/master/src/state.rs](https://github.com/istio/ztunnel/blob/master/src/state.rs)

---

[← Anterior: Rust Foundations](./01-rust-foundations.md) | [Volver al Roadmap](./00-roadmap.md) | [Siguiente: Async Rust →](./03-async-rust.md)
