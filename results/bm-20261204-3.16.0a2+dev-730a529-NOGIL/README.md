# Results

- fork: python/730a529bcdbcf977581f
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [730a529](https://github.com/python/cpython/commit/730a529)
- commit date: 2026-12-04T17:45:28-05:00
- commit merge base: [47a261dafc5b84bc1e639d017286e51c1a503183](https://github.com/python/cpython/commit/47a261dafc5b84bc1e639d017286e51c1a503183)
- ref: 730a529bcdbcf977581f

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47454114889)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529.json)

### vs. 3.12.6

- Geometric mean: 1.013x slower (HPT: reliability of 58.38%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.md)
- [📈time plot](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.047x slower (HPT: reliability of 77.48%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.md)
- [📈time plot](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.110x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base-mem.svg)
- [📄table](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base.md)
- [📈time plot](bm-20261204-vultr-x86_64-python-730a529bcdbcf977581f-3.16.0a2%2Bdev-730a529-vs-base.svg)

