# Sanket Dhongade (`XcrusoX`)

Rust and C++ systems tools on Linux (`x86_64`).

## Rust
- [nerv-ray](https://github.com/XcrusoX/nerv-ray): 32-byte cache-aligned Flat-Array BVH raycaster with `rayon` (87 FPS @ 1080p, 32k tris)
- [nerv-uring](https://github.com/XcrusoX/nerv-uring): async Linux I/O engine built on `io_uring` with a 128-slot buffer pool
- [magi-arena](https://github.com/XcrusoX/magi-arena): multithreaded bump/arena allocator in `unsafe` Rust
- [nerv-proxy](https://github.com/XcrusoX/nerv-proxy): zero-dependency local DNS interceptor and UDP forwarder
- [nerv-grep](https://github.com/XcrusoX/nerv-grep): recursive byte-substring search CLI using `memmap2`
- [magi-shell](https://github.com/XcrusoX/magi-shell): POSIX-style shell
- [nerv-net-scan](https://github.com/XcrusoX/nerv-net-scan): multithreaded TCP port scanner (`std::net`, `std::thread`)
- [nerv-proc-sys](https://github.com/XcrusoX/nerv-proc-sys): `/proc` process monitor, zero deps
- [rust-fma-bench](https://github.com/XcrusoX/rust-fma-bench): AVX2/FMA Mandelbrot benchmark (scalar vs vectorized)
- [nerv-fuzzy](https://github.com/XcrusoX/nerv-fuzzy): parallel Levenshtein matcher (`rayon`)
- [nerv-fetch](https://github.com/XcrusoX/nerv-fetch): minimal `/proc/cpuinfo` fetch tool
- [rust-hex-dump](https://github.com/XcrusoX/rust-hex-dump): hex/ASCII binary viewer

## C++
- [magi-alloc](https://github.com/XcrusoX/magi-alloc): custom memory allocator backed by POSIX `mmap()`
- [nerv-watch](https://github.com/XcrusoX/nerv-watch): filesystem watcher using `sys/inotify.h`
- [magi-progress_bar](https://github.com/XcrusoX/magi-progress_bar): binary file copy with in-place progress bar
- [MAGI-CAT](https://github.com/XcrusoX/MAGI-CAT): `cat` clone using raw POSIX syscalls

## Setup
- **OS:** CachyOS Linux (`x86_64`)
- **Stack:** Rust (`rustc`/`cargo`/`clippy`), C++17 (`gcc`/`clang`), Linux interfaces (`io_uring`, `/proc`, `inotify`, raw sockets)
- **Box:** Ryzen 9 5950X (16C/32T) / RTX 3080 Ti
