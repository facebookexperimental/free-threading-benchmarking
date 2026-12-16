# Results

- fork: python/b65e6f78f77843018b29
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [b65e6f7](https://github.com/python/cpython/commit/b65e6f7)
- commit date: 2026-12-14T15:04:05-08:00
- commit merge base: [1d5646e38088f2156038e57d99fca175e889ba11](https://github.com/python/cpython/commit/1d5646e38088f2156038e57d99fca175e889ba11)
- ref: b65e6f78f77843018b29

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/49429409210)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7.json)

### vs. 3.12.6

- Geometric mean: 1.003x slower (HPT: reliability of 50.89%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-3.12.6.md)
- [📈time plot](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.037x slower (HPT: reliability of 78.07%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-3.13.0rc2.md)
- [📈time plot](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.101x slower (HPT: reliability of 100.00%, 1.10x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-base-mem.svg)
- [📄table](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-base.md)
- [📈time plot](bm-20261214-vultr-x86_64-python-b65e6f78f77843018b29-3.16.0a2%2Bdev-b65e6f7-vs-base.svg)

