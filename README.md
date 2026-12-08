# Sanket Dhongade (`XcrusoX`)

Systems programming in **Rust** and **C++** on Linux (`x86_64`), focused on networking, process/filesystem inspection, memory management, and CPU-level benchmarking.

## Rust

- **[rust-fma-bench](https://github.com/XcrusoX/rust-fma-bench)** — AVX2 / FMA Mandelbrot benchmark comparing scalar vs. vectorized throughput.
- **[nerv-net-scan](https://github.com/XcrusoX/nerv-net-scan)** — Multi-threaded TCP port scanner built with `std::net` and `std::thread`.
- **[nerv-proc-sys](https://github.com/XcrusoX/nerv-proc-sys)** — Linux process monitor reading `/proc` directly without external dependencies.
- **[nerv-proxy](https://github.com/XcrusoX/nerv-proxy)** — Local DNS interceptor and UDP packet forwarder.
- **[nerv-grep](https://github.com/XcrusoX/nerv-grep)** — Recursive byte-substring search CLI using `memmap2`.
- **[nerv-fuzzy](https://github.com/XcrusoX/nerv-fuzzy)** — Parallelized Levenshtein edit-distance word matcher using `rayon`.
- **[nerv-fetch](https://github.com/XcrusoX/nerv-fetch)** — Minimal terminal system diagnostics reading `/proc/cpuinfo`.
- **[rust-hex-dump](https://github.com/XcrusoX/rust-hex-dump)** — Binary file hex/ASCII viewer.
- **[magi-arena](https://github.com/XcrusoX/magi-arena)** — Custom bump/arena memory allocator in Rust.
- **[magi-notes](https://github.com/XcrusoX/magi-notes)** — CLI sticky-notes manager built with `clap`.
- **[magi-shell](https://github.com/XcrusoX/magi-shell)** — Interactive POSIX-style command shell in Rust.
- **[nerv-uring](https://github.com/XcrusoX/nerv-uring)** — Asynchronous Linux I/O engine using `io_uring` and a 128-slot buffer pool.

## C++

- **[magi-alloc](https://github.com/XcrusoX/magi-alloc)** — Custom memory allocator implementation in C++.
- **[nerv-watch](https://github.com/XcrusoX/nerv-watch)** — Linux filesystem event watcher using `sys/inotify.h` and POSIX syscalls.
- **[magi-progress_bar](https://github.com/XcrusoX/magi-progress_bar)** — Binary file copy utility with an in-place terminal progress bar.
- **[MAGI-CAT](https://github.com/XcrusoX/MAGI-CAT)** — File concatenation utility in C++.

## Environment

- **OS:** CachyOS Linux (`x86_64`)
- **Toolchains:** Rust (`rustc` / `cargo` / `clippy`), GCC / Clang (`C++17`), POSIX / Linux kernel interfaces (`/proc`, `inotify`, raw sockets)
- **Hardware:** AMD Ryzen 9 5950X (16C/32T) · RTX 3080 Ti
