# Results

- fork: itamaro/tls_dialect_gnu2
- version: 3.16.0a2+dev
- config: 
- commit hash: [9e6622a](https://github.com/itamaro/cpython/commit/9e6622a)
- commit date: 2026-12-10T17:13:39-08:00
- commit merge base: [84466d1469a8e4e4b637dbcb05079073d390aafd](https://github.com/python/cpython/commit/84466d1469a8e4e4b637dbcb05079073d390aafd)
- ref: tls_dialect_gnu2

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/48821268727)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a.json)

### vs. 3.12.6

- Geometric mean: 1.109x faster (HPT: reliability of 100.00%, 1.07x faster at 99th %ile)
- Memory usage: 1.16x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-3.12.6.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.071x faster (HPT: reliability of 100.00%, 1.02x faster at 99th %ile)
- Memory usage: 1.14x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-3.13.0rc2.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.004x faster (HPT: reliability of 99.00%, 1.00x faster at 99th %ile)
- Memory usage: 1.00x
- [🧠memory plot](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-base-mem.svg)
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-base.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2%2Bdev-9e6622a-vs-base.svg)

