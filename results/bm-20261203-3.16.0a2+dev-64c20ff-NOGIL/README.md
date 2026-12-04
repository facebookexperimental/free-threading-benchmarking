# Results

- fork: python/64c20ffa92f1710baa68
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [64c20ff](https://github.com/python/cpython/commit/64c20ff)
- commit date: 2026-12-03T10:25:25-08:00
- commit merge base: [2424c1d2bdc6056a94e1d8ff4e14a1aa7d496c15](https://github.com/python/cpython/commit/2424c1d2bdc6056a94e1d8ff4e14a1aa7d496c15)
- ref: 64c20ffa92f1710baa68

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47216194249)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff.json)

### vs. 3.12.6

- Geometric mean: 1.016x slower (HPT: reliability of 65.76%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.050x slower (HPT: reliability of 86.61%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.115x slower (HPT: reliability of 100.00%, 1.12x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base-mem.svg)
- [📄table](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-64c20ffa92f1710baa68-3.16.0a2%2Bdev-64c20ff-vs-base.svg)

