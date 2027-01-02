# Results

- fork: python/9fc0d98a1cd878789d39
- version: 3.16.0a3+dev
- config: NOGIL
- commit hash: [9fc0d98](https://github.com/python/cpython/commit/9fc0d98)
- commit date: 2026-12-31T16:05:07-08:00
- commit merge base: [4e0d425be4eff7aed1063c52645f53dd2ba4e16b](https://github.com/python/cpython/commit/4e0d425be4eff7aed1063c52645f53dd2ba4e16b)
- ref: 9fc0d98a1cd878789d39

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/53061892594)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98.json)

### vs. 3.12.6

- Geometric mean: 1.012x faster (HPT: reliability of 63.35%, 1.00x faster at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-3.12.6.md)
- [📈time plot](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.023x slower (HPT: reliability of 62.41%, 1.00x slower at 99th %ile)
- Memory usage: 1.29x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-3.13.0rc2.md)
- [📈time plot](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.110x slower (HPT: reliability of 100.00%, 1.11x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-base-mem.svg)
- [📄table](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-base.md)
- [📈time plot](bm-20261231-vultr-x86_64-python-9fc0d98a1cd878789d39-3.16.0a3%2Bdev-9fc0d98-vs-base.svg)

