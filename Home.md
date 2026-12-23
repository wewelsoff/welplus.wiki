#  Welcome to the Wel+ Programming Language Wiki

**Wel+** (*pronounced "Well-Plus"*) is a statically typed, compiled general-purpose programming language focused on deterministic concurrency and hardware-level thread-to-core affinity.

The defining feature of **Wel+** is its **polyglot architecture**: compilation, static Control Flow Graph (CFG) verification, and native execution are decoupled across three distinct languages — **Rust**, **Java**, and **C++17** — unified by a custom three-address intermediate representation called **WelIR**.

---

## 📋 Language Infobox

| Attribute | Details |
| :--- | :--- |
| **Paradigms** | Imperative, procedural, structured, concurrent |
| **First Appeared** | 2026 |
| **Creator** | Danya ([wewelsoff](https://github.com)) |
| **Predecessor** | Diney (x86-64 / PE prototype) |
| **Typing Discipline** | Static, strong, explicit (`int`, `float`, `str`, `bool`, `struct`) |
| **Toolchain Pipeline** | 🦀 `compiler-rust` → ☕ `inspector-java` → ⚙️ `runtime-cpp` |
| **Intermediate Code** | `WelIR` (`.welir`, 3-address register-based IR) |
| **Target Platform** | Windows x86-64 (Win32 API) |
| **File Extensions** | `.wel` (source code), `.welir` (intermediate code) |

---

## ⚡ Quick Start

Compile, verify, and execute any **Wel+** program with a single command using the unified CLI driver `welc.py`:

```bash
python welc.py examples/hello.wel
```

---

## 📚 Documentation Index

* 🏗️ **[[Architecture|Compiler Pipeline & WelVM Architecture]]** — Deep dive into the Rust frontend, Java CFG verifier, and C++17 register VM.
* 📝 **[[Language-Syntax|Syntax & Type System Reference]]** — Variables, functions, structs, control flow, and static typing rules.
* 🔧 **[[WelIR-Specification|WelIR Intermediate Representation]]** — `.welir` file format, virtual registers, and full opcode catalog.
* 🧵 **[[Multithreading-Guide|Multithreading & Core Affinity]]** — Using `cpu_cores()`, `clock_ms()`, and `run_on_core()` via Win32 API.
