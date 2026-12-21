# Results

- fork: python/74f6f6bf05f5f09cf8d4
- version: 3.16.0a3+dev
- config: CLANG
- commit hash: [74f6f6b](https://github.com/python/cpython/commit/74f6f6b)
- commit date: 2026-12-19T15:15:05-08:00
- commit merge base: [b22b4179408846902c9ceec81fc1f111f9ebea2b](https://github.com/python/cpython/commit/b22b4179408846902c9ceec81fc1f111f9ebea2b)
- ref: 74f6f6bf05f5f09cf8d4

## linux x86_64 (vultr)

- [GitHub Action run](https://github.com/facebookexperimental/free-threading-benchmarking/actions/runs/50557759003)
- cpu model: Intel(R) Xeon(R) E-2286G CPU @ 4.00GHz
- platform: Linux-6.8.0-87-generic-x86_64-with-glibc2.39
- [raw results](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b.json)

### vs. 3.12.6

- Geometric mean: 1.133x faster (HPT: reliability of 100.00%, 1.09x faster at 99th %ile)
- Memory usage: 1.19x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-3.12.6.md)
- [📈time plot](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-3.12.6.svg)

### vs. 3.13.0rc2

- Geometric mean: 1.094x faster (HPT: reliability of 100.00%, 1.05x faster at 99th %ile)
- Memory usage: 1.18x
- missing benchmarks: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
- new benchmarks: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers
- [📄table](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-3.13.0rc2.md)
- [📈time plot](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-3.13.0rc2.svg)

### vs. base

- Geometric mean: 1.023x faster (HPT: reliability of 100.00%, 1.01x faster at 99th %ile)
- Memory usage: 1.03x
- [🧠memory plot](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-base-mem.svg)
- [📄table](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-base.md)
- [📈time plot](bm-20261219-vultr-x86_64-python-74f6f6bf05f5f09cf8d4-3.16.0a3%2Bdev-74f6f6b-vs-base.svg)

