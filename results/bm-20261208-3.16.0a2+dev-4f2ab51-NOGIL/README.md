# Results

- fork: python/4f2ab514693748456eb2
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [4f2ab51](https://github.com/python/cpython/commit/4f2ab51)
- commit date: 2026-12-08T23:07:16+00:00
- commit merge base: [59b9c4efa4e36cd83dceb1592e2b408318fda297](https://github.com/python/cpython/commit/59b9c4efa4e36cd83dceb1592e2b408318fda297)
- ref: 4f2ab514693748456eb2

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/48195676427)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51.json)

### vs. 3.12.6

- Geometric mean: 1.008x slower (HPT: reliability of 53.08%, 1.00x slower at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.md)
- [📈time plot](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.042x slower (HPT: reliability of 78.65%, 1.00x slower at 99th %ile)
- Memory usage: 1.29x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.md)
- [📈time plot](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.106x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.13x
- [🧠memory plot](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base-mem.svg)
- [📄table](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base.md)
- [📈time plot](bm-20261208-vultr-x86_64-python-4f2ab514693748456eb2-3.16.0a2%2Bdev-4f2ab51-vs-base.svg)

