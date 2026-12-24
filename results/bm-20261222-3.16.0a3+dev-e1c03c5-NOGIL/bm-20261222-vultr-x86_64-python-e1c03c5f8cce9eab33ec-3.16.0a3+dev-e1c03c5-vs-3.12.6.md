# Results vs. 3.12.6

- fork: python
- ref: e1c03c5f8cce9eab33ec
- machine: linux-x86_64
- commit hash: e1c03c5
- commit date: 2026-12-22
- overall geometric mean: 1.004x slower
- HPT reliability: 60.51%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 284 ms: 1.08x slower                                                      |
| docutils       | 2.64 sec                                               | 2.75 sec: 1.04x slower                                                    |
| html5lib       | 63.6 ms                                                | 66.0 ms: 1.04x slower                                                     |
| Geometric mean | (ref)                                                  | 1.05x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 700 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 715 ms: 1.51x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 392 ms: 1.43x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 401 ms: 1.38x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 329 ms: 1.35x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 564 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 562 ms: 1.27x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 503 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 24.7 ms: 1.03x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.31x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 168 ms: 1.10x faster                                                      |
| float          | 80.8 ms                                                | 83.2 ms: 1.03x slower                                                     |
| nbody          | 89.3 ms                                                | 116 ms: 1.30x slower                                                      |
| Geometric mean | (ref)                                                  | 1.07x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.72 ms: 1.16x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.4 ms: 1.01x faster                                                     |
| regex_compile  | 142 ms                                                 | 166 ms: 1.16x slower                                                      |
| Geometric mean | (ref)                                                  | 1.00x faster                                                              |

Benchmark hidden because not significant (1): regex_dna

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.11 ms: 1.14x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.94 sec: 1.09x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 94.0 ms: 1.03x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 232 us: 1.05x slower                                                      |
| json_loads           | 26.5 us                                                | 29.1 us: 1.10x slower                                                     |
| xml_etree_generate   | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 346 us: 1.12x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 72.2 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.95 ms: 1.25x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.30x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 39.4 ms: 1.14x slower                                                     |
| mako            | 11.0 ms                                                | 15.0 ms: 1.36x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.24x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.79x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.28 sec: 1.89x faster                                                    |
| gc_traversal               | 3.46 ms                                                | 1.83 ms: 1.88x faster                                                     |
| bench_mp_pool              | 10.8 ms                                                | 6.52 ms: 1.66x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 700 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 715 ms: 1.51x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 392 ms: 1.43x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 401 ms: 1.38x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 329 ms: 1.35x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 122 us: 1.34x faster                                                      |
| deepcopy                   | 352 us                                                 | 264 us: 1.33x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 564 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 562 ms: 1.27x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.6 us: 1.24x faster                                                     |
| pathlib                    | 21.5 ms                                                | 18.0 ms: 1.20x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.05 sec: 1.17x faster                                                    |
| regex_effbot               | 3.17 ms                                                | 2.72 ms: 1.16x faster                                                     |
| go                         | 139 ms                                                 | 120 ms: 1.16x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.11 ms: 1.14x faster                                                     |
| scimark_sor                | 130 ms                                                 | 116 ms: 1.12x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 70.9 ms: 1.11x faster                                                     |
| scimark_fft                | 342 ms                                                 | 309 ms: 1.11x faster                                                      |
| sqlite_synth               | 2.20 us                                                | 1.99 us: 1.11x faster                                                     |
| comprehensions             | 19.8 us                                                | 18.0 us: 1.10x faster                                                     |
| pidigits                   | 184 ms                                                 | 168 ms: 1.10x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.94 sec: 1.09x faster                                                    |
| spectral_norm              | 110 ms                                                 | 104 ms: 1.06x faster                                                      |
| deepcopy_reduce            | 3.08 us                                                | 2.93 us: 1.05x faster                                                     |
| chaos                      | 62.8 ms                                                | 60.6 ms: 1.04x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 94.0 ms: 1.03x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 503 ms: 1.03x faster                                                      |
| raytrace                   | 299 ms                                                 | 294 ms: 1.02x faster                                                      |
| pyflate                    | 448 ms                                                 | 440 ms: 1.02x faster                                                      |
| regex_v8                   | 20.6 ms                                                | 20.4 ms: 1.01x faster                                                     |
| json                       | 5.02 ms                                                | 5.11 ms: 1.02x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| float                      | 80.8 ms                                                | 83.2 ms: 1.03x slower                                                     |
| coroutines                 | 23.9 ms                                                | 24.7 ms: 1.03x slower                                                     |
| scimark_lu                 | 114 ms                                                 | 118 ms: 1.03x slower                                                      |
| pprint_safe_repr           | 743 ms                                                 | 769 ms: 1.03x slower                                                      |
| html5lib                   | 63.6 ms                                                | 66.0 ms: 1.04x slower                                                     |
| generators                 | 32.2 ms                                                | 33.5 ms: 1.04x slower                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.58 sec: 1.04x slower                                                    |
| docutils                   | 2.64 sec                                               | 2.75 sec: 1.04x slower                                                    |
| logging_format             | 7.35 us                                                | 7.70 us: 1.05x slower                                                     |
| logging_simple             | 6.63 us                                                | 6.95 us: 1.05x slower                                                     |
| sympy_integrate            | 20.5 ms                                                | 21.6 ms: 1.05x slower                                                     |
| unpickle_pure_python       | 221 us                                                 | 232 us: 1.05x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.64 ms: 1.06x slower                                                     |
| hexiom                     | 6.17 ms                                                | 6.53 ms: 1.06x slower                                                     |
| sympy_str                  | 292 ms                                                 | 311 ms: 1.07x slower                                                      |
| sympy_sum                  | 166 ms                                                 | 178 ms: 1.07x slower                                                      |
| deltablue                  | 3.45 ms                                                | 3.72 ms: 1.08x slower                                                     |
| 2to3                       | 264 ms                                                 | 284 ms: 1.08x slower                                                      |
| json_loads                 | 26.5 us                                                | 29.1 us: 1.10x slower                                                     |
| nqueens                    | 80.1 ms                                                | 87.8 ms: 1.10x slower                                                     |
| scimark_monte_carlo        | 68.4 ms                                                | 75.7 ms: 1.11x slower                                                     |
| sympy_expand               | 468 ms                                                 | 521 ms: 1.11x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 346 us: 1.12x slower                                                      |
| django_template            | 34.7 ms                                                | 39.4 ms: 1.14x slower                                                     |
| richards                   | 45.9 ms                                                | 52.3 ms: 1.14x slower                                                     |
| richards_super             | 51.9 ms                                                | 59.9 ms: 1.15x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 88.8 ms: 1.16x slower                                                     |
| regex_compile              | 142 ms                                                 | 166 ms: 1.16x slower                                                      |
| thrift                     | 791 us                                                 | 920 us: 1.16x slower                                                      |
| meteor_contest             | 104 ms                                                 | 124 ms: 1.20x slower                                                      |
| create_gc_cycles           | 1.09 ms                                                | 1.33 ms: 1.21x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 72.2 ms: 1.22x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 8.95 ms: 1.25x slower                                                     |
| fannkuch                   | 372 ms                                                 | 472 ms: 1.27x slower                                                      |
| nbody                      | 89.3 ms                                                | 116 ms: 1.30x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| mako                       | 11.0 ms                                                | 15.0 ms: 1.36x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.40 ms: 1.49x slower                                                     |
| coverage                   | 71.4 ms                                                | 119 ms: 1.66x slower                                                      |
| telco                      | 6.53 ms                                                | 169 ms: 25.92x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.00x slower                                                              |

Benchmark hidden because not significant (3): logging_silent, pycparser, regex_dna
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261222-3.16.0a3+dev-e1c03c5-NOGIL/bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.004x slower

# HPT report

- Reliability score: 60.51% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.31x