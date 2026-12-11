# Results

- fork: itamaro/tls_gnu2_bench_contr
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [2f5027b](https://github.com/itamaro/cpython/commit/2f5027b)
- commit date: 2026-12-10T17:35:44-08:00
- commit merge base: [84466d1469a8e4e4b637dbcb05079073d390aafd](https://github.com/python/cpython/commit/84466d1469a8e4e4b637dbcb05079073d390aafd)
- ref: tls_gnu2_bench_contr

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/48712503359)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b.json)

### vs. 3.12.6

- Geometric mean: 1.069x slower (HPT: reliability of 96.64%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.101x slower (HPT: reliability of 99.88%, 1.01x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.060x slower (HPT: reliability of 100.00%, 1.04x slower at 99th %ile)
- Memory usage: 1.00x
- [🧠memory plot](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base-mem.svg)
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-base.svg)

### vs. default_base_vs_NOGIL

- Geometric mean: 1.158x slower (HPT: reliability of 100.00%, 1.17x slower at 99th %ile)
- Memory usage: 1.14x
- [📄table](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-default_base_vs_NOGIL.md)
- [📈time plot](bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2%2Bdev-2f5027b-vs-default_base_vs_NOGIL.svg)

