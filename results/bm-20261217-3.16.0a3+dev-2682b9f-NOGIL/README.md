# Results

- fork: python/2682b9f7545a0862e66a
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [2682b9f](https://github.com/python/cpython/commit/2682b9f)
- commit date: 2026-12-17T15:21:29-08:00
- commit merge base: [86aa866a7c5b48340f33a2cf997d09fd2b447f98](https://github.com/python/cpython/commit/86aa866a7c5b48340f33a2cf997d09fd2b447f98)
- ref: 2682b9f7545a0862e66a

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/50191592761)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f.json)

### vs. 3.12.6

- Geometric mean: 1.004x slower (HPT: reliability of 60.12%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-3.12.6.md)
- [📈time plot](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.038x slower (HPT: reliability of 73.73%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-3.13.0rc2.md)
- [📈time plot](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.109x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-base-mem.svg)
- [📄table](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-base.md)
- [📈time plot](bm-20261217-vultr-x86_64-python-2682b9f7545a0862e66a-3.16.0a3%2Bdev-2682b9f-vs-base.svg)

