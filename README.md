# H_Fast(n) — High-Performance 128-Bit Prime Generator & Prime Counter (v3.0)

**`H_Fast(n)`** is a standalone, zero-dependency C++17 computational number theory engine designed to compute the exact $n$-th prime number ($p_n$), generate contiguous ranges of primes, and evaluate the exact prime-counting function $\pi(x)$ at sublinear time complexity $\tilde{O}(n^{2/3})$ and **`primecount`-class memory complexity $O(x^{1/3}\log^2 x)$**.

All core arithmetic is strictly **integer-only** (`uint64_t` and `__int128`), completely eliminating IEEE-754 floating-point rounding errors and guaranteeing unconditional mathematical correctness independent of the Riemann Hypothesis.

---

## What's New in v3.0 (Deep `primecount`-Class Upgrade)

* **True $O(x^{1/3}\log^2 x)$ Memory Complexity (Eliminated $O(\sqrt{x})$ Tables):** `GourdonDRContext` now builds `base_primes` (`u32`) and the Wheel-30 `CompactPiTable` only up to $z = O(x^{1/3}\log^2 x)$ instead of $\sqrt{x}$. Core table RAM drops to **0.34 MB** at $n = 10^{12}$, **0.82 MB** at $n = 10^{13}$, **1.91 MB** at $n = 10^{14}$, and **\~48.3 MB** at $n = 10^{18}$ (20-digit primes—feasible even on an 8 GB laptop).
* **L1-Resident Segmented `C2_high` (9 KB Working Set):** Single-prime leaves with $u \in (z, \sqrt{x}]$ are evaluated in parallel 215,040-integer segments inside L1d cache using branchless 4-instruction lookups, simultaneously determining exact $b_{\max} = \pi(\sqrt{x})$.
* **8-Tier Pre-Filtered `lpf` Table in `D_hard`:** Squarefree leaves are partitioned by `lpf` into 8 contiguous tiers (`{53, 97, 173, 313, 541, 941, 1583, ∞}`), skipping lower tiers in $O(1)$ and scanning higher tiers at a 100% hit rate with zero `lpf` branch mispredictions.
* **Dual-Range `P2` with Bucket Sieving:** Primes $> 8,192$ are placed directly into future segment buckets rather than checked per segment, while dual-range primes in $(y, \sqrt{x}]$ are generated on-the-fly in parallel chunks (zero $\sqrt{x}$ array required).
* **Low-RAM Streaming Local Sieve (`wheel210_sieve_segment_full`):** Generates primes in $(z, \sqrt{U}]$ on-the-fly in parallel L2 chunks for exact local sieving in `H_Fast(n)` and `run_prime_range`.
* **Built on v2.0 Foundations:** Retains the pure-integer inverse Riemann $R^{-1}(n)$ estimator (3×–33.8× sharper than $\text{Li}^{-1}(n)$), Wheel-30 `CompactPiTable`, parallel `mu_y` + `u16 lpf`, AVX2 SIMD presieving & vectorized `POPCNT`, and lock-free OpenMP multi-threading.

---

## Key Features

* **Production Engine (`h_fast_pro.cpp`, v3.0):** Combines a 128-bit integer core, fully segmented Deleglise–Rivat / Xavier Gourdon prime-counting architecture, Wheel-210 bit-packed sieving (eliminating $77.14\%$ of integers upfront), `Wheel Step Table` (zero-division inner loops), L1-resident `LinearPopcntSieve`, AVX2 SIMD acceleration, and OpenMP multi-threading.
* **Interactive Menu & Full CLI:** Supports both an interactive 9-option menu for everyday use and scriptable command-line arguments (including scientific/power notation such as `10^13`, `1e12`, or `1_000_000`).
* **Smart File Export & Lossless Binary Archiving:** Ranges exceeding 100 primes are automatically saved to `.csv`, `.txt`, or the custom **`HFPR v1`** binary format (Half-Gap ULEB128 encoding with 64-bit `FNV-1a` integrity checksum, achieving **\~1.00 byte/prime**).
* **Rigorously Verified (Path 8 v3.0 Stress Suite):** Validated with **108/108 passing tests** across Release AVX2+OpenMP, Portable Scalar (`-mno-avx2`), and AddressSanitizer + UndefinedBehaviorSanitizer (`ASan/UBSan`), including direct verification up to $p_{10^{14}} = 3,475,385,758,524,527$ (4.358 s) and $\pi(10^{14}) = 3,204,941,750,802$.

---

## Repository Structure

All files from the release package (`H_Fast_v3_0_Final.zip`) are organized as follows:

| Path | Contents | Purpose |
| :--- | :--- | :--- |
| `00_User_Guide.docx` | Full Package User Guide (v3.0) | Detailed documentation, build matrix, and v3.0 architectural notes. |
| `01_Code/h_fast_pro.cpp` | **Final Production Engine (v3.0)** | **Main standalone C++17 source file.** This is the only file needed for normal use. |
| `01_Code/h_fast_stress_suite.cpp` | Stress & Boundary Verification Suite | 6-category automated/interactive test suite (38 tests) targeting `h_fast_pro.cpp` (v3.0). |
| `02_Reports/01_v3_Report.docx` | v3.0 Verification & Benchmark Report | Build/sanitizer matrix, v1.1 vs. v2.0 vs. v3.0 RAM & speed tables, and all 38 stress test results. |
| `03_Charts/` | `Fig1_v3_Memory_and_Speed.png`, `Fig2_v3_Scaling_and_Stress.png` | Publication-grade 300 DPI analytical charts. |
| `04_Data/` | `bench_v3_10e8_10e13.csv`, `stress_v3_*.csv` | Raw benchmark and verification CSV datasets. |

---

## Installation & Compilation Guide

### Windows (64-bit) — Step-by-Step

Because `h_fast_pro.cpp` uses native 128-bit integer arithmetic (`__int128`), it requires a **64-bit GCC (MinGW-w64)** compiler. *(Microsoft Visual Studio / MSVC does not natively support `__int128`.)*

#### Step 1: Install 64-bit GCC (Choose Option A or Option B)

* **Option A — WinLibs (Recommended & Easiest):**

  1. Download the latest **Win64 (UCRT runtime)** archive from [winlibs.com](https://winlibs.com/).
  2. Extract the archive to a simple path such as `C:\mingw64`.
  3. Add `C:\mingw64\bin` to your Windows **System PATH** environment variable.
  4. Open a new Command Prompt or PowerShell window and verify installation with `g++ --version`.

* **Option B — MSYS2:**

  1. Install [MSYS2](https://www.msys2.org/).
  2. Open the **MSYS2 UCRT64** terminal and run:

     ```bash
     pacman -S mingw-w64-ucrt-x86_64-gcc
     ```

#### Step 2: Compile `h_fast_pro.cpp`

Navigate to the `01_Code` directory in your terminal and run one of the following commands:

* **Maximum Performance (Native AVX2 + OpenMP):**

  ```bash
  g++ -O3 -march=native -fopenmp -std=c++17 h_fast_pro.cpp -o h_fast_pro.exe
  ```

* **Portable Build (Static, No External DLLs, Runs on Older CPUs):**

  ```bash
  g++ -O3 -fopenmp -static -std=c++17 h_fast_pro.cpp -o h_fast_pro.exe
  ```

#### Step 3: Run

```bash
.\h_fast_pro.exe
```

### Linux & macOS

```bash
# Linux (GCC)
g++ -O3 -march=native -fopenmp -std=c++17 01_Code/h_fast_pro.cpp -o h_fast_pro
./h_fast_pro

# Portable Scalar Build (No AVX2, No OpenMP)
g++ -O3 -mno-avx2 -std=c++17 01_Code/h_fast_pro.cpp -o h_fast_pro_scalar
```

---

## Usage Guide

### 1. Interactive Mode (Default)

Running `./h_fast_pro` (or `.\h_fast_pro.exe` on Windows) without arguments launches an interactive 9-option menu:

| Option | Action |
| :--- | :--- |
| `[1]` | Compute a single $n$-th prime $p_n$ (supports `10^14`, `1e12`, `1_000_000`) |
| `[2]` | Generate a range of primes `[start, end]` (auto-saves to `.csv`, `.txt`, or `.bin` if $> 100$ primes) |
| `[3]` | Compute the exact prime-counting function $\pi(x)$ |
| `[4]` | Inspect or decode a compressed `.bin` (`HFPR v1`) prime archive to `.csv`/`.txt` |
| `[5]` | Run the multi-threaded comparative benchmark suite |
| `[6]` | Run the built-in self-verification test suite |
| `[7]` | Toggle detailed per-stage timing & compact table RAM breakdown (`--breakdown`) |
| `[8]` | Configure active OpenMP thread count |
| `[9]` | Display hardware cache (L1d/L2), SIMD (AVX2), memory layout, and presieve configuration |

### 2. Command-Line Interface (CLI) Examples

```bash
# Compute single n-th primes (including 16-digit p_{10^14})
./h_fast_pro 10^12 10^14

# Compute exact pi(x) with stage timing & O(x^{1/3} log^2 x) memory breakdown
./h_fast_pro --breakdown --pi 10^14

# Generate 100,000 primes into a lossless compressed binary archive (~100 KB)
./h_fast_pro --range 1 100000 --format bin --out primes_100k.bin

# Inspect and verify checksum of a binary archive
./h_fast_pro --inspect primes_100k.bin

# Decode a binary archive to CSV
./h_fast_pro --decode primes_100k.bin primes_100k.csv

# Run multi-thread scaling benchmark (1, 2, 4 threads) and export CSV
./h_fast_pro --bench --bench-threads 1,2,4 --bench-csv results.csv

# Run built-in verification suite
./h_fast_pro --test
```

---

## Performance & Memory Comparison (v1.1 vs. v2.0 vs. v3.0)

By eliminating $O(\sqrt{x})$ lookup tables in favor of a fully segmented $O(x^{1/3}\log^2 x)$ architecture, **v3.0** achieves up to **>780× lower core table RAM** than v1.1—enabling 20-digit prime computations ($n = 10^{18}$) on an **8 GB** consumer laptop.

| Input $n$ | Digits in $p_n$ | Exact / Approx. $p_n$ | v1.1 RAM ($O(\sqrt{x})$) | v2.0 RAM ($O(\sqrt{x})$) | **v3.0 RAM ($O(x^{1/3}\log^2 x)$)** | **v3.0 Time (4 Threads)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $10^{11}$ | 13 | `2,760,727,302,517` | \~7.6 MB | 0.61 MB | **\~0.14 MB** | **38.26 ms** (3.36× speedup) |
| $10^{12}$ | 14 | `29,996,224,275,833` | \~25.6 MB | 1.85 MB | **0.34 MB** | **174.60 ms** (2.53× speedup) |
| $10^{13}$ | 15 | `323,780,508,946,331` | \~83.1 MB | 5.72 MB | **0.82 MB** (0.15 + 0.67 MB) | **968.66 ms** (0.97 s) |
| $10^{14}$ | 16 | `3,475,385,758,524,527` | \~275 MB | \~18.2 MB | **1.91 MB** (0.37 + 1.54 MB) | **4.358 s** (verified) |
| $10^{15}$ | 17 | $\approx 3.71 \times 10^{16}$ | \~900 MB | \~56 MB | **\~4.4 MB** | \~20 – 30 s (est.) |
| $10^{16}$ | 18 | $\approx 3.95 \times 10^{17}$ | \~3.0 GB | \~175 MB | **\~10.2 MB** | \~1.5 – 3 min (est.) |
| $10^{17}$ | 19 | $\approx 4.18 \times 10^{18}$ | \~10.5 GB | \~544 MB | **\~22.5 MB** | \~7 – 15 min (est.) |
| $10^{18}$ | 20 | $\approx 4.42 \times 10^{19}$ | \~38.0 GB | \~1.85 GB | **\~48.3 MB** | Feasible on 8 GB RAM |

---

## Verification & Stability (v3.0)

`h_fast_pro.cpp` (v3.0) has been verified using `h_fast_stress_suite.cpp` across three independent build configurations (**108/108 passing tests**), including dedicated v3.0 invariants **`INV-MEM-6`** (confirming `pi_limit < isqrt(x)` and bit-exact `wheel210_sieve_segment_full` parity at $10^{12}$) and **`INV-BKT-7`** (verifying `C2_high`, 8-tier `D_hard`, and bucketed `P2` invariance across 4 $(y, z) \ll \sqrt{x}$ pairs at $10^{11}$):

| Build Configuration | Suite Mode | Result | Notes |
| :--- | :--- | :--- | :--- |
| **Release AVX2 + OpenMP (4T)** | Full (`--all`, up to $n=10^{13}, \pi(10^{14})$) | **38 / 38 PASS** | Zero warnings (`-Wall -Wextra -Wpedantic`), 3.005 s |
| **Portable Scalar (`-mno-avx2`)** | Fast (`--fast`, up to $n=10^{11}, \pi(10^{13})$) | **35 / 35 PASS** | Bit-exact match with AVX2 build, 1.592 s |
| **ASan + UBSan (`-fsanitize=address,undefined`)** | Fast (`--fast`, 2T) | **35 / 35 PASS** | Zero memory errors, zero UB, 3.494 s |

### Runtime Error Handling

The engine handles invalid user inputs (negative numbers, zero, non-numeric strings, reversed ranges) gracefully without crashing. The only external runtime errors that can occur are system out-of-memory (`std::bad_alloc`) at extreme scales beyond available RAM, or disk write/permission errors when exporting large range files.

---

## Frequently Asked Questions (FAQ)

**Q: Which file should I compile and run?**\
A: Only `01_Code/h_fast_pro.cpp`. It is completely self-contained and includes all v3.0 $O(x^{1/3}\log^2 x)$ memory and speed upgrades.

**Q: Why can't I compile this with Visual Studio (MSVC)?**\
A: MSVC does not support the `__int128` / `unsigned __int128` types used for overflow-free 128-bit arithmetic. Use 64-bit GCC via **WinLibs** or **MSYS2** on Windows.

**Q: What happens if I request a very large range of primes?**\
A: Any range containing more than 100 primes is automatically written to a file (`.csv`, `.txt`, or `.bin`) to avoid flooding the terminal, while displaying a summary and the first/last 5 primes on screen.

**Q: Does `H_Fast(n)` depend on the Riemann Hypothesis?**\
A: No. While v3.0 uses the pure-integer inverse Riemann function $R^{-1}(n)$ as an ultra-sharp initial estimate, it always computes exact $\pi(x_0)$ and uses an unconditional safety bracket (`T(507)`) with exact streaming local Wheel-210 sieving to guarantee the exact $n$-th prime.