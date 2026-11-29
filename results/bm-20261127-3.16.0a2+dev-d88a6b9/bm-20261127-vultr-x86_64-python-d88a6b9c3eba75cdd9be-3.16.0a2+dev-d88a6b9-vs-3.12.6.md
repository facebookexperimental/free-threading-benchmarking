# Results vs. 3.12.6

- fork: python
- ref: d88a6b9c3eba75cdd9be
- machine: linux-x86_64
- commit hash: d88a6b9
- commit date: 2026-11-27
- overall geometric mean: 1.094x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.04x faster
- Memory change: 1.15x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| docutils       | 2.64 sec                                               | 2.28 sec: 1.16x faster                                                    |
| html5lib       | 63.6 ms                                                | 58.6 ms: 1.09x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 223 ms: 1.72x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 332 ms: 1.67x faster                                                      |
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 659 ms: 1.64x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 692 ms: 1.60x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 279 ms: 1.60x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 508 ms: 1.41x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.46x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 71.5 ms: 1.13x faster                                                     |
| pidigits       | 184 ms                                                 | 185 ms: 1.01x slower                                                      |
| nbody          | 89.3 ms                                                | 91.5 ms: 1.03x slower                                                     |
| Geometric mean | (ref)                                                  | 1.03x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.70 ms: 1.17x faster                                                     |
| regex_compile  | 142 ms                                                 | 146 ms: 1.03x slower                                                      |
| regex_v8       | 20.6 ms                                                | 21.7 ms: 1.06x slower                                                     |
| regex_dna      | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| Geometric mean | (ref)                                                  | 1.00x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.43 ms: 1.23x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.78 sec: 1.19x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 89.7 ms: 1.08x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 214 us: 1.03x faster                                                      |
| xml_etree_generate   | 85.2 ms                                                | 84.7 ms: 1.01x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 59.6 ms: 1.01x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 313 us: 1.02x slower                                                      |
| json_loads           | 26.5 us                                                | 27.3 us: 1.03x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.34 ms: 1.02x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.0 ms: 1.10x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 35.7 ms: 1.03x slower                                                     |
| mako            | 11.0 ms                                                | 11.7 ms: 1.06x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.05x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 107 ms: 2.99x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.13 sec: 2.14x faster                                                    |
| async_generators           | 384 ms                                                 | 223 ms: 1.72x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 332 ms: 1.67x faster                                                      |
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 659 ms: 1.64x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 692 ms: 1.60x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 279 ms: 1.60x faster                                                      |
| deepcopy                   | 352 us                                                 | 228 us: 1.54x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 108 us: 1.51x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 27.5 us: 1.47x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 508 ms: 1.41x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                      |
| go                         | 139 ms                                                 | 106 ms: 1.32x faster                                                      |
| comprehensions             | 19.8 us                                                | 15.8 us: 1.26x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 8.43 ms: 1.23x faster                                                     |
| spectral_norm              | 110 ms                                                 | 89.8 ms: 1.23x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.52 us: 1.22x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.8 ms: 1.21x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 65.2 ms: 1.21x faster                                                     |
| scimark_sor                | 130 ms                                                 | 109 ms: 1.19x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.78 sec: 1.19x faster                                                    |
| regex_effbot               | 3.17 ms                                                | 2.70 ms: 1.17x faster                                                     |
| raytrace                   | 299 ms                                                 | 257 ms: 1.16x faster                                                      |
| docutils                   | 2.64 sec                                               | 2.28 sec: 1.16x faster                                                    |
| chaos                      | 62.8 ms                                                | 54.8 ms: 1.15x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 67.0 ms: 1.14x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.19 sec: 1.13x faster                                                    |
| float                      | 80.8 ms                                                | 71.5 ms: 1.13x faster                                                     |
| pyflate                    | 448 ms                                                 | 397 ms: 1.13x faster                                                      |
| generators                 | 32.2 ms                                                | 28.8 ms: 1.12x faster                                                     |
| logging_format             | 7.35 us                                                | 6.67 us: 1.10x faster                                                     |
| logging_silent             | 109 ns                                                 | 99.4 ns: 1.10x faster                                                     |
| logging_simple             | 6.63 us                                                | 6.06 us: 1.09x faster                                                     |
| html5lib                   | 63.6 ms                                                | 58.6 ms: 1.09x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 89.7 ms: 1.08x faster                                                     |
| scimark_fft                | 342 ms                                                 | 317 ms: 1.08x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 63.5 ms: 1.08x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.73 ms: 1.08x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 19.2 ms: 1.07x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.10 sec: 1.07x faster                                                    |
| nqueens                    | 80.1 ms                                                | 75.6 ms: 1.06x faster                                                     |
| sympy_sum                  | 166 ms                                                 | 158 ms: 1.05x faster                                                      |
| 2to3                       | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| sympy_str                  | 292 ms                                                 | 279 ms: 1.04x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 110 ms: 1.03x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 214 us: 1.03x faster                                                      |
| deltablue                  | 3.45 ms                                                | 3.36 ms: 1.03x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.48 sec: 1.02x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 727 ms: 1.02x faster                                                      |
| richards                   | 45.9 ms                                                | 45.1 ms: 1.02x faster                                                     |
| meteor_contest             | 104 ms                                                 | 102 ms: 1.01x faster                                                      |
| richards_super             | 51.9 ms                                                | 51.2 ms: 1.01x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.18 us: 1.01x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 84.7 ms: 1.01x faster                                                     |
| fannkuch                   | 372 ms                                                 | 373 ms: 1.00x slower                                                      |
| pidigits                   | 184 ms                                                 | 185 ms: 1.01x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 59.6 ms: 1.01x slower                                                     |
| sympy_expand               | 468 ms                                                 | 474 ms: 1.01x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| pickle_pure_python         | 308 us                                                 | 313 us: 1.02x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.34 ms: 1.02x slower                                                     |
| nbody                      | 89.3 ms                                                | 91.5 ms: 1.03x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 3.54 ms: 1.03x slower                                                     |
| regex_compile              | 142 ms                                                 | 146 ms: 1.03x slower                                                      |
| json_loads                 | 26.5 us                                                | 27.3 us: 1.03x slower                                                     |
| django_template            | 34.7 ms                                                | 35.7 ms: 1.03x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 21.7 ms: 1.06x slower                                                     |
| mako                       | 11.0 ms                                                | 11.7 ms: 1.06x slower                                                     |
| regex_dna                  | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.82 ms: 1.10x slower                                                     |
| python_startup             | 9.93 ms                                                | 11.0 ms: 1.10x slower                                                     |
| coverage                   | 71.4 ms                                                | 85.2 ms: 1.19x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.37 ms: 1.26x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.33 ms: 1.41x slower                                                     |
| telco                      | 6.53 ms                                                | 159 ms: 24.33x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 272 ms: 25.16x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.05x faster                                                              |

Benchmark hidden because not significant (2): thrift, json
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261127-3.16.0a2+dev-d88a6b9/bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.094x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.06x
- 95% likely to have a speedup of 1.05x
- 99% likely to have a speedup of 1.04x

# Memory
- memory change: 1.15x