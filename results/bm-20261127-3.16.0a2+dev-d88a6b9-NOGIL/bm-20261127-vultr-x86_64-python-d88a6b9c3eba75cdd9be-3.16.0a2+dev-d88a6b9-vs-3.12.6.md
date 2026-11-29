# Results vs. 3.12.6

- fork: python
- ref: d88a6b9c3eba75cdd9be
- machine: linux-x86_64
- commit hash: d88a6b9
- commit date: 2026-11-27
- overall geometric mean: 1.018x slower
- HPT reliability: 58.19%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 288 ms: 1.09x slower                                                      |
| docutils       | 2.64 sec                                               | 2.80 sec: 1.06x slower                                                    |
| html5lib       | 63.6 ms                                                | 64.8 ms: 1.02x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 702 ms: 1.58x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 713 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 401 ms: 1.39x faster                                                      |
| async_tree_none            | 464 ms                                                 | 337 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 407 ms: 1.36x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 335 ms: 1.33x faster                                                      |
| async_generators           | 384 ms                                                 | 292 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 570 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 593 ms: 1.21x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 26.2 ms: 1.09x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.29x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 177 ms: 1.04x faster                                                      |
| float          | 80.8 ms                                                | 81.6 ms: 1.01x slower                                                     |
| nbody          | 89.3 ms                                                | 117 ms: 1.31x slower                                                      |
| Geometric mean | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.88 ms: 1.10x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.3 ms: 1.02x faster                                                     |
| regex_dna      | 168 ms                                                 | 177 ms: 1.06x slower                                                      |
| regex_compile  | 142 ms                                                 | 168 ms: 1.18x slower                                                      |
| Geometric mean | (ref)                                                  | 1.03x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.44 ms: 1.10x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.97 sec: 1.07x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 94.1 ms: 1.03x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 238 us: 1.08x slower                                                      |
| xml_etree_generate   | 85.2 ms                                                | 95.9 ms: 1.13x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 347 us: 1.13x slower                                                      |
| json_loads           | 26.5 us                                                | 30.4 us: 1.14x slower                                                     |
| xml_etree_process    | 59.0 ms                                                | 72.3 ms: 1.23x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.89 ms: 1.24x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.29x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 40.2 ms: 1.16x slower                                                     |
| mako            | 11.0 ms                                                | 15.9 ms: 1.44x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.29x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 115 ms: 2.78x faster                                                      |
| gc_traversal               | 3.46 ms                                                | 1.79 ms: 1.93x faster                                                     |
| mdp                        | 2.42 sec                                               | 1.30 sec: 1.87x faster                                                    |
| bench_mp_pool              | 10.8 ms                                                | 6.64 ms: 1.63x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 702 ms: 1.58x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 713 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 401 ms: 1.39x faster                                                      |
| async_tree_none            | 464 ms                                                 | 337 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 407 ms: 1.36x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 121 us: 1.35x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 335 ms: 1.33x faster                                                      |
| deepcopy                   | 352 us                                                 | 265 us: 1.33x faster                                                      |
| async_generators           | 384 ms                                                 | 292 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 570 ms: 1.27x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.4 us: 1.25x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 593 ms: 1.21x faster                                                      |
| pathlib                    | 21.5 ms                                                | 18.0 ms: 1.20x faster                                                     |
| go                         | 139 ms                                                 | 119 ms: 1.17x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 4.26 sec: 1.11x faster                                                    |
| comprehensions             | 19.8 us                                                | 17.9 us: 1.11x faster                                                     |
| scimark_sor                | 130 ms                                                 | 117 ms: 1.11x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.88 ms: 1.10x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.00 us: 1.10x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 9.44 ms: 1.10x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 72.5 ms: 1.09x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.97 sec: 1.07x faster                                                    |
| deepcopy_reduce            | 3.08 us                                                | 2.91 us: 1.06x faster                                                     |
| scimark_fft                | 342 ms                                                 | 323 ms: 1.06x faster                                                      |
| spectral_norm              | 110 ms                                                 | 105 ms: 1.05x faster                                                      |
| pidigits                   | 184 ms                                                 | 177 ms: 1.04x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| xml_etree_iterparse        | 96.7 ms                                                | 94.1 ms: 1.03x faster                                                     |
| chaos                      | 62.8 ms                                                | 61.4 ms: 1.02x faster                                                     |
| raytrace                   | 299 ms                                                 | 294 ms: 1.02x faster                                                      |
| regex_v8                   | 20.6 ms                                                | 20.3 ms: 1.02x faster                                                     |
| float                      | 80.8 ms                                                | 81.6 ms: 1.01x slower                                                     |
| html5lib                   | 63.6 ms                                                | 64.8 ms: 1.02x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| scimark_lu                 | 114 ms                                                 | 118 ms: 1.04x slower                                                      |
| generators                 | 32.2 ms                                                | 33.5 ms: 1.04x slower                                                     |
| regex_dna                  | 168 ms                                                 | 177 ms: 1.06x slower                                                      |
| hexiom                     | 6.17 ms                                                | 6.52 ms: 1.06x slower                                                     |
| deltablue                  | 3.45 ms                                                | 3.65 ms: 1.06x slower                                                     |
| docutils                   | 2.64 sec                                               | 2.80 sec: 1.06x slower                                                    |
| logging_simple             | 6.63 us                                                | 7.07 us: 1.07x slower                                                     |
| sympy_integrate            | 20.5 ms                                                | 22.0 ms: 1.07x slower                                                     |
| logging_format             | 7.35 us                                                | 7.90 us: 1.08x slower                                                     |
| unpickle_pure_python       | 221 us                                                 | 238 us: 1.08x slower                                                      |
| json                       | 5.02 ms                                                | 5.46 ms: 1.09x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 809 ms: 1.09x slower                                                      |
| nqueens                    | 80.1 ms                                                | 87.3 ms: 1.09x slower                                                     |
| sympy_sum                  | 166 ms                                                 | 182 ms: 1.09x slower                                                      |
| coroutines                 | 23.9 ms                                                | 26.2 ms: 1.09x slower                                                     |
| 2to3                       | 264 ms                                                 | 288 ms: 1.09x slower                                                      |
| sympy_str                  | 292 ms                                                 | 319 ms: 1.10x slower                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.67 sec: 1.10x slower                                                    |
| scimark_monte_carlo        | 68.4 ms                                                | 76.5 ms: 1.12x slower                                                     |
| xml_etree_generate         | 85.2 ms                                                | 95.9 ms: 1.13x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 347 us: 1.13x slower                                                      |
| richards                   | 45.9 ms                                                | 51.9 ms: 1.13x slower                                                     |
| sympy_expand               | 468 ms                                                 | 532 ms: 1.14x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 5.00 ms: 1.14x slower                                                     |
| richards_super             | 51.9 ms                                                | 59.2 ms: 1.14x slower                                                     |
| json_loads                 | 26.5 us                                                | 30.4 us: 1.14x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 88.6 ms: 1.16x slower                                                     |
| django_template            | 34.7 ms                                                | 40.2 ms: 1.16x slower                                                     |
| thrift                     | 791 us                                                 | 932 us: 1.18x slower                                                      |
| regex_compile              | 142 ms                                                 | 168 ms: 1.18x slower                                                      |
| meteor_contest             | 104 ms                                                 | 124 ms: 1.20x slower                                                      |
| create_gc_cycles           | 1.09 ms                                                | 1.32 ms: 1.21x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 72.3 ms: 1.23x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 8.89 ms: 1.24x slower                                                     |
| fannkuch                   | 372 ms                                                 | 473 ms: 1.27x slower                                                      |
| nbody                      | 89.3 ms                                                | 117 ms: 1.31x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| mako                       | 11.0 ms                                                | 15.9 ms: 1.44x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.40 ms: 1.48x slower                                                     |
| coverage                   | 71.4 ms                                                | 118 ms: 1.65x slower                                                      |
| telco                      | 6.53 ms                                                | 170 ms: 26.02x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.02x slower                                                              |

Benchmark hidden because not significant (3): pyflate, pycparser, logging_silent
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261127-3.16.0a2+dev-d88a6b9-NOGIL/bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.018x slower

# HPT report

- Reliability score: 58.19% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.31x