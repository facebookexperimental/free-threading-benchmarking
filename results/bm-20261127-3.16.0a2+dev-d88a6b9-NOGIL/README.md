# Results

- fork: python/d88a6b9c3eba75cdd9be
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [d88a6b9](https://github.com/python/cpython/commit/d88a6b9)
- commit date: 2026-11-27T14:32:59-08:00
- commit merge base: [ebd4a5d0a861bb39e602b37e6efa91a833563b34](https://github.com/python/cpython/commit/ebd4a5d0a861bb39e602b37e6efa91a833563b34)
- ref: d88a6b9c3eba75cdd9be

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/46087652564)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9.json)

### vs. 3.12.6

- Geometric mean: 1.018x slower (HPT: reliability of 58.19%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-3.12.6.md)
- [📈time plot](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.052x slower (HPT: reliability of 84.58%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-3.13.0rc2.md)
- [📈time plot](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.107x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-base-mem.svg)
- [📄table](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-base.md)
- [📈time plot](bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2%2Bdev-d88a6b9-vs-base.svg)

