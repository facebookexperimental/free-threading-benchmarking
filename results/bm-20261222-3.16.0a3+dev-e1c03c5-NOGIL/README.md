# Results

- fork: python/e1c03c5f8cce9eab33ec
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [e1c03c5](https://github.com/python/cpython/commit/e1c03c5)
- commit date: 2026-12-22T16:21:46-08:00
- commit merge base: [35585a0c5d38c2edd4b949cd1c5acd3ca2ae5df6](https://github.com/python/cpython/commit/35585a0c5d38c2edd4b949cd1c5acd3ca2ae5df6)
- ref: e1c03c5f8cce9eab33ec

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/51207277348)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5.json)

### vs. 3.12.6

- Geometric mean: 1.004x slower (HPT: reliability of 60.51%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-3.12.6.md)
- [📈time plot](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.038x slower (HPT: reliability of 73.73%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-3.13.0rc2.md)
- [📈time plot](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.104x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-base-mem.svg)
- [📄table](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-base.md)
- [📈time plot](bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3%2Bdev-e1c03c5-vs-base.svg)

