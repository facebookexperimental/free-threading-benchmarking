# Results vs. 3.12.6

- fork: python
- ref: 9c9af0be82e3e537bb0b
- machine: linux-x86_64
- commit hash: 9c9af0b
- commit date: 2026-12-27
- overall geometric mean: 1.002x faster
- HPT reliability: 63.73%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 287 ms: 1.09x slower                                                      |
| docutils       | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| html5lib       | 63.6 ms                                                | 66.7 ms: 1.05x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 712 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 389 ms: 1.44x faster                                                      |
| async_tree_none            | 464 ms                                                 | 328 ms: 1.42x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 397 ms: 1.40x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 329 ms: 1.36x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 562 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 560 ms: 1.28x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 501 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 25.2 ms: 1.05x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.31x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 160 ms: 1.15x faster                                                      |
| float          | 80.8 ms                                                | 83.3 ms: 1.03x slower                                                     |
| nbody          | 89.3 ms                                                | 117 ms: 1.31x slower                                                      |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.74 ms: 1.16x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.2 ms: 1.02x faster                                                     |
| regex_dna      | 168 ms                                                 | 167 ms: 1.01x faster                                                      |
| regex_compile  | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| Geometric mean | (ref)                                                  | 1.01x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.33 ms: 1.11x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 95.1 ms: 1.02x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 232 us: 1.05x slower                                                      |
| json_loads           | 26.5 us                                                | 29.2 us: 1.10x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 345 us: 1.12x slower                                                      |
| xml_etree_generate   | 85.2 ms                                                | 95.6 ms: 1.12x slower                                                     |
| xml_etree_process    | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.30x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 40.0 ms: 1.15x slower                                                     |
| mako            | 11.0 ms                                                | 15.1 ms: 1.37x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.26x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.79x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.24 sec: 1.95x faster                                                    |
| gc_traversal               | 3.46 ms                                                | 1.82 ms: 1.89x faster                                                     |
| bench_mp_pool              | 10.8 ms                                                | 6.52 ms: 1.65x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 712 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 389 ms: 1.44x faster                                                      |
| async_tree_none            | 464 ms                                                 | 328 ms: 1.42x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 397 ms: 1.40x faster                                                      |
| scimark_fft                | 342 ms                                                 | 248 ms: 1.38x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 329 ms: 1.36x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 121 us: 1.35x faster                                                      |
| deepcopy                   | 352 us                                                 | 266 us: 1.32x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 562 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 560 ms: 1.28x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.5 us: 1.24x faster                                                     |
| pathlib                    | 21.5 ms                                                | 18.2 ms: 1.19x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.04 sec: 1.17x faster                                                    |
| go                         | 139 ms                                                 | 120 ms: 1.16x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.74 ms: 1.16x faster                                                     |
| pidigits                   | 184 ms                                                 | 160 ms: 1.15x faster                                                      |
| scimark_sor                | 130 ms                                                 | 113 ms: 1.14x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.33 ms: 1.11x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 1.99 us: 1.11x faster                                                     |
| comprehensions             | 19.8 us                                                | 17.9 us: 1.10x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                    |
| dulwich_log                | 78.9 ms                                                | 72.5 ms: 1.09x faster                                                     |
| spectral_norm              | 110 ms                                                 | 102 ms: 1.08x faster                                                      |
| scimark_lu                 | 114 ms                                                 | 110 ms: 1.04x faster                                                      |
| chaos                      | 62.8 ms                                                | 60.6 ms: 1.04x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.98 us: 1.03x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 501 ms: 1.03x faster                                                      |
| pyflate                    | 448 ms                                                 | 435 ms: 1.03x faster                                                      |
| regex_v8                   | 20.6 ms                                                | 20.2 ms: 1.02x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.32 ms: 1.02x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 95.1 ms: 1.02x faster                                                     |
| raytrace                   | 299 ms                                                 | 296 ms: 1.01x faster                                                      |
| regex_dna                  | 168 ms                                                 | 167 ms: 1.01x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 70.1 ms: 1.02x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 762 ms: 1.03x slower                                                      |
| pycparser                  | 1.17 sec                                               | 1.20 sec: 1.03x slower                                                    |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| float                      | 80.8 ms                                                | 83.3 ms: 1.03x slower                                                     |
| json                       | 5.02 ms                                                | 5.18 ms: 1.03x slower                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.57 sec: 1.04x slower                                                    |
| html5lib                   | 63.6 ms                                                | 66.7 ms: 1.05x slower                                                     |
| docutils                   | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| unpickle_pure_python       | 221 us                                                 | 232 us: 1.05x slower                                                      |
| coroutines                 | 23.9 ms                                                | 25.2 ms: 1.05x slower                                                     |
| logging_simple             | 6.63 us                                                | 7.00 us: 1.06x slower                                                     |
| logging_format             | 7.35 us                                                | 7.78 us: 1.06x slower                                                     |
| generators                 | 32.2 ms                                                | 34.1 ms: 1.06x slower                                                     |
| hexiom                     | 6.17 ms                                                | 6.56 ms: 1.06x slower                                                     |
| sympy_integrate            | 20.5 ms                                                | 21.9 ms: 1.06x slower                                                     |
| sympy_str                  | 292 ms                                                 | 313 ms: 1.07x slower                                                      |
| deltablue                  | 3.45 ms                                                | 3.71 ms: 1.08x slower                                                     |
| sympy_sum                  | 166 ms                                                 | 180 ms: 1.08x slower                                                      |
| 2to3                       | 264 ms                                                 | 287 ms: 1.09x slower                                                      |
| nqueens                    | 80.1 ms                                                | 87.7 ms: 1.10x slower                                                     |
| json_loads                 | 26.5 us                                                | 29.2 us: 1.10x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 345 us: 1.12x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 95.6 ms: 1.12x slower                                                     |
| sympy_expand               | 468 ms                                                 | 525 ms: 1.12x slower                                                      |
| richards                   | 45.9 ms                                                | 51.9 ms: 1.13x slower                                                     |
| richards_super             | 51.9 ms                                                | 59.4 ms: 1.14x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 88.0 ms: 1.15x slower                                                     |
| thrift                     | 791 us                                                 | 912 us: 1.15x slower                                                      |
| django_template            | 34.7 ms                                                | 40.0 ms: 1.15x slower                                                     |
| regex_compile              | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| meteor_contest             | 104 ms                                                 | 122 ms: 1.18x slower                                                      |
| create_gc_cycles           | 1.09 ms                                                | 1.33 ms: 1.22x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| fannkuch                   | 372 ms                                                 | 463 ms: 1.24x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| nbody                      | 89.3 ms                                                | 117 ms: 1.31x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| mako                       | 11.0 ms                                                | 15.1 ms: 1.37x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.40 ms: 1.48x slower                                                     |
| coverage                   | 71.4 ms                                                | 118 ms: 1.65x slower                                                      |
| telco                      | 6.53 ms                                                | 168 ms: 25.78x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.00x faster                                                              |

Benchmark hidden because not significant (1): logging_silent
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261227-3.16.0a3+dev-9c9af0b-NOGIL/bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.002x faster

# HPT report

- Reliability score: 63.73% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.31x