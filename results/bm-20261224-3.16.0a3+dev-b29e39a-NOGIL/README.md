# Results

- fork: python/b29e39aaaca979f858a0
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [b29e39a](https://github.com/python/cpython/commit/b29e39a)
- commit date: 2026-12-24T21:37:44+00:00
- commit merge base: [cb7d783be4839b8b4e5b1633b9cef04ea9f7fd7a](https://github.com/python/cpython/commit/cb7d783be4839b8b4e5b1633b9cef04ea9f7fd7a)
- ref: b29e39aaaca979f858a0

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/51693272312)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a.json)

### vs. 3.12.6

- Geometric mean: 1.007x slower (HPT: reliability of 53.87%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-3.12.6.md)
- [📈time plot](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.041x slower (HPT: reliability of 78.94%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-3.13.0rc2.md)
- [📈time plot](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.106x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-base-mem.svg)
- [📄table](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-base.md)
- [📈time plot](bm-20261224-vultr-x86_64-python-b29e39aaaca979f858a0-3.16.0a3%2Bdev-b29e39a-vs-base.svg)

