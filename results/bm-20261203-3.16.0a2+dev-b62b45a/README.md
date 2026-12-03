# Results

- fork: DinoV/b62b45aa95aef8c6f31b
- version: 3.16.0a2+dev
- config: 
- commit hash: [b62b45a](https://github.com/DinoV/cpython/commit/b62b45a)
- commit date: 2026-12-03T13:06:51-08:00
- commit merge base: [64c20ffa92f1710baa683bf85559b408fcf7349a](https://github.com/python/cpython/commit/64c20ffa92f1710baa683bf85559b408fcf7349a)
- ref: b62b45aa95aef8c6f31b

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47203484347)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a.json)

### vs. 3.12.6

- Geometric mean: 1.099x faster (HPT: reliability of 100.00%, 1.04x faster at 99th %ile)
- Memory usage: 1.15x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.12.6.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.061x faster (HPT: reliability of 99.95%, 1.01x faster at 99th %ile)
- Memory usage: 1.14x
- missing benchmarks: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.13.0rc2.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.006x slower (HPT: reliability of 100.00%, 1.00x slower at 99th %ile)
- Memory usage: 1.00x
- [🧠memory plot](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base-mem.svg)
- [📄table](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base.md)
- [📈time plot](bm-20261203-vultr-x86_64-DinoV-b62b45aa95aef8c6f31b-3.16.0a2%2Bdev-b62b45a-vs-base.svg)

