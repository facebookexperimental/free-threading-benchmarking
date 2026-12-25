# Results

- fork: python/e67114d12f1301e507ca
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [e67114d](https://github.com/python/cpython/commit/e67114d)
- commit date: 2026-12-23T22:10:43+02:00
- commit merge base: [25d123428ffd4aa72d177fd40586ab77048143a1](https://github.com/python/cpython/commit/25d123428ffd4aa72d177fd40586ab77048143a1)
- ref: e67114d12f1301e507ca

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/51472212131)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d.json)

### vs. 3.12.6

- Geometric mean: 1.006x slower (HPT: reliability of 58.19%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-3.12.6.md)
- [📈time plot](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.040x slower (HPT: reliability of 76.72%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-3.13.0rc2.md)
- [📈time plot](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.111x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-base-mem.svg)
- [📄table](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-base.md)
- [📈time plot](bm-20261223-vultr-x86_64-python-e67114d12f1301e507ca-3.16.0a3%2Bdev-e67114d-vs-base.svg)

