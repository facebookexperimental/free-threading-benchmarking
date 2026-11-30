# Results

- fork: python/6e8fc180ab27d2d5eec5
- version: 3.16.0a2+dev
- config: CLANG
- commit hash: [6e8fc18](https://github.com/python/cpython/commit/6e8fc18)
- commit date: 2026-11-29T08:04:33+09:00
- commit merge base: [a32f37ed99a37d188897b6071020007ec91cdb29](https://github.com/python/cpython/commit/a32f37ed99a37d188897b6071020007ec91cdb29)
- ref: 6e8fc180ab27d2d5eec5

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/46205339394)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18.json)

### vs. 3.12.6

- Geometric mean: 1.132x faster (HPT: reliability of 100.00%, 1.08x faster at 99th %ile)
- Memory usage: 1.19x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-3.12.6.md)
- [📈time plot](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.093x faster (HPT: reliability of 100.00%, 1.05x faster at 99th %ile)
- Memory usage: 1.17x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-3.13.0rc2.md)
- [📈time plot](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.022x faster (HPT: reliability of 100.00%, 1.01x faster at 99th %ile)
- Memory usage: 1.03x
- [🧠memory plot](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-base-mem.svg)
- [📄table](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-base.md)
- [📈time plot](bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2%2Bdev-6e8fc18-vs-base.svg)

