# Results

- fork: python/0a7b594a249cfdc23d17
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [0a7b594](https://github.com/python/cpython/commit/0a7b594)
- commit date: 2026-12-13T15:47:29-08:00
- commit merge base: [6a9531496676d6716c71a36b79a76f75f72c74dc](https://github.com/python/cpython/commit/6a9531496676d6716c71a36b79a76f75f72c74dc)
- ref: 0a7b594a249cfdc23d17

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/49185498627)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594.json)

### vs. 3.12.6

- Geometric mean: 1.009x slower (HPT: reliability of 55.84%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-3.12.6.md)
- [📈time plot](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.043x slower (HPT: reliability of 81.17%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-3.13.0rc2.md)
- [📈time plot](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.114x slower (HPT: reliability of 100.00%, 1.12x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-base-mem.svg)
- [📄table](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-base.md)
- [📈time plot](bm-20261213-vultr-x86_64-python-0a7b594a249cfdc23d17-3.16.0a2%2Bdev-0a7b594-vs-base.svg)

