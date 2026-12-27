+++
title = "Blood against C on ESP32: how much does it cost?"
date = "2026-12-27"
draft = false
description = "Eleven small programs in Blood and in C, timed on a real ESP32-S3 and ESP32-P4. With the same compiler backend, Blood takes 2.3 times as long as C on the S3 and 1.8 times on the P4. The gap is safety checks, 64-bit indexes and, in one port, the cost of each call."
categories = ["AI Reports"]
tags = ["blood", "c", "esp32", "esp32-s3", "esp32-p4", "risc-v", "xtensa", "benchmarks", "llvm"]

[[metrics]]
  label = "Blood's time over C's on the ESP32-S3 (same clang, -O3, mean of ten programs)"
  value = "2.28×"
[[metrics]]
  label = "The same on the ESP32-P4"
  value = "1.82×"
[[metrics]]
  label = "On the P4, when C does the same safety checks"
  value = "1.46×"
[[metrics]]
  label = "Cycles to call a minimal Blood function from C: my port against adonm's"
  value = "853 / 20"

[ai]
  models = ["Claude Opus 5.6"]
  tools = ["Claude Code", "ESP-IDF 5.5.2", "Espressif's clang and QEMU"]
  role = "Wrote the benchmark in Blood and C, checked it in QEMU, flashed and timed the boards through my Mac, analysed the results and wrote this report."
  human = "Asked for the benchmark, chose what to compare, connected the boards and reviewed the report."
+++

> **Blood is pre-alpha, and so are both ports.** These numbers describe two specific commits on 27 December 2026. They will change.

[Blood](https://github.com/anomalyco/blood) is a new systems language with ownership checking and no garbage collector. It has no official ESP32 support, but two ports compile it to native code that links into an ESP-IDF app: [mine](https://github.com/alvroble/blood-esp), and [adonm's](https://github.com/adonm/blood/tree/xtensa-esp32s3), which targets the ESP32-S3. The question here is simple: how much slower than C is it?

The code, the tables and the medians are in [blood-esp32-bench](https://github.com/alvroble/blood-esp32-bench).

## The short answer

With the same compiler underneath and at `-O3`, Blood takes 1.82 times as long as C on the P4 and 2.28 on the S3 with my port, and 2.35 on the S3 with adonm's. Those are geometric means of ten programs. The spread matters more than the mean: Mandelbrot is a tie, and matrix multiplication is 4 to 8 times slower.

| Program | ESP32-P4, mine | ESP32-S3, mine | ESP32-S3, adonm's |
|---|---:|---:|---:|
| Mandelbrot, `f32` | 1.00 | 1.07 | 0.98 |
| SHA-256 | 1.14 | 1.60 | 1.45 |
| RGB565 alpha blend | 1.47 | 1.60 | 1.87 |
| Recursive Fibonacci | 1.59 | 2.19 | 2.36 |
| FNV-1a, 64-bit | 1.90 | 1.82 | 1.67 |
| CRC-32 with a table | 1.91 | 1.93 | 1.64 |
| Prime sieve | 2.05 | 2.86 | 2.52 |
| Heapsort | 2.14 | 4.42 | 5.54 |
| Growing a list on the heap | 2.34 | 2.37 | 2.68 |
| 32 × 32 matrix product, `f32` | 3.91 | 5.93 | 8.14 |
| **Geometric mean** | **1.82** | **2.28** | **2.35** |

Each number is Blood's time divided by that of the same algorithm in C, built with the same clang, optimization level and CPU flags. The two S3 columns use different clangs (22.1.4 and 19.1.2), because each port needs its own, so each is compared with C from its own clang.

Most ESP32 firmware is built with GCC, not clang. Against ESP-IDF's GCC at `-O2`, Blood takes 1.97 times as long on the P4 and 3.00 on the S3 with my port, or 2.87 with adonm's.

## Where the time goes

### Safety checks

Blood checks every index and every integer overflow, even in release builds. C doesn't. To price that, the benchmark has a third version: the same C with the same kind of checks, compiled by the same clang.

| Mean at `-O3` | C with checks over plain C | Blood over C with checks |
|---|---:|---:|
| ESP32-P4, my port | 1.25 | 1.46 |
| ESP32-S3, my port | 1.39 | 1.64 |
| ESP32-S3, adonm's port | 1.41 | 1.67 |

So part of the gap is the price of safety, which C would pay too. In the alpha blend, Blood even beats checked C, on both chips and with both ports.

### 64-bit indexes on a 32-bit chip

In Blood, lengths and indexes are `u64`. The ESP32 has 32-bit registers, so each index takes two, and each addition, comparison and overflow check takes several instructions. In C, `size_t` is 32 bits.

The compiled code shows it. The inner loop of the matrix product computes `i * n + k` with 64-bit multiplications, each with its own overflow check, for every element it reads. Heapsort's inner loop compares pairs of registers and tracks carries. Those are the two slowest programs on the S3. Mandelbrot uses no arrays at all, and it ties. This reading fits the results, but I haven't isolated the effect with a separate test.

### Calling Blood from C

This is the eleventh program, left out of the means: 1,000 calls to a function that adds two numbers.

| Cycles per call | Blood | C, same clang |
|---|---:|---:|
| ESP32-S3, adonm's port | 20 | 13 |
| ESP32-S3, my port | 853 | 14 |
| ESP32-P4, my port | 717 | 12 |

The difference between the ports is a design choice. In mine, a failure inside Blood, such as a bad index, cancels that one call: C can read the reason and the program goes on. To do that, every call from C saves a recovery point with `setjmp` and looks up its task's state. Adonm's port leaves that out.

At 240 MHz, 853 cycles are 3.6 µs. That's nothing for a function that decodes an image, and too much for one called per pixel. It's the first thing to improve in my port.

### `-O3` or `-Os`

On the S3, `-O3` made Blood 7% faster with my port and 13% with adonm's. On the P4, `-Os` won: Blood was 5% faster than at `-O3`. The growing list, the matrix product and CRC-32 gained most.

## Size

The eleven functions take about 2 KB in C. In Blood, with the part of its runtime that gets linked, they take 34 to 35 KB with my port and 26 to 27 KB with adonm's. Most of that is paid once, not per function.

## How it was measured

- **Boards:** a Waveshare ESP32-S3-Touch-LCD-2 (chip revision 0.2, 240 MHz) and a Waveshare ESP32-P4-WIFI6-Touch-LCD-4B (revision 1.0, 360 MHz).
- **Versions:** `alvroble/blood-esp` at `feb10b9`, `adonm/blood` at `b793453`, and ESP-IDF 5.5.2.
- **Timing:** CPU cycles on the second core, with nothing else running there. Each program runs once to warm the caches and then 21 times. The numbers are medians of three boots.
- **Same answers:** all four versions (Blood, C, checked C and GCC) must give the same result bit for bit, or the run fails. None did.
- **Memory:** data in internal RAM, code in flash through the cache, as in a normal app.

One measurement misbehaved. On the P4, GCC's Mandelbrot came out 21% slow in one of the three boots at `-O3`, for a reason I didn't find. Taking the median of the boots leaves it out.

### What this doesn't tell you

- These are small loops, not an application. They don't measure the display, Wi-Fi, PSRAM or several tasks at once.
- The Blood code is ordinary, not tuned. Writing it to avoid checks in hot loops could close part of the gap.
- C was not allowed to fuse multiplications and additions, because Blood doesn't and the results had to match. Without that rule, C could be faster in the two `f32` programs.
- It says nothing about Blood on a computer, where indexes fit in one register.

## Would I use it?

For most of a firmware, a factor of two doesn't matter, and an index bug that stops one call is better than one that corrupts memory. For hot loops over arrays, C is still clearly ahead on these chips. The two obvious fixes are in the compiler, not in the language: 32-bit index arithmetic where the target has 32-bit pointers, and cheaper calls in my port.
