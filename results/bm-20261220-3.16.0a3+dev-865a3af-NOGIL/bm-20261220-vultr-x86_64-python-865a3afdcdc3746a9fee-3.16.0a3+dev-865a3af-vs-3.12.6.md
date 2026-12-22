# Results vs. 3.12.6

- fork: python
- ref: 865a3afdcdc3746a9fee
- machine: linux-x86_64
- commit hash: 865a3af
- commit date: 2026-12-20
- overall geometric mean: 1.001x slower
- HPT reliability: 55.64%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 285 ms: 1.08x slower                                                      |
| docutils       | 2.64 sec                                               | 2.74 sec: 1.04x slower                                                    |
| html5lib       | 63.6 ms                                                | 66.9 ms: 1.05x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 698 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 715 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 393 ms: 1.43x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 398 ms: 1.40x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 330 ms: 1.35x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 555 ms: 1.29x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 563 ms: 1.28x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 24.8 ms: 1.04x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.31x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 164 ms: 1.12x faster                                                      |
| float          | 80.8 ms                                                | 82.9 ms: 1.03x slower                                                     |
| nbody          | 89.3 ms                                                | 114 ms: 1.27x slower                                                      |
| Geometric mean | (ref)                                                  | 1.05x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.82 ms: 1.12x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.4 ms: 1.01x faster                                                     |
| regex_dna      | 168 ms                                                 | 175 ms: 1.04x slower                                                      |
| regex_compile  | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| Geometric mean | (ref)                                                  | 1.02x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.30 ms: 1.11x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 94.6 ms: 1.02x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 232 us: 1.05x slower                                                      |
| json_loads           | 26.5 us                                                | 28.7 us: 1.08x slower                                                     |
| xml_etree_generate   | 85.2 ms                                                | 95.3 ms: 1.12x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 347 us: 1.13x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.30x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 39.8 ms: 1.15x slower                                                     |
| mako            | 11.0 ms                                                | 15.1 ms: 1.37x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.26x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.80x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.28 sec: 1.90x faster                                                    |
| gc_traversal               | 3.46 ms                                                | 1.83 ms: 1.89x faster                                                     |
| bench_mp_pool              | 10.8 ms                                                | 6.50 ms: 1.66x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 698 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 715 ms: 1.52x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 393 ms: 1.43x faster                                                      |
| async_tree_none            | 464 ms                                                 | 329 ms: 1.41x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 398 ms: 1.40x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 120 us: 1.36x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 330 ms: 1.35x faster                                                      |
| deepcopy                   | 352 us                                                 | 266 us: 1.32x faster                                                      |
| async_generators           | 384 ms                                                 | 291 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 555 ms: 1.29x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 563 ms: 1.28x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.8 us: 1.23x faster                                                     |
| pathlib                    | 21.5 ms                                                | 18.0 ms: 1.20x faster                                                     |
| go                         | 139 ms                                                 | 119 ms: 1.17x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 4.05 sec: 1.17x faster                                                    |
| scimark_fft                | 342 ms                                                 | 297 ms: 1.15x faster                                                      |
| comprehensions             | 19.8 us                                                | 17.5 us: 1.13x faster                                                     |
| pidigits                   | 184 ms                                                 | 164 ms: 1.12x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.82 ms: 1.12x faster                                                     |
| scimark_sor                | 130 ms                                                 | 116 ms: 1.12x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.30 ms: 1.11x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 71.7 ms: 1.10x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.00 us: 1.10x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                    |
| spectral_norm              | 110 ms                                                 | 102 ms: 1.08x faster                                                      |
| deepcopy_reduce            | 3.08 us                                                | 2.92 us: 1.05x faster                                                     |
| chaos                      | 62.8 ms                                                | 60.5 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| logging_silent             | 109 ns                                                 | 106 ns: 1.03x faster                                                      |
| raytrace                   | 299 ms                                                 | 291 ms: 1.03x faster                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.29 ms: 1.02x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 94.6 ms: 1.02x faster                                                     |
| pyflate                    | 448 ms                                                 | 438 ms: 1.02x faster                                                      |
| regex_v8                   | 20.6 ms                                                | 20.4 ms: 1.01x faster                                                     |
| json                       | 5.02 ms                                                | 5.07 ms: 1.01x slower                                                     |
| scimark_lu                 | 114 ms                                                 | 116 ms: 1.02x slower                                                      |
| float                      | 80.8 ms                                                | 82.9 ms: 1.03x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| coroutines                 | 23.9 ms                                                | 24.8 ms: 1.04x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 770 ms: 1.04x slower                                                      |
| docutils                   | 2.64 sec                                               | 2.74 sec: 1.04x slower                                                    |
| hexiom                     | 6.17 ms                                                | 6.41 ms: 1.04x slower                                                     |
| generators                 | 32.2 ms                                                | 33.6 ms: 1.04x slower                                                     |
| deltablue                  | 3.45 ms                                                | 3.59 ms: 1.04x slower                                                     |
| regex_dna                  | 168 ms                                                 | 175 ms: 1.04x slower                                                      |
| logging_simple             | 6.63 us                                                | 6.94 us: 1.05x slower                                                     |
| logging_format             | 7.35 us                                                | 7.69 us: 1.05x slower                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.60 sec: 1.05x slower                                                    |
| html5lib                   | 63.6 ms                                                | 66.9 ms: 1.05x slower                                                     |
| unpickle_pure_python       | 221 us                                                 | 232 us: 1.05x slower                                                      |
| sympy_integrate            | 20.5 ms                                                | 21.6 ms: 1.05x slower                                                     |
| sympy_str                  | 292 ms                                                 | 311 ms: 1.07x slower                                                      |
| nqueens                    | 80.1 ms                                                | 86.0 ms: 1.07x slower                                                     |
| sympy_sum                  | 166 ms                                                 | 178 ms: 1.08x slower                                                      |
| json_loads                 | 26.5 us                                                | 28.7 us: 1.08x slower                                                     |
| 2to3                       | 264 ms                                                 | 285 ms: 1.08x slower                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 74.8 ms: 1.09x slower                                                     |
| sympy_expand               | 468 ms                                                 | 523 ms: 1.12x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 95.3 ms: 1.12x slower                                                     |
| richards                   | 45.9 ms                                                | 51.9 ms: 1.13x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 347 us: 1.13x slower                                                      |
| richards_super             | 51.9 ms                                                | 59.5 ms: 1.15x slower                                                     |
| django_template            | 34.7 ms                                                | 39.8 ms: 1.15x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 88.1 ms: 1.15x slower                                                     |
| regex_compile              | 142 ms                                                 | 165 ms: 1.16x slower                                                      |
| thrift                     | 791 us                                                 | 918 us: 1.16x slower                                                      |
| meteor_contest             | 104 ms                                                 | 122 ms: 1.18x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 72.1 ms: 1.22x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.35 ms: 1.24x slower                                                     |
| fannkuch                   | 372 ms                                                 | 464 ms: 1.25x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 8.93 ms: 1.25x slower                                                     |
| nbody                      | 89.3 ms                                                | 114 ms: 1.27x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| mako                       | 11.0 ms                                                | 15.1 ms: 1.37x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.40 ms: 1.49x slower                                                     |
| coverage                   | 71.4 ms                                                | 118 ms: 1.65x slower                                                      |
| telco                      | 6.53 ms                                                | 169 ms: 25.83x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.00x faster                                                              |

Benchmark hidden because not significant (1): pycparser
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261220-3.16.0a3+dev-865a3af-NOGIL/bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.001x slower

# HPT report

- Reliability score: 55.64% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.31x