# Results

- fork: python/d8990167ca7a8acfbee4
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [d899016](https://github.com/python/cpython/commit/d899016)
- commit date: 2026-12-06T17:03:32+00:00
- commit merge base: [0921628ffa0dfe1fddd106e225c306c6b8823fa7](https://github.com/python/cpython/commit/0921628ffa0dfe1fddd106e225c306c6b8823fa7)
- ref: d8990167ca7a8acfbee4

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47722439076)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016.json)

### vs. 3.12.6

- Geometric mean: 1.008x slower (HPT: reliability of 50.70%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-3.12.6.md)
- [📈time plot](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.042x slower (HPT: reliability of 77.77%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-3.13.0rc2.md)
- [📈time plot](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.107x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-base-mem.svg)
- [📄table](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-base.md)
- [📈time plot](bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2%2Bdev-d899016-vs-base.svg)

