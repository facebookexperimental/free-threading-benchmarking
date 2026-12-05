# Results

- fork: python/6ed9dc2ead6848620055
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [6ed9dc2](https://github.com/python/cpython/commit/6ed9dc2)
- commit date: 2026-12-03T13:28:30-08:00
- commit merge base: [64c20ffa92f1710baa683bf85559b408fcf7349a](https://github.com/python/cpython/commit/64c20ffa92f1710baa683bf85559b408fcf7349a)
- ref: 6ed9dc2ead6848620055

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47237458792)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2.json)

### vs. 3.12.6

- Geometric mean: 1.012x slower (HPT: reliability of 63.91%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.045x slower (HPT: reliability of 76.72%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.004x faster (HPT: reliability of 98.57%, 1.00x faster at 99th %ile)
- Memory usage: 1.00x
- [🧠memory plot](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base-mem.svg)
- [📄table](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-base.svg)

### vs. default_base_vs_NOGIL

- Geometric mean: 1.112x slower (HPT: reliability of 100.00%, 1.12x slower at 99th %ile)
- Memory usage: 1.14x
- [📄table](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-default_base_vs_NOGIL.md)
- [📈time plot](bm-20261203-vultr-x86_64-python-6ed9dc2ead6848620055-3.16.0a2%2Bdev-6ed9dc2-vs-default_base_vs_NOGIL.svg)

