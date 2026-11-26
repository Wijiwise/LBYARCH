# x86-to-C interface programming project (S30G)

## Group 3 members

* Carlos, Luis Guiller Alberto
* Esparas, Jayhan Charlizze

## How to Compile and Run

### Prerequisites
* **OS:** Windows (64-bit / x86-64)
* **Assembler:** [NASM](https://www.nasm.us/)
* **C Compiler:** [MinGW-w64 (gcc)](https://www.mingw-w64.org/)

### Build & Execute (Command Prompt / PowerShell)

1. **Assemble the x86-64 source file into a Windows 64-bit object file:**
   ```bash
   nasm -f win64 imgCvtGrayDoubleToInt.asm -o imgCvtGrayDoubleToInt.obj
   ```

2. **Compile the C driver and link it with the assembly object file:**
   ```bash
   gcc -O2 main.c imgCvtGrayDoubleToInt.obj -o grayscale.exe
   ```

3. **Run the executable:**
   ```bash
   grayscale
   ```

### Usage Walkthrough
1. Enter the image dimensions (`height` and `width`, e.g., `3 4`).
2. Select the input mode:
   * `1` — Manually enter `height * width` double-precision pixel values.
   * `2` — Automatically generate random pixel values.
3. After displaying the converted integer matrix, single-run execution time, and correctness result, the program automatically runs the required 30-iteration benchmarks for $10 \times 10$, $100 \times 100$, and $1000 \times 1000$ images.

## Execution Time & Performance Analysis

### Execution Time (asm function only)

| Image Dimensions ($H \times W$) | Total Pixels | Number of Runs | Average Execution Time (ms) | Correctness Check |
| :------------------------------ | :----------: | :------------: | :-------------------------: | :---------------: |
| $10 \times 10$                  |    $100$     |      $30$      |        0.000073 ms          |       PASS        |
| $100 \times 100$                |   $10,000$   |      $30$      |        0.006520 ms          |       PASS        |
| $1000 \times 1000$              | $1,000,000$  |      $30$      |        0.771430 ms          |       PASS        |

### Short Performance Analysis
* **Scaling:** From the table we can see that the pixel count grows 100x per step while the average time shows an O(n) Linear Time complexity with respect to the total pixel count. The average execution time can tell us that the CPU spends about '0.73 ns/pixel' , '0.652 ns/pixel' and '0.771 ns/pixel', which is roughly 2-3 CPU cycles per pixel at 3GHz.
* **SIMD and memory behavior:** Instead of using packed vector instructions, the routine is using **scalar SIMD** (`XMM0`-`XMM2` with `movsd`, `mulsd`, `addsd`, `cvttsd2si`) to process input one pixel at a time sequentially. Memory is accessed linearly making CPU prefetching efficient. Inputs from 10x10 input (800 B) and 100x100 input (~78 KiB) fit comfortably in L1/L2 cache while 1000x1000 input (~7.6 MiB) spills into slower L3 cache and RAM.
* **Loop overhead and timing:** With only 100 pixels, the 10x10 case is dominated by setup (`imul`, `movsxd`, loading `scale` and `round` once), call/loop overhead, and timer granularity; `QueryPerformanceCounter` commonly has a ~100 ns tick on Windows, so the reported 0.000073 ms average is below one tick and should be read as noisy. At 1000x1000 the loop body dominates, per-pixel time stabilizes near 0.77 ns, and the 30-run average is reliable. A packed/unrolled version could raise large-image throughput, but scalar SIMD was intentionally required.

## Program Output & Correctness Check Screenshot

<img width="1522" height="746" alt="image" src="https://github.com/user-attachments/assets/4daa3f74-519b-46e4-bbb8-ffdc994ee533" />

## Demo Video (5–10 Minutes)

> Contents to cover: C and x86-64 source code walkthrough, compilation process, and live execution with correctness checks.

`[Insert Google Drive / YouTube / OneDrive link here — ensure sharing permissions are set to public/anyone with the link]`
