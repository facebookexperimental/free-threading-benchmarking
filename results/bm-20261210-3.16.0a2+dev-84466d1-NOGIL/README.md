# Results

- fork: python/84466d1469a8e4e4b637
- version: 3.16.0a2+dev
- config: NOGIL
- commit hash: [84466d1](https://github.com/python/cpython/commit/84466d1)
- commit date: 2026-12-10T14:28:02-08:00
- commit merge base: [5ca3102a792a4799ff02a55031a46be53b38b7e7](https://github.com/python/cpython/commit/5ca3102a792a4799ff02a55031a46be53b38b7e7)
- ref: 84466d1469a8e4e4b637

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/48681817614)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1.json)

### vs. 3.12.6

- Geometric mean: 1.006x slower (HPT: reliability of 53.87%, 1.00x faster at 99th %ile)
- Memory usage: 1.31x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.md)
- [📈time plot](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.040x slower (HPT: reliability of 75.17%, 1.00x slower at 99th %ile)
- Memory usage: 1.30x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.md)
- [📈time plot](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.104x slower (HPT: reliability of 100.00%, 1.10x slower at 99th %ile)
- Memory usage: 1.14x
- [🧠memory plot](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base-mem.svg)
- [📄table](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base.md)
- [📈time plot](bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2%2Bdev-84466d1-vs-base.svg)

