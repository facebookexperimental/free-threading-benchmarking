# Results

- fork: python/1c2a5e44395bf169f8af
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [1c2a5e4](https://github.com/python/cpython/commit/1c2a5e4)
- commit date: 2026-12-15T23:14:30+00:00
- commit merge base: [0a0dba4dd5c631a1c2705b35f08a4e82fc82a2dc](https://github.com/python/cpython/commit/0a0dba4dd5c631a1c2705b35f08a4e82fc82a2dc)
- ref: 1c2a5e44395bf169f8af

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/49683155051)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4.json)

### vs. 3.12.6

- Geometric mean: 1.005x slower (HPT: reliability of 51.69%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-3.12.6.md)
- [📈time plot](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.039x slower (HPT: reliability of 80.63%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-3.13.0rc2.md)
- [📈time plot](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.109x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-base-mem.svg)
- [📄table](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-base.md)
- [📈time plot](bm-20261215-vultr-x86_64-python-1c2a5e44395bf169f8af-3.16.0a3%2Bdev-1c2a5e4-vs-base.svg)

