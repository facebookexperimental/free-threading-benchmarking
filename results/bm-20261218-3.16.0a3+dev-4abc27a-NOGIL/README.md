# Results

- fork: python/4abc27aee56125fce916
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [4abc27a](https://github.com/python/cpython/commit/4abc27a)
- commit date: 2026-12-18T20:49:43+02:00
- commit merge base: [d5d8b7feb4d2e12dcc8b6aac5adf216bb9b7e00e](https://github.com/python/cpython/commit/d5d8b7feb4d2e12dcc8b6aac5adf216bb9b7e00e)
- ref: 4abc27aee56125fce916

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/50417296179)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a.json)

### vs. 3.12.6

- Geometric mean: 1.005x slower (HPT: reliability of 53.27%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-3.12.6.md)
- [📈time plot](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.039x slower (HPT: reliability of 77.48%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-3.13.0rc2.md)
- [📈time plot](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.105x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-base-mem.svg)
- [📄table](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-base.md)
- [📈time plot](bm-20261218-vultr-x86_64-python-4abc27aee56125fce916-3.16.0a3%2Bdev-4abc27a-vs-base.svg)

