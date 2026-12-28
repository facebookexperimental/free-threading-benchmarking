# Results

- fork: python/ec292f7b25dca5222203
- version: 3.16.0a3+dev
- config: CLANG
- commit hash: [ec292f7](https://github.com/python/cpython/commit/ec292f7)
- commit date: 2026-12-26T23:32:47+00:00
- commit merge base: [4b6d15b7d7d85b267ca7ee6df583a58a2f9ea657](https://github.com/python/cpython/commit/4b6d15b7d7d85b267ca7ee6df583a58a2f9ea657)
- ref: ec292f7b25dca5222203

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/52029692510)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7.json)

### vs. 3.12.6

- Geometric mean: 1.150x faster (HPT: reliability of 100.00%, 1.10x faster at 99th %ile)
- Memory usage: 1.19x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-3.12.6.md)
- [📈time plot](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.111x faster (HPT: reliability of 100.00%, 1.06x faster at 99th %ile)
- Memory usage: 1.18x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-3.13.0rc2.md)
- [📈time plot](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.031x faster (HPT: reliability of 100.00%, 1.01x faster at 99th %ile)
- Memory usage: 1.03x
- [🧠memory plot](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-base-mem.svg)
- [📄table](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-base.md)
- [📈time plot](bm-20261226-vultr-x86_64-python-ec292f7b25dca5222203-3.16.0a3%2Bdev-ec292f7-vs-base.svg)

