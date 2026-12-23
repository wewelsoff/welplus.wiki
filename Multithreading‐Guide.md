# 🧵 Multithreading & Hardware Core Affinity Guide

One of **Wel+**'s flagship capabilities is deterministic thread execution pinned directly to specific CPU cores on Windows x86-64.

---

## 🛠️ Built-in Concurrency Intrinsics

| Function | Signature | Description |
| :--- | :--- | :--- |
| `cpu_cores()` | `() -> int` | Returns the total number of logical processor cores available to the OS |
| `clock_ms()` | `() -> int` | Returns a monotonic high-resolution timestamp in milliseconds |
| `run_on_core()` | `(core_id: int, fn_name: str) -> int` | Spawns a dedicated OS thread pinned to `core_id` and executes `fn_name` |

---

## ⚙️ How `run_on_core` Works Under the Hood

When `WelVM` (`runtime-cpp`) executes `SYS_RUN_ON_CORE`:
1. **Thread Creation:** A native OS thread is spawned with its own isolated `CallFrame` and register file, ensuring zero shared-register corruption.
2. **Affinity Bitmask:** The runtime computes the hardware core mask (`1ULL << core_id`) after validating `0 <= core_id < cpu_cores()`.
3. **Win32 API Binding:** The thread calls `SetThreadAffinityMask(GetCurrentThread(), mask)`, locking execution onto the requested logical processor and preventing OS scheduler migration across cores.

---

## 🚀 Benchmark Example (`examples/benchmark.wel`)

```rust
fn worker_task() -> int {
    let start: int = clock_ms();
    let i: int = 0;
    let sum: int = 0;

    while i < 500000 {
        sum = sum + (i * 3) % 7;
        i = i + 1;
    }

    let duration: int = clock_ms() - start;
    print("Core task finished! Checksum:");
    print(sum);
    print("Elapsed time (ms):");
    print(duration);
    return 0;
}

fn main() -> int {
    let cores: int = cpu_cores();
    print("Detected logical CPU cores:");
    print(cores);

    // Pin worker_task strictly to logical core #1
    run_on_core(1, "worker_task");
    return 0;
}
```
