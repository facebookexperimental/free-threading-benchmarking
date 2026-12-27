# Results vs. 3.12.6

- fork: python
- ref: abf6e3af0f5c16936a5d
- machine: linux-x86_64
- commit hash: abf6e3a
- commit date: 2026-12-26
- overall geometric mean: 1.105x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.06x faster
- Memory change: 1.15x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| docutils       | 2.64 sec                                               | 2.23 sec: 1.19x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| Geometric mean | (ref)                                                  | 1.11x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 337 ms: 1.65x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.63x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 663 ms: 1.63x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 694 ms: 1.60x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 280 ms: 1.59x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 518 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                      |
| coroutines                 | 23.9 ms                                                | 22.5 ms: 1.06x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.45x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 70.6 ms: 1.14x faster                                                     |
| pidigits       | 184 ms                                                 | 172 ms: 1.07x faster                                                      |
| nbody          | 89.3 ms                                                | 94.5 ms: 1.06x slower                                                     |
| Geometric mean | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.64 ms: 1.20x faster                                                     |
| regex_compile  | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| regex_dna      | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| regex_v8       | 20.6 ms                                                | 22.1 ms: 1.08x slower                                                     |
| Geometric mean | (ref)                                                  | 1.01x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.35 ms: 1.24x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.82 sec: 1.16x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 90.1 ms: 1.07x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 210 us: 1.05x faster                                                      |
| json_loads           | 26.5 us                                                | 26.0 us: 1.02x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 84.5 ms: 1.01x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 59.6 ms: 1.01x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 323 us: 1.05x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.34 ms: 1.03x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.0 ms: 1.11x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.07x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako           | 11.0 ms                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean | (ref)                                                  | 1.00x slower                                                              |

Benchmark hidden because not significant (1): django_template

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 123 ms: 2.59x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.12 sec: 2.15x faster                                                    |
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 337 ms: 1.65x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.63x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 663 ms: 1.63x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 694 ms: 1.60x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 280 ms: 1.59x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 103 us: 1.58x faster                                                      |
| deepcopy                   | 352 us                                                 | 229 us: 1.54x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 27.3 us: 1.48x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 518 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                      |
| go                         | 139 ms                                                 | 106 ms: 1.32x faster                                                      |
| comprehensions             | 19.8 us                                                | 15.9 us: 1.25x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 8.35 ms: 1.24x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.5 ms: 1.23x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.52 us: 1.22x faster                                                     |
| scimark_sor                | 130 ms                                                 | 107 ms: 1.21x faster                                                      |
| scimark_fft                | 342 ms                                                 | 283 ms: 1.21x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 65.6 ms: 1.20x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.64 ms: 1.20x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 3.98 sec: 1.19x faster                                                    |
| docutils                   | 2.64 sec                                               | 2.23 sec: 1.19x faster                                                    |
| spectral_norm              | 110 ms                                                 | 93.0 ms: 1.18x faster                                                     |
| raytrace                   | 299 ms                                                 | 255 ms: 1.17x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.82 sec: 1.16x faster                                                    |
| scimark_monte_carlo        | 68.4 ms                                                | 59.5 ms: 1.15x faster                                                     |
| pyflate                    | 448 ms                                                 | 390 ms: 1.15x faster                                                      |
| chaos                      | 62.8 ms                                                | 54.8 ms: 1.15x faster                                                     |
| float                      | 80.8 ms                                                | 70.6 ms: 1.14x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 67.9 ms: 1.13x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 3.93 ms: 1.12x faster                                                     |
| html5lib                   | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.8 ms: 1.09x faster                                                     |
| generators                 | 32.2 ms                                                | 29.5 ms: 1.09x faster                                                     |
| logging_silent             | 109 ns                                                 | 101 ns: 1.08x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.08 sec: 1.08x faster                                                    |
| hexiom                     | 6.17 ms                                                | 5.72 ms: 1.08x faster                                                     |
| nqueens                    | 80.1 ms                                                | 74.3 ms: 1.08x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 106 ms: 1.08x faster                                                      |
| xml_etree_iterparse        | 96.7 ms                                                | 90.1 ms: 1.07x faster                                                     |
| pidigits                   | 184 ms                                                 | 172 ms: 1.07x faster                                                      |
| sympy_str                  | 292 ms                                                 | 272 ms: 1.07x faster                                                      |
| logging_format             | 7.35 us                                                | 6.85 us: 1.07x faster                                                     |
| logging_simple             | 6.63 us                                                | 6.20 us: 1.07x faster                                                     |
| json                       | 5.02 ms                                                | 4.70 ms: 1.07x faster                                                     |
| sympy_sum                  | 166 ms                                                 | 155 ms: 1.07x faster                                                      |
| coroutines                 | 23.9 ms                                                | 22.5 ms: 1.06x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.43 sec: 1.06x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 700 ms: 1.06x faster                                                      |
| 2to3                       | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 210 us: 1.05x faster                                                      |
| richards                   | 45.9 ms                                                | 44.0 ms: 1.05x faster                                                     |
| deltablue                  | 3.45 ms                                                | 3.32 ms: 1.04x faster                                                     |
| richards_super             | 51.9 ms                                                | 50.2 ms: 1.03x faster                                                     |
| json_loads                 | 26.5 us                                                | 26.0 us: 1.02x faster                                                     |
| meteor_contest             | 104 ms                                                 | 102 ms: 1.02x faster                                                      |
| sympy_expand               | 468 ms                                                 | 460 ms: 1.02x faster                                                      |
| xml_etree_generate         | 85.2 ms                                                | 84.5 ms: 1.01x faster                                                     |
| fannkuch                   | 372 ms                                                 | 374 ms: 1.00x slower                                                      |
| mako                       | 11.0 ms                                                | 11.1 ms: 1.01x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 59.6 ms: 1.01x slower                                                     |
| regex_compile              | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.34 ms: 1.03x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 323 us: 1.05x slower                                                      |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| nbody                      | 89.3 ms                                                | 94.5 ms: 1.06x slower                                                     |
| regex_dna                  | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 22.1 ms: 1.08x slower                                                     |
| python_startup             | 9.93 ms                                                | 11.0 ms: 1.11x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 3.90 ms: 1.13x slower                                                     |
| coverage                   | 71.4 ms                                                | 85.9 ms: 1.20x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.38 ms: 1.27x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.34 ms: 1.42x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 222 ms: 20.58x slower                                                     |
| telco                      | 6.53 ms                                                | 155 ms: 23.77x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.06x faster                                                              |

Benchmark hidden because not significant (3): django_template, sqlite_synth, thrift
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261226-3.16.0a3+dev-abf6e3a/bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.105x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.07x
- 95% likely to have a speedup of 1.07x
- 99% likely to have a speedup of 1.06x

# Memory
- memory change: 1.15x