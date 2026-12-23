# 📝 Wel+ Syntax & Type System Reference

**Wel+** features a clean, static, and explicit syntax inspired by modern systems languages. Every variable, function parameter, return value, and struct field has a strictly checked type.

---

## 📦 Primitive & Composite Types

| Type | Internal Representation | Description |
| :--- | :--- | :--- |
| `int` | 64-bit signed integer (`int64_t`) | Integer arithmetic, loop counters, CPU core IDs |
| `float` | 64-bit IEEE 754 (`double`) | Double-precision floating-point math |
| `str` | UTF-8 string (`std::string`) | Text literals and function names for concurrency |
| `bool` | Boolean (`true` / `false`) | Conditional branching (`if`) and loop predicates (`while`) |
| `struct` | Composite record type | User-defined data structures with typed fields |

---

## 🔤 Variables & Functions

Variables are declared with `let` and explicit type annotations. Functions use the `fn` keyword with `->` indicating the return type.

```rust
fn add(a: int, b: int) -> int {
    return a + b;
}

fn main() -> int {
    let x: int = 10;
    let y: int = 32;
    let result: int = add(x, y);
    print(result); // 42
    return 0;
}
```

---

## 🔀 Control Flow (`if / else` & `while`)

```rust
fn main() -> int {
    let counter: int = 0;

    while counter < 5 {
        if counter % 2 == 0 {
            print("Even step");
        } else {
            print("Odd step");
        }
        counter = counter + 1;
    }

    return 0;
}
```

---

## 🧩 Custom Structures (`struct`)

Structures group related fields together and are accessed via dot notation (`.`):

```rust
struct Player {
    id: int,
    score: float,
    active: bool
}

fn main() -> int {
    let p: Player = Player {
        id: 1,
        score: 99.5,
        active: true
    };

    if p.active {
        print(p.score);
    }
    return 0;
}
```
