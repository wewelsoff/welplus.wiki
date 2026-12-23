# 🏗️ Wel+ Compilation Pipeline Architecture

Every `.wel` source file passes through four distinct stages orchestrated by the `welc.py` CLI driver:

```text
  [ source.wel ]
        │
        ▼  (1) Frontend: Lexing, AST, Type Checking, IR Gen
┌───────────────────┐
│ 🦀 compiler-rust  │  ──▶ Emits 3-Address Register Code (WelIR)
└───────────────────┘
        │
        ▼  [ output.welir ]
┌───────────────────┐
│ ☕ inspector-java │  ──▶ Label Validation, Register Liveness & CFG
└───────────────────┘
        │
        ▼  (Verified IR)
┌───────────────────┐
│ ⚙️ runtime-cpp    │  ──▶ WelVM Register Machine + Win32 Threads
└───────────────────┘
        │
        ▼
  [ Program Output ]
```

---

## 1. 🦀 Compiler Frontend (`compiler-rust`)
Built from scratch in **Rust** with zero external parser-generator dependencies:
* **Lexer (`lexer.rs`):** Tokenizes UTF-8 source streams while tracking line and column spans for precise diagnostics.
* **Parser (`parser.rs`, `ast.rs`):** A hand-written *Recursive Descent Parser* building a strongly typed Abstract Syntax Tree (AST).
* **Semantic Analyzer (`typechecker.rs`):** Enforces strict static type rules across variable bindings, function signatures, expressions, and custom `struct` fields before code generation.
* **IR Code Generator (`codegen.rs`):** Lowers the validated AST into linear three-address **WelIR** instructions using an unbounded pool of virtual registers (`%t0`, `%t1`, `%t2`...).

---

## 2. ☕ Static Verifier & CFG Analyzer (`inspector-java`)
Implemented in **Java** (`Main.java`), acting as an independent bytecode/IR auditor before execution:
* **Jump Target Verification:** Ensures every `JMP` and `JMP_IF_FALSE` instruction points to a valid label within the enclosing function.
* **Data-Flow & Register Checks:** Tracks virtual register (`%tN`) definitions and local variable initialization to prevent uninitialized reads.
* **Control Flow Graph (CFG):** Partitions linear IR instructions into **Basic Blocks**, mapping entry, branching, and exit edges.

---

## 3. ⚙️ Native Virtual Machine (`runtime-cpp`)
Implemented in **C++17** (`main.cpp`), **WelVM** is a high-performance register-based virtual machine:
* Operates directly on indexed virtual registers and isolated `CallFrame` contexts, avoiding stack-push/pop overhead in tight compute loops.
* Exposes native OS concurrency and timing intrinsics (`cpu_cores`, `clock_ms`, `run_on_core`) directly via the **Win32 API**.

---

## 4. 🐍 Unified CLI Driver (`welc.py`)
A lightweight **Python** orchestrator (`python welc.py <file.wel>`) that chains all three stages together, manages `.welir` artifacts, and halts immediately if any stage reports an error.
