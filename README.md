# Faster CPython Benchmark Infrastructure

🔒 [▶️ START A BENCHMARK RUN](../../actions/workflows/benchmark.yml)

## Results

Here are some recent and important revisions. 👉 [Complete list of results](RESULTS.md).

<!-- START table -->
- [Most recent  pystats on main (c76d734)](results/bm-20261205-3.16.0a2%2Bdev-c76d734/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-pystats.md)
- [Most recent PYTHON_UOPS pystats on main (c76d734)](results/bm-20261205-3.16.0a2%2Bdev-c76d734-PYTHON_UOPS/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-pystats.md)
- [Most recent JIT pystats on main (bedaea0)](results/bm-20251019-3.15.0a1%2B-bedaea0-JIT/bm-20251019-vultr-x86_64-python-bedaea05987738c4c6b9-3.15.0a1%2B-bedaea0-pystats.md)

## linux x86_64 (vultr)
| date | fork/ref | hash/flags | vs. 3.12.6: | vs. 3.13.0rc2: | vs. base: |
| --- | --- | --- | ---: | ---: | ---: |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL) | itamaro/tls_gnu2_bench | 9ebe4a7 (NOGIL) | 1.042x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.svg) | 1.075x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.svg) | 1.035x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base.svg)[🧠](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base-mem.svg) |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL) | itamaro/tls_gnu2_bench_contr | 2f5027b (NOGIL) | 1.069x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.svg) | 1.101x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.svg) | 1.060x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.svg)[🧠](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base-mem.svg) |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-CLANG) | itamaro/tls_gnu2_bench | 9ebe4a7 (CLANG) | 1.083x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.svg) | 1.046x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.svg) |  |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-CLANG) | itamaro/tls_gnu2_bench_contr | 2f5027b (CLANG) | 1.054x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.svg) | 1.018x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.svg) |  |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7) | itamaro/tls_gnu2_bench | 9ebe4a7 | 1.062x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.12.6.svg) | 1.026x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-3.13.0rc2.svg) | 1.036x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base.svg)[🧠](results/bm-20261210-3.16.0a2%2Bdev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2%2Bdev-9ebe4a7-vs-base-mem.svg) |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-2f5027b) | itamaro/tls_gnu2_bench_contr | 2f5027b | 1.026x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.svg) | 1.009x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.svg) | 1.069x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.svg)[🧠](results/bm-20261210-3.16.0a2%2Bdev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base-mem.svg) |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL) | python/84466d1469a8e4e4b637 | 84466d1 (NOGIL) | 1.006x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.svg) | 1.040x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.svg) | 1.104x ↓<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base.svg)[🧠](results/bm-20261210-3.16.0a2%2Bdev-84466d1-NOGIL/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base-mem.svg) |
| [2026-12-10](results/bm-20261210-3.16.0a2%2Bdev-84466d1) | python/84466d1469a8e4e4b637 | 84466d1 | 1.104x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-84466d1/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-84466d1/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.svg) | 1.067x ↑<br>[📄](results/bm-20261210-3.16.0a2%2Bdev-84466d1/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.md)[📈](results/bm-20261210-3.16.0a2%2Bdev-84466d1/bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.svg) |  |
| [2026-12-09](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL) | python/d802abb049135fd547ff | d802abb (NOGIL) | 1.010x ↓<br>[📄](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.12.6.md)[📈](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.12.6.svg) | 1.044x ↓<br>[📄](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.13.0rc2.md)[📈](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.13.0rc2.svg) | 1.110x ↓<br>[📄](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-base.md)[📈](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-base.svg)[🧠](results/bm-20261209-3.16.0a2%2Bdev-d802abb-NOGIL/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-base-mem.svg) |
| [2026-12-09](results/bm-20261209-3.16.0a2%2Bdev-d802abb) | python/d802abb049135fd547ff | d802abb | 1.107x ↑<br>[📄](results/bm-20261209-3.16.0a2%2Bdev-d802abb/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.12.6.md)[📈](results/bm-20261209-3.16.0a2%2Bdev-d802abb/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.12.6.svg) | 1.069x ↑<br>[📄](results/bm-20261209-3.16.0a2%2Bdev-d802abb/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.13.0rc2.md)[📈](results/bm-20261209-3.16.0a2%2Bdev-d802abb/bm-20261209-vultr-x86_64-python-d802abb049135fd547ff-3.16.0a2%2Bdev-d802abb-vs-3.13.0rc2.svg) |  |
| [2026-12-08](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL) | python/4f2ab514693748456eb2 | 4f2ab51 (NOGIL) | 1.008x ↓<br>[📄](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.md)[📈](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.svg) | 1.042x ↓<br>[📄](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.md)[📈](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.svg) | 1.106x ↓<br>[📄](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base.md)[📈](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base.svg)[🧠](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51-NOGIL/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base-mem.svg) |
| [2026-12-08](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51) | python/4f2ab514693748456eb2 | 4f2ab51 | 1.104x ↑<br>[📄](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.md)[📈](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.svg) | 1.066x ↑<br>[📄](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.md)[📈](results/bm-20261208-3.16.0a2%2Bdev-4f2ab51/bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.svg) |  |
| [2026-12-07](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL) | python/57a7cebc46cba524299d | 57a7ceb (NOGIL) | 1.009x ↓<br>[📄](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.md)[📈](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.svg) | 1.043x ↓<br>[📄](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.md)[📈](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.svg) | 1.107x ↓<br>[📄](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base.md)[📈](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base.svg)[🧠](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb-NOGIL/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base-mem.svg) |
| [2026-12-07](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb) | python/57a7cebc46cba524299d | 57a7ceb | 1.103x ↑<br>[📄](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.md)[📈](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.svg) | 1.066x ↑<br>[📄](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.md)[📈](results/bm-20261207-3.16.0a2%2Bdev-57a7ceb/bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.svg) |  |

## darwin arm64 (macm4pro)
| date | fork/ref | hash/flags | vs. 3.12.6: | vs. 3.13.0rc2: | vs. base: |
| --- | --- | --- | ---: | ---: | ---: |
| [2026-11-24](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL) | python/4ec6eb0496922cb466a8 | 4ec6eb0 (NOGIL) | 1.075x ↑<br>[📄](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.12.6.md)[📈](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.12.6.svg) | 1.005x ↓<br>[📄](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.13.0rc2.md)[📈](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.13.0rc2.svg) | 1.097x ↓<br>[📄](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-base.md)[📈](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-base.svg)[🧠](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0-NOGIL/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-base-mem.svg) |
| [2026-11-24](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0) | python/4ec6eb0496922cb466a8 | 4ec6eb0 | 1.195x ↑<br>[📄](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.12.6.md)[📈](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.12.6.svg) | 1.104x ↑<br>[📄](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.13.0rc2.md)[📈](results/bm-20261124-3.16.0a2%2Bdev-4ec6eb0/bm-20261124-macm4pro-arm64-python-4ec6eb0496922cb466a8-3.16.0a2%2Bdev-4ec6eb0-vs-3.13.0rc2.svg) |  |
| [2026-11-22](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL) | python/22691a32b122cff3ad17 | 22691a3 (NOGIL) | 1.067x ↑<br>[📄](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-3.12.6.md)[📈](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-3.12.6.svg) | 1.013x ↓<br>[📄](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-3.13.0rc2.md)[📈](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-3.13.0rc2.svg) | 1.101x ↓<br>[📄](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-base.md)[📈](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-base.svg)[🧠](results/bm-20261122-3.16.0a2%2Bdev-22691a3-NOGIL/bm-20261122-macm4pro-arm64-python-22691a32b122cff3ad17-3.16.0a2%2Bdev-22691a3-vs-base-mem.svg) |


<!-- END table -->

`*` indicates that the exact same versions of pyperformance was not used.

![Longitudinal speed improvement](/longitudinal.svg)

Improvement of the geometric mean of key merged benchmarks, computed with `pyperf compare`.
The results have a resolution of 0.01 (1%).

![Configuration speed improvement](/configs.svg)

## Documentation

### Running benchmarks from the GitHub web UI

Visit the 🔒 [benchmark action](../../actions/workflows/benchmark.yml) and click the "Run Workflow" button.

The available parameters are:

- `fork`: The fork of CPython to benchmark.
  If benchmarking a pull request, this would normally be your GitHub username.
- `ref`: The branch, tag or commit SHA to benchmark.
  If a SHA, it must be the full SHA, since finding it by a prefix is not supported.
- `machine`: The machine to run on.
  One of `linux-amd64` (default), `windows-amd64`, `darwin-arm64` or `all`.
- `benchmark_base`: If checked, the base of the selected branch will also be benchmarked.
  The base is determined by running `git merge-base upstream/main $ref`.
- `pystats`: If checked, collect the pystats from running the benchmarks.

To watch the progress of the benchmark, select it from the 🔒 [benchmark action page](../../actions/workflows/benchmark.yml).
It may be canceled from there as well.
To show only your benchmark workflows, select your GitHub ID from the "Actor" dropdown.

When the benchmarking is complete, the results are published to this repository and will appear in the [complete table](RESULTS.md).
Each set of benchmarks will have:

- The raw `.json` results from pyperformance.
- Comparisons against important reference releases, as well as the merge base of the branch if `benchmark_base` was selected. These include
  - A markdown table produced by `pyperf compare_to`.
  - A set of "violin" plots showing the distribution of results for each benchmark.

The most convenient way to get results locally is to clone this repo and `git pull` from it.

### Running benchmarks from the GitHub CLI

To automate benchmarking runs, it may be more convenient to use the [GitHub CLI](https://cli.github.com/).
Once you have `gh` installed and configured, you can run benchmarks by cloning this repository and then from inside it:

```bash session
gh workflow run benchmark.yml -f fork=me -f ref=my_branch
```

Any of the parameters described above are available at the commandline using the `-f key=value` syntax.

### Collecting Linux perf profiling data

To collect Linux perf sampling profile data for a benchmarking run, run the `_benchmark` action and check the `perf` checkbox.
Follow this by a run of the `_generate` action to regenerate the plots.

## License

This repo is licensed under the BSD 3-Clause License, as found in the LICENSE file.
