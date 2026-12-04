# Results

- fork: DinoV/91d80e702f67343522c6
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [91d80e7](https://github.com/DinoV/cpython/commit/91d80e7)
- commit date: 2026-12-03T14:18:40-08:00
- commit merge base: [64c20ffa92f1710baa683bf85559b408fcf7349a](https://github.com/python/cpython/commit/64c20ffa92f1710baa683bf85559b408fcf7349a)
- ref: 91d80e702f67343522c6

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47216194249)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7.json)

### vs. 3.12.6

- Geometric mean: 1.154x slower (HPT: reliability of 99.67%, 1.03x slower at 99th %ile)
- Memory usage: 1.32x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.12.6.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.183x slower (HPT: reliability of 100.00%, 1.07x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.13.0rc2.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.135x slower (HPT: reliability of 100.00%, 1.04x slower at 99th %ile)
- Memory usage: 1.01x
- [🧠memory plot](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base-mem.svg)
- [📄table](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-base.svg)

### vs. default_base_vs_NOGIL

- Geometric mean: 1.235x slower (HPT: reliability of 100.00%, 1.20x slower at 99th %ile)
- Memory usage: 1.15x
- [📄table](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-default_base_vs_NOGIL.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-91d80e702f67343522c6-3.16.0a2%2Bdev-91d80e7-vs-default_base_vs_NOGIL.svg)

