# Results

- fork: python/67404796e48cf6f5bf40
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [6740479](https://github.com/python/cpython/commit/6740479)
- commit date: 2026-12-01T21:54:07+00:00
- commit merge base: [9d0179d0007b9b2900c7777a9464725bc3166224](https://github.com/python/cpython/commit/9d0179d0007b9b2900c7777a9464725bc3166224)
- ref: 67404796e48cf6f5bf40

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/46779626819)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479.json)

### vs. 3.12.6

- Geometric mean: 1.018x slower (HPT: reliability of 61.65%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-3.12.6.md)
- [📈time plot](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.052x slower (HPT: reliability of 85.05%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-3.13.0rc2.md)
- [📈time plot](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.115x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-base-mem.svg)
- [📄table](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-base.md)
- [📈time plot](bm-20261201-vultr-x86_64-python-67404796e48cf6f5bf40-3.16.0a2%2Bdev-6740479-vs-base.svg)

