# Results

- fork: python/c76d734c1dbcce724cb5
- version: 3.16.0a2+dev
- config: JIT
- commit hash: [c76d734](https://github.com/python/cpython/commit/c76d734)
- commit date: 2026-12-05T12:02:09-08:00
- commit merge base: [7d6e165ae77afeb73ed088c635151007d799a819](https://github.com/python/cpython/commit/7d6e165ae77afeb73ed088c635151007d799a819)
- ref: c76d734c1dbcce724cb5

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/47586542598)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734.json)

### vs. 3.12.6

- Geometric mean: 1.223x faster (HPT: reliability of 100.00%, 1.13x faster at 99th %ile)
- Memory usage: 1.20x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-3.12.6.md)
- [📈time plot](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.181x faster (HPT: reliability of 100.00%, 1.11x faster at 99th %ile)
- Memory usage: 1.19x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-3.13.0rc2.md)
- [📈time plot](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.098x faster (HPT: reliability of 100.00%, 1.03x faster at 99th %ile)
- Memory usage: 1.05x
- [🧠memory plot](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-base-mem.svg)
- [📄table](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-base.md)
- [📈time plot](bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2%2Bdev-c76d734-vs-base.svg)

