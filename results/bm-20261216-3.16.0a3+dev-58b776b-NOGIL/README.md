# Results

- fork: python/58b776be49f0726643b3
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [58b776b](https://github.com/python/cpython/commit/58b776b)
- commit date: 2026-12-16T22:41:25+01:00
- commit merge base: [3eb5ba79a1241cdebd69f5b8ce36c5fe8e9942c9](https://github.com/python/cpython/commit/3eb5ba79a1241cdebd69f5b8ce36c5fe8e9942c9)
- ref: 58b776be49f0726643b3

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/49940422557)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b.json)

### vs. 3.12.6

- Geometric mean: 1.008x slower (HPT: reliability of 53.08%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-3.12.6.md)
- [📈time plot](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.042x slower (HPT: reliability of 80.21%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-3.13.0rc2.md)
- [📈time plot](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.111x slower (HPT: reliability of 100.00%, 1.12x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-base-mem.svg)
- [📄table](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-base.md)
- [📈time plot](bm-20261216-vultr-x86_64-python-58b776be49f0726643b3-3.16.0a3%2Bdev-58b776b-vs-base.svg)

