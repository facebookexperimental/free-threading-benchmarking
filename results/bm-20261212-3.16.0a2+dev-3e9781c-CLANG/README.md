# Results

- fork: python/3e9781cfe93346d8a197
- version: 3.16.0a2+dev
- config: CLANG
- commit hash: [3e9781c](https://github.com/python/cpython/commit/3e9781c)
- commit date: 2026-12-12T21:44:16+00:00
- commit merge base: [9aa3da503a7fda4114623afae255ea7776d06211](https://github.com/python/cpython/commit/9aa3da503a7fda4114623afae255ea7776d06211)
- ref: 3e9781cfe93346d8a197

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/49044558061)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c.json)

### vs. 3.12.6

- Geometric mean: 1.132x faster (HPT: reliability of 100.00%, 1.08x faster at 99th %ile)
- Memory usage: 1.19x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-3.12.6.md)
- [📈time plot](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.094x faster (HPT: reliability of 100.00%, 1.05x faster at 99th %ile)
- Memory usage: 1.18x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-3.13.0rc2.md)
- [📈time plot](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.024x faster (HPT: reliability of 100.00%, 1.01x faster at 99th %ile)
- Memory usage: 1.03x
- new benchmarks: asyncio_tcp, asyncio_tcp_ssl, pickle, pickle_dict, pickle_list, unpack_sequence, unpickle, unpickle_list
- [🧠memory plot](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-base-mem.svg)
- [📄table](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-base.md)
- [📈time plot](bm-20261212-vultr-x86_64-python-3e9781cfe93346d8a197-3.16.0a2%2Bdev-3e9781c-vs-base.svg)

