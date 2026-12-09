# Results

- fork: python/57a7cebc46cba524299d
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [57a7ceb](https://github.com/python/cpython/commit/57a7ceb)
- commit date: 2026-12-07T21:25:40+00:00
- commit merge base: [ce90f093a85445781f2c9f255baa4c8c3801bc6c](https://github.com/python/cpython/commit/ce90f093a85445781f2c9f255baa4c8c3801bc6c)
- ref: 57a7cebc46cba524299d

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47953347714)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb.json)

### vs. 3.12.6

- Geometric mean: 1.009x slower (HPT: reliability of 51.49%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.md)
- [📈time plot](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.043x slower (HPT: reliability of 77.92%, 1.00x slower at 99th %ile)
- Memory usage: 1.29x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.md)
- [📈time plot](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.107x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base-mem.svg)
- [📄table](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base.md)
- [📈time plot](bm-20261207-vultr-x86_64-python-57a7cebc46cba524299d-3.16.0a2%2Bdev-57a7ceb-vs-base.svg)

