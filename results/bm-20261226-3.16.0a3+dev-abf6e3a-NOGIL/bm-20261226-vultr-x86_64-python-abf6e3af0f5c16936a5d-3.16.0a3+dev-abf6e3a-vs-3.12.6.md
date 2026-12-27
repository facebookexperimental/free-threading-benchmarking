# Results vs. 3.12.6

- fork: python
- ref: abf6e3af0f5c16936a5d
- machine: linux-x86_64
- commit hash: abf6e3a
- commit date: 2026-12-26
- overall geometric mean: 1.005x slower
- HPT reliability: 56.63%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 286 ms: 1.09x slower                                                      |
| docutils       | 2.64 sec                                               | 2.75 sec: 1.04x slower                                                    |
| html5lib       | 63.6 ms                                                | 66.4 ms: 1.04x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 706 ms: 1.53x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 390 ms: 1.44x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 396 ms: 1.40x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 330 ms: 1.35x faster                                                      |
| async_generators           | 384 ms                                                 | 290 ms: 1.33x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 558 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 564 ms: 1.28x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 503 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 24.9 ms: 1.04x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.32x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 167 ms: 1.10x faster                                                      |
| float          | 80.8 ms                                                | 84.3 ms: 1.04x slower                                                     |
| nbody          | 89.3 ms                                                | 119 ms: 1.33x slower                                                      |
| Geometric mean | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.91 ms: 1.09x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.9 ms: 1.02x slower                                                     |
| regex_dna      | 168 ms                                                 | 182 ms: 1.08x slower                                                      |
| regex_compile  | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| Geometric mean | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.23 ms: 1.12x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.91 sec: 1.10x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 94.3 ms: 1.03x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 142 ms: 1.03x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 233 us: 1.06x slower                                                      |
| json_loads           | 26.5 us                                                | 29.0 us: 1.09x slower                                                     |
| xml_etree_generate   | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 347 us: 1.13x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.3 ms: 1.34x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.30x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 40.2 ms: 1.16x slower                                                     |
| mako            | 11.0 ms                                                | 14.8 ms: 1.35x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.25x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.78x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.28 sec: 1.89x faster                                                    |
| gc_traversal               | 3.46 ms                                                | 1.83 ms: 1.88x faster                                                     |
| bench_mp_pool              | 10.8 ms                                                | 6.54 ms: 1.65x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 706 ms: 1.53x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 390 ms: 1.44x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 396 ms: 1.40x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 120 us: 1.36x faster                                                      |
| deepcopy                   | 352 us                                                 | 260 us: 1.35x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 330 ms: 1.35x faster                                                      |
| async_generators           | 384 ms                                                 | 290 ms: 1.33x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 558 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 564 ms: 1.28x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.2 us: 1.25x faster                                                     |
| pathlib                    | 21.5 ms                                                | 18.1 ms: 1.19x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.05 sec: 1.17x faster                                                    |
| go                         | 139 ms                                                 | 119 ms: 1.17x faster                                                      |
| scimark_fft                | 342 ms                                                 | 301 ms: 1.13x faster                                                      |
| scimark_sor                | 130 ms                                                 | 115 ms: 1.13x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.23 ms: 1.12x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 1.98 us: 1.11x faster                                                     |
| comprehensions             | 19.8 us                                                | 17.8 us: 1.11x faster                                                     |
| pidigits                   | 184 ms                                                 | 167 ms: 1.10x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.91 sec: 1.10x faster                                                    |
| dulwich_log                | 78.9 ms                                                | 71.8 ms: 1.10x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.91 ms: 1.09x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.88 us: 1.07x faster                                                     |
| spectral_norm              | 110 ms                                                 | 105 ms: 1.05x faster                                                      |
| chaos                      | 62.8 ms                                                | 60.5 ms: 1.04x faster                                                     |
| logging_silent             | 109 ns                                                 | 105 ns: 1.03x faster                                                      |
| pyflate                    | 448 ms                                                 | 435 ms: 1.03x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 503 ms: 1.03x faster                                                      |
| xml_etree_iterparse        | 96.7 ms                                                | 94.3 ms: 1.03x faster                                                     |
| raytrace                   | 299 ms                                                 | 296 ms: 1.01x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.16 sec: 1.00x faster                                                    |
| regex_v8                   | 20.6 ms                                                | 20.9 ms: 1.02x slower                                                     |
| json                       | 5.02 ms                                                | 5.13 ms: 1.02x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 142 ms: 1.03x slower                                                      |
| pprint_safe_repr           | 743 ms                                                 | 766 ms: 1.03x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.54 ms: 1.03x slower                                                     |
| coroutines                 | 23.9 ms                                                | 24.9 ms: 1.04x slower                                                     |
| docutils                   | 2.64 sec                                               | 2.75 sec: 1.04x slower                                                    |
| pprint_pformat             | 1.52 sec                                               | 1.58 sec: 1.04x slower                                                    |
| float                      | 80.8 ms                                                | 84.3 ms: 1.04x slower                                                     |
| html5lib                   | 63.6 ms                                                | 66.4 ms: 1.04x slower                                                     |
| hexiom                     | 6.17 ms                                                | 6.52 ms: 1.06x slower                                                     |
| sympy_integrate            | 20.5 ms                                                | 21.7 ms: 1.06x slower                                                     |
| unpickle_pure_python       | 221 us                                                 | 233 us: 1.06x slower                                                      |
| generators                 | 32.2 ms                                                | 34.3 ms: 1.06x slower                                                     |
| logging_simple             | 6.63 us                                                | 7.06 us: 1.06x slower                                                     |
| logging_format             | 7.35 us                                                | 7.83 us: 1.07x slower                                                     |
| sympy_str                  | 292 ms                                                 | 311 ms: 1.07x slower                                                      |
| sympy_sum                  | 166 ms                                                 | 179 ms: 1.08x slower                                                      |
| deltablue                  | 3.45 ms                                                | 3.72 ms: 1.08x slower                                                     |
| nqueens                    | 80.1 ms                                                | 86.6 ms: 1.08x slower                                                     |
| scimark_monte_carlo        | 68.4 ms                                                | 74.0 ms: 1.08x slower                                                     |
| regex_dna                  | 168 ms                                                 | 182 ms: 1.08x slower                                                      |
| 2to3                       | 264 ms                                                 | 286 ms: 1.09x slower                                                      |
| json_loads                 | 26.5 us                                                | 29.0 us: 1.09x slower                                                     |
| xml_etree_generate         | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 347 us: 1.13x slower                                                      |
| richards                   | 45.9 ms                                                | 51.9 ms: 1.13x slower                                                     |
| sympy_expand               | 468 ms                                                 | 529 ms: 1.13x slower                                                      |
| richards_super             | 51.9 ms                                                | 59.5 ms: 1.15x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 87.9 ms: 1.15x slower                                                     |
| regex_compile              | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| django_template            | 34.7 ms                                                | 40.2 ms: 1.16x slower                                                     |
| thrift                     | 791 us                                                 | 921 us: 1.16x slower                                                      |
| meteor_contest             | 104 ms                                                 | 123 ms: 1.18x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.35 ms: 1.23x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| fannkuch                   | 372 ms                                                 | 468 ms: 1.26x slower                                                      |
| nbody                      | 89.3 ms                                                | 119 ms: 1.33x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.3 ms: 1.34x slower                                                     |
| mako                       | 11.0 ms                                                | 14.8 ms: 1.35x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.40 ms: 1.49x slower                                                     |
| coverage                   | 71.4 ms                                                | 118 ms: 1.66x slower                                                      |
| telco                      | 6.53 ms                                                | 168 ms: 25.78x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.00x slower                                                              |

Benchmark hidden because not significant (1): scimark_lu
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261226-3.16.0a3+dev-abf6e3a-NOGIL/bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.005x slower

# HPT report

- Reliability score: 56.63% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.31x