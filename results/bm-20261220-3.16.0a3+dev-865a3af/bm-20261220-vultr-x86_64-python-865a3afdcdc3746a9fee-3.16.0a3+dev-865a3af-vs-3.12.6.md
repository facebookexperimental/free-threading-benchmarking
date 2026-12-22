# Results vs. 3.12.6

- fork: python
- ref: 865a3afdcdc3746a9fee
- machine: linux-x86_64
- commit hash: 865a3af
- commit date: 2026-12-20
- overall geometric mean: 1.101x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.06x faster
- Memory change: 1.15x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| docutils       | 2.64 sec                                               | 2.24 sec: 1.18x faster                                                    |
| html5lib       | 63.6 ms                                                | 58.7 ms: 1.08x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                      |
| async_generators           | 384 ms                                                 | 230 ms: 1.67x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 333 ms: 1.67x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 662 ms: 1.64x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 690 ms: 1.61x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 523 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 518 ms: 1.38x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.45x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 70.9 ms: 1.14x faster                                                     |
| pidigits       | 184 ms                                                 | 167 ms: 1.10x faster                                                      |
| nbody          | 89.3 ms                                                | 88.1 ms: 1.01x faster                                                     |
| Geometric mean | (ref)                                                  | 1.08x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.68 ms: 1.18x faster                                                     |
| regex_compile  | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| regex_dna      | 168 ms                                                 | 183 ms: 1.09x slower                                                      |
| regex_v8       | 20.6 ms                                                | 22.7 ms: 1.10x slower                                                     |
| Geometric mean | (ref)                                                  | 1.01x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.40 ms: 1.23x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.80 sec: 1.17x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 89.4 ms: 1.08x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 209 us: 1.05x faster                                                      |
| json_loads           | 26.5 us                                                | 25.7 us: 1.03x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 59.5 ms: 1.01x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 318 us: 1.03x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako           | 11.0 ms                                                | 10.8 ms: 1.02x faster                                                     |
| Geometric mean | (ref)                                                  | 1.01x faster                                                              |

Benchmark hidden because not significant (1): django_template

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 124 ms: 2.57x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.13 sec: 2.14x faster                                                    |
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                      |
| async_generators           | 384 ms                                                 | 230 ms: 1.67x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 333 ms: 1.67x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 662 ms: 1.64x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 690 ms: 1.61x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 105 us: 1.55x faster                                                      |
| deepcopy                   | 352 us                                                 | 230 us: 1.53x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 27.4 us: 1.47x faster                                                     |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 523 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 518 ms: 1.38x faster                                                      |
| go                         | 139 ms                                                 | 106 ms: 1.31x faster                                                      |
| comprehensions             | 19.8 us                                                | 16.0 us: 1.24x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 8.40 ms: 1.23x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.6 ms: 1.22x faster                                                     |
| spectral_norm              | 110 ms                                                 | 91.1 ms: 1.21x faster                                                     |
| scimark_sor                | 130 ms                                                 | 108 ms: 1.21x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 3.94 sec: 1.20x faster                                                    |
| deepcopy_reduce            | 3.08 us                                                | 2.57 us: 1.20x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 66.2 ms: 1.19x faster                                                     |
| scimark_fft                | 342 ms                                                 | 289 ms: 1.18x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.68 ms: 1.18x faster                                                     |
| docutils                   | 2.64 sec                                               | 2.24 sec: 1.18x faster                                                    |
| tomli_loads                | 2.11 sec                                               | 1.80 sec: 1.17x faster                                                    |
| pyflate                    | 448 ms                                                 | 383 ms: 1.17x faster                                                      |
| raytrace                   | 299 ms                                                 | 256 ms: 1.17x faster                                                      |
| crypto_pyaes               | 76.6 ms                                                | 66.6 ms: 1.15x faster                                                     |
| chaos                      | 62.8 ms                                                | 55.0 ms: 1.14x faster                                                     |
| float                      | 80.8 ms                                                | 70.9 ms: 1.14x faster                                                     |
| scimark_monte_carlo        | 68.4 ms                                                | 60.7 ms: 1.13x faster                                                     |
| generators                 | 32.2 ms                                                | 29.1 ms: 1.11x faster                                                     |
| pidigits                   | 184 ms                                                 | 167 ms: 1.10x faster                                                      |
| logging_silent             | 109 ns                                                 | 99.6 ns: 1.09x faster                                                     |
| logging_format             | 7.35 us                                                | 6.73 us: 1.09x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.9 ms: 1.09x faster                                                     |
| logging_simple             | 6.63 us                                                | 6.12 us: 1.08x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.70 ms: 1.08x faster                                                     |
| html5lib                   | 63.6 ms                                                | 58.7 ms: 1.08x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 89.4 ms: 1.08x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.41 sec: 1.07x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 693 ms: 1.07x faster                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.10 ms: 1.07x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 107 ms: 1.07x faster                                                      |
| sympy_str                  | 292 ms                                                 | 273 ms: 1.07x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 155 ms: 1.07x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.09 sec: 1.07x faster                                                    |
| nqueens                    | 80.1 ms                                                | 75.1 ms: 1.07x faster                                                     |
| unpickle_pure_python       | 221 us                                                 | 209 us: 1.05x faster                                                      |
| json                       | 5.02 ms                                                | 4.77 ms: 1.05x faster                                                     |
| 2to3                       | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| deltablue                  | 3.45 ms                                                | 3.30 ms: 1.04x faster                                                     |
| richards                   | 45.9 ms                                                | 44.1 ms: 1.04x faster                                                     |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| json_loads                 | 26.5 us                                                | 25.7 us: 1.03x faster                                                     |
| richards_super             | 51.9 ms                                                | 50.5 ms: 1.03x faster                                                     |
| meteor_contest             | 104 ms                                                 | 101 ms: 1.02x faster                                                      |
| mako                       | 11.0 ms                                                | 10.8 ms: 1.02x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| nbody                      | 89.3 ms                                                | 88.1 ms: 1.01x faster                                                     |
| thrift                     | 791 us                                                 | 784 us: 1.01x faster                                                      |
| sympy_expand               | 468 ms                                                 | 464 ms: 1.01x faster                                                      |
| fannkuch                   | 372 ms                                                 | 371 ms: 1.00x faster                                                      |
| xml_etree_process          | 59.0 ms                                                | 59.5 ms: 1.01x slower                                                     |
| regex_compile              | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| pickle_pure_python         | 308 us                                                 | 318 us: 1.03x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| regex_dna                  | 168 ms                                                 | 183 ms: 1.09x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 22.7 ms: 1.10x slower                                                     |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 4.08 ms: 1.18x slower                                                     |
| coverage                   | 71.4 ms                                                | 85.7 ms: 1.20x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.33 ms: 1.41x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.62 ms: 1.48x slower                                                     |
| telco                      | 6.53 ms                                                | 156 ms: 23.91x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 262 ms: 24.28x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.05x faster                                                              |

Benchmark hidden because not significant (2): sqlite_synth, django_template
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261220-3.16.0a3+dev-865a3af/bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.101x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.07x
- 95% likely to have a speedup of 1.07x
- 99% likely to have a speedup of 1.06x

# Memory
- memory change: 1.15x