# Faster CPython Benchmark Infrastructure

🔒 [▶️ START A BENCHMARK RUN](../../actions/workflows/benchmark.yml)

## Results

Here are some recent and important revisions. 👉 [Complete list of results](RESULTS.md).

<!-- START table -->
- [Most recent  pystats on main (6e8fc18)](results/bm-20261129-3.16.0a2%2Bdev-6e8fc18/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-pystats.md)
- [Most recent PYTHON_UOPS pystats on main (6e8fc18)](results/bm-20261129-3.16.0a2%2Bdev-6e8fc18-PYTHON_UOPS/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-pystats.md)
- [Most recent JIT pystats on main (bedaea0)](results/bm-20251019-3.15.0a1%2B-bedaea0-JIT/bm-20251019-vultr-x86_64-python-bedaea05987738c4c6b9-3.15.0a1%2B-bedaea0-pystats.md)

## linux x86_64 (vultr)
| date | fork/ref | hash/flags | vs. 3.12.6: | vs. 3.13.0rc2: | vs. base: |
| --- | --- | --- | ---: | ---: | ---: |
| [2026-12-04](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL) | python/730a529bcdbcf977581f | 730a529 (NOGIL) | 1.013x ↓<br>[📄](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.md)[📈](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.svg) | 1.047x ↓<br>[📄](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.md)[📈](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.svg) | 1.110x ↓<br>[📄](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base.md)[📈](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base.svg)[🧠](results/bm-20261204-3.16.0a2%2Bdev-730a529-NOGIL/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base-mem.svg) |
| [2026-12-04](results/bm-20261204-3.16.0a2%2Bdev-730a529) | python/730a529bcdbcf977581f | 730a529 | 1.103x ↑<br>[📄](results/bm-20261204-3.16.0a2%2Bdev-730a529/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.md)[📈](results/bm-20261204-3.16.0a2%2Bdev-730a529/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.svg) | 1.066x ↑<br>[📄](results/bm-20261204-3.16.0a2%2Bdev-730a529/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.md)[📈](results/bm-20261204-3.16.0a2%2Bdev-730a529/bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.svg) |  |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL) | DinoV/91d80e702f67343522c6 | 91d80e7 (NOGIL) | 1.154x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.12.6.svg) | 1.183x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.13.0rc2.svg) | 1.135x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-91d80e7-NOGIL/bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL) | python/6ed9dc2ead6848620055 | 6ed9dc2 (NOGIL) | 1.012x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.svg) | 1.045x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.svg) | 1.004x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2-NOGIL/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2) | python/6ed9dc2ead6848620055 | 6ed9dc2 | 1.103x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.svg) | 1.065x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.svg) | 1.003x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-6ed9dc2/bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-b62b45a) | DinoV/b62b45aa95aef8c6f31b | b62b45a | 1.099x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.12.6.svg) | 1.061x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.13.0rc2.svg) | 1.006x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-b62b45a/bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL) | python/64c20ffa92f1710baa68 | 64c20ff (NOGIL) | 1.016x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.svg) | 1.050x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.svg) | 1.115x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-64c20ff-NOGIL/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-64c20ff) | python/64c20ffa92f1710baa68 | 64c20ff | 1.106x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-64c20ff/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-64c20ff/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.svg) | 1.069x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-64c20ff/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-64c20ff/bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.svg) |  |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL) | python/5f4aeba17876fb682615 | 5f4aeba (NOGIL) | 1.012x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.svg) | 1.046x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.svg) | 1.112x ↓<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base.svg)[🧠](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba-NOGIL/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base-mem.svg) |
| [2026-12-03](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba) | python/5f4aeba17876fb682615 | 5f4aeba | 1.106x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.svg) | 1.068x ↑<br>[📄](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.md)[📈](results/bm-20261203-3.16.0a2%2Bdev-5f4aeba/bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.svg) |  |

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
