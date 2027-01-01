# Results

- fork: python/b3fb63549b87092e795c
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [b3fb635](https://github.com/python/cpython/commit/b3fb635)
- commit date: 2026-12-30T23:49:52+00:00
- commit merge base: [b34c4bfa640c6fe6b5f08ddeead2fe026e8ed10e](https://github.com/python/cpython/commit/b34c4bfa640c6fe6b5f08ddeead2fe026e8ed10e)
- ref: b3fb63549b87092e795c

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/52869738940)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635.json)

### vs. 3.12.6

- Geometric mean: 1.016x faster (HPT: reliability of 64.84%, 1.00x faster at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-3.12.6.md)
- [📈time plot](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.019x slower (HPT: reliability of 65.58%, 1.00x slower at 99th %ile)
- Memory usage: 1.29x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-3.13.0rc2.md)
- [📈time plot](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.114x slower (HPT: reliability of 100.00%, 1.12x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-base-mem.svg)
- [📄table](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-base.md)
- [📈time plot](bm-20261230-vultr-x86_64-python-b3fb63549b87092e795c-3.16.0a3%2Bdev-b3fb635-vs-base.svg)

