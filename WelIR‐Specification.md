# 🔧 WelIR Intermediate Representation Specification

**WelIR** (`.welir`) is a human-readable, three-address, register-based intermediate representation emitted by `compiler-rust`, verified by `inspector-java`, and executed by `runtime-cpp`.

---

## 🧠 Register & Memory Model

* **Virtual Registers (`%t0`, `%t1`, ...):** An unbounded set of SSA-like temporary registers allocated per function frame.
* **Named Locals:** Local variables declared via `let` are stored in frame-scoped symbol slots and accessed via `STORE_VAR` and `LOAD_VAR`.
* **Labels (`L0`, `L1`, ...):** Basic block markers used as targets for conditional and unconditional jumps.

---

## 📖 Instruction Set Catalog

### 1. Constants, Variables & Structs

| Opcode | Syntax | Semantics |
| :--- | :--- | :--- |
| `LOAD_CONST` | `LOAD_CONST %t0, <val>` | Loads an `int`, `float`, `str`, or `bool` literal into `%t0` |
| `STORE_VAR` | `STORE_VAR <name>, %t0` | Stores the value of `%t0` into local variable `<name>` |
| `LOAD_VAR` | `LOAD_VAR %t0, <name>` | Loads local variable `<name>` into `%t0` |
| `STRUCT_NEW` | `STRUCT_NEW %t0, <Type>` | Allocates a new struct instance in `%t0` |
| `STRUCT_SET` | `STRUCT_SET %t0, <field>, %t1` | Sets `<field>` on struct `%t0` to `%t1` |
| `STRUCT_GET` | `STRUCT_GET %t2, %t0, <field>` | Reads `<field>` from struct `%t0` into `%t2` |

### 2. Arithmetic & Comparisons

| Opcode | Syntax | Semantics |
| :--- | :--- | :--- |
| `ADD` / `SUB` | `ADD %t2, %t0, %t1` | `%t2 = %t0 + %t1` (or `-`) |
| `MUL` / `DIV` / `MOD` | `MUL %t2, %t0, %t1` | `%t2 = %t0 * %t1` (or `/`, `%`) |
| `CMP_EQ` / `CMP_NE` | `CMP_EQ %t2, %t0, %t1` | Boolean equality / inequality check |
| `CMP_LT` / `CMP_GT` | `CMP_LT %t2, %t0, %t1` | Less-than / greater-than comparison |
| `CMP_LE` / `CMP_GE` | `CMP_LE %t2, %t0, %t1` | Less-or-equal / greater-or-equal comparison |

### 3. Control Flow & Functions

| Opcode | Syntax | Semantics |
| :--- | :--- | :--- |
| `LABEL` | `LABEL L0` | Defines a jump target label `L0` |
| `JMP` | `JMP L0` | Unconditional jump to `L0` |
| `JMP_IF_FALSE` | `JMP_IF_FALSE %t0, L0` | Jumps to `L0` if `%t0` evaluates to `false` |
| `CALL` | `CALL %t0, <fn>, <args...>` | Invokes function `<fn>` and stores return value in `%t0` |
| `RET` | `RET %t0` | Returns `%t0` from the current function frame |

### 4. System Intrinsics

| Opcode | Syntax | Semantics |
| :--- | :--- | :--- |
| `SYS_PRINT` | `SYS_PRINT %t0` | Prints `%t0` to `stdout` |
| `SYS_CPU_CORES` | `SYS_CPU_CORES %t0` | Stores logical CPU core count into `%t0` |
| `SYS_CLOCK_MS` | `SYS_CLOCK_MS %t0` | Stores monotonic timestamp (ms) into `%t0` |
| `SYS_RUN_ON_CORE` | `SYS_RUN_ON_CORE %t0, %t1` | Spawns OS thread pinned to core `%t0` running function `%t1` |

---

## ☕ Verification Rules (`inspector-java`)
Before `runtime-cpp` executes a `.welir` file, `inspector-java` enforces:
1. Every `JMP` and `JMP_IF_FALSE` label exists inside the same function scope.
2. No virtual register `%tN` is read before being defined.
3. Basic blocks are cleanly partitioned into a valid Control Flow Graph (CFG).
