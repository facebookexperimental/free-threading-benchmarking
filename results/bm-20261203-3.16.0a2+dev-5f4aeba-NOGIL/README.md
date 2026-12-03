# Results

- fork: python/5f4aeba17876fb682615
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [5f4aeba](https://github.com/python/cpython/commit/5f4aeba)
- commit date: 2026-12-03T00:15:06+00:00
- commit merge base: [c85a3f2a6191b0a33e4a2f98c9780722989a10f0](https://github.com/python/cpython/commit/c85a3f2a6191b0a33e4a2f98c9780722989a10f0)
- ref: 5f4aeba17876fb682615

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47004260073)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba.json)

### vs. 3.12.6

- Geometric mean: 1.012x slower (HPT: reliability of 57.21%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.046x slower (HPT: reliability of 80.63%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.112x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base-mem.svg)
- [📄table](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-5f4aeba17876fb682615-3.16.0a2%2Bdev-5f4aeba-vs-base.svg)

