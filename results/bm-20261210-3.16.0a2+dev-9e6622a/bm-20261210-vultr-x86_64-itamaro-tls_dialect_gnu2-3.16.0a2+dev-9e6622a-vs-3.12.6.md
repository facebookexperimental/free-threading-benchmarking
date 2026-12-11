# Results vs. 3.12.6

- fork: itamaro
- ref: tls_dialect_gnu2
- machine: linux-x86_64
- commit hash: 9e6622a
- commit date: 2026-12-10
- overall geometric mean: 1.109x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.07x faster
- Memory change: 1.16x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 251 ms: 1.05x faster                                                   |
| docutils       | 2.64 sec                                               | 2.28 sec: 1.16x faster                                                 |
| html5lib       | 63.6 ms                                                | 57.1 ms: 1.11x faster                                                  |
| Geometric mean | (ref)                                                  | 1.11x faster                                                           |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                   |
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                   |
| async_tree_memoization     | 555 ms                                                 | 336 ms: 1.65x faster                                                   |
| async_tree_memoization_tg  | 560 ms                                                 | 339 ms: 1.65x faster                                                   |
| async_tree_io              | 1.08 sec                                               | 660 ms: 1.64x faster                                                   |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                   |
| async_tree_none_tg         | 446 ms                                                 | 278 ms: 1.61x faster                                                   |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 510 ms: 1.42x faster                                                   |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 505 ms: 1.42x faster                                                   |
| coroutines                 | 23.9 ms                                                | 22.8 ms: 1.05x faster                                                  |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                   |
| Geometric mean             | (ref)                                                  | 1.46x faster                                                           |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 161 ms: 1.14x faster                                                   |
| float          | 80.8 ms                                                | 72.4 ms: 1.12x faster                                                  |
| Geometric mean | (ref)                                                  | 1.09x faster                                                           |

Benchmark hidden because not significant (1): nbody

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.57 ms: 1.23x faster                                                  |
| regex_compile  | 142 ms                                                 | 144 ms: 1.01x slower                                                   |
| regex_dna      | 168 ms                                                 | 171 ms: 1.02x slower                                                   |
| regex_v8       | 20.6 ms                                                | 21.4 ms: 1.04x slower                                                  |
| Geometric mean | (ref)                                                  | 1.04x faster                                                           |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.23 ms: 1.26x faster                                                  |
| tomli_loads          | 2.11 sec                                               | 1.78 sec: 1.18x faster                                                 |
| xml_etree_iterparse  | 96.7 ms                                                | 89.7 ms: 1.08x faster                                                  |
| unpickle_pure_python | 221 us                                                 | 207 us: 1.07x faster                                                   |
| xml_etree_generate   | 85.2 ms                                                | 83.8 ms: 1.02x faster                                                  |
| xml_etree_process    | 59.0 ms                                                | 59.4 ms: 1.01x slower                                                  |
| xml_etree_parse      | 139 ms                                                 | 141 ms: 1.02x slower                                                   |
| pickle_pure_python   | 308 us                                                 | 315 us: 1.02x slower                                                   |
| Geometric mean       | (ref)                                                  | 1.06x faster                                                           |

Benchmark hidden because not significant (1): json_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|------------------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                  |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                  |
| Geometric mean         | (ref)                                                  | 1.08x slower                                                           |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|-----------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 34.8 ms: 1.00x slower                                                  |
| Geometric mean  | (ref)                                                  | 1.00x slower                                                           |

Benchmark hidden because not significant (1): mako

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------------|:------------------------------------------------------:|:----------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 107 ms: 2.97x faster                                                   |
| mdp                        | 2.42 sec                                               | 1.14 sec: 2.12x faster                                                 |
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                   |
| async_tree_none            | 464 ms                                                 | 278 ms: 1.67x faster                                                   |
| async_tree_memoization     | 555 ms                                                 | 336 ms: 1.65x faster                                                   |
| async_tree_memoization_tg  | 560 ms                                                 | 339 ms: 1.65x faster                                                   |
| async_tree_io              | 1.08 sec                                               | 660 ms: 1.64x faster                                                   |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                   |
| async_tree_none_tg         | 446 ms                                                 | 278 ms: 1.61x faster                                                   |
| typing_runtime_protocols   | 163 us                                                 | 105 us: 1.55x faster                                                   |
| deepcopy                   | 352 us                                                 | 229 us: 1.53x faster                                                   |
| deepcopy_memo              | 40.3 us                                                | 26.9 us: 1.50x faster                                                  |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 510 ms: 1.42x faster                                                   |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 505 ms: 1.42x faster                                                   |
| go                         | 139 ms                                                 | 105 ms: 1.32x faster                                                   |
| comprehensions             | 19.8 us                                                | 15.8 us: 1.26x faster                                                  |
| json_dumps                 | 10.4 ms                                                | 8.23 ms: 1.26x faster                                                  |
| regex_effbot               | 3.17 ms                                                | 2.57 ms: 1.23x faster                                                  |
| deepcopy_reduce            | 3.08 us                                                | 2.53 us: 1.22x faster                                                  |
| spectral_norm              | 110 ms                                                 | 90.6 ms: 1.22x faster                                                  |
| pathlib                    | 21.5 ms                                                | 17.8 ms: 1.21x faster                                                  |
| dulwich_log                | 78.9 ms                                                | 65.3 ms: 1.21x faster                                                  |
| scimark_sor                | 130 ms                                                 | 109 ms: 1.19x faster                                                   |
| tomli_loads                | 2.11 sec                                               | 1.78 sec: 1.18x faster                                                 |
| scimark_fft                | 342 ms                                                 | 289 ms: 1.18x faster                                                   |
| raytrace                   | 299 ms                                                 | 254 ms: 1.18x faster                                                   |
| bpe_tokeniser              | 4.74 sec                                               | 4.05 sec: 1.17x faster                                                 |
| docutils                   | 2.64 sec                                               | 2.28 sec: 1.16x faster                                                 |
| pidigits                   | 184 ms                                                 | 161 ms: 1.14x faster                                                   |
| crypto_pyaes               | 76.6 ms                                                | 67.0 ms: 1.14x faster                                                  |
| generators                 | 32.2 ms                                                | 28.2 ms: 1.14x faster                                                  |
| chaos                      | 62.8 ms                                                | 55.1 ms: 1.14x faster                                                  |
| logging_silent             | 109 ns                                                 | 96.3 ns: 1.13x faster                                                  |
| scimark_monte_carlo        | 68.4 ms                                                | 60.6 ms: 1.13x faster                                                  |
| float                      | 80.8 ms                                                | 72.4 ms: 1.12x faster                                                  |
| logging_format             | 7.35 us                                                | 6.59 us: 1.11x faster                                                  |
| pyflate                    | 448 ms                                                 | 402 ms: 1.11x faster                                                   |
| html5lib                   | 63.6 ms                                                | 57.1 ms: 1.11x faster                                                  |
| scimark_lu                 | 114 ms                                                 | 103 ms: 1.10x faster                                                   |
| logging_simple             | 6.63 us                                                | 6.01 us: 1.10x faster                                                  |
| sympy_integrate            | 20.5 ms                                                | 18.8 ms: 1.09x faster                                                  |
| hexiom                     | 6.17 ms                                                | 5.66 ms: 1.09x faster                                                  |
| pprint_pformat             | 1.52 sec                                               | 1.41 sec: 1.08x faster                                                 |
| xml_etree_iterparse        | 96.7 ms                                                | 89.7 ms: 1.08x faster                                                  |
| pprint_safe_repr           | 743 ms                                                 | 690 ms: 1.08x faster                                                   |
| sympy_str                  | 292 ms                                                 | 271 ms: 1.08x faster                                                   |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.08 ms: 1.08x faster                                                  |
| sympy_sum                  | 166 ms                                                 | 155 ms: 1.07x faster                                                   |
| unpickle_pure_python       | 221 us                                                 | 207 us: 1.07x faster                                                   |
| nqueens                    | 80.1 ms                                                | 75.9 ms: 1.05x faster                                                  |
| richards                   | 45.9 ms                                                | 43.6 ms: 1.05x faster                                                  |
| 2to3                       | 264 ms                                                 | 251 ms: 1.05x faster                                                   |
| coroutines                 | 23.9 ms                                                | 22.8 ms: 1.05x faster                                                  |
| deltablue                  | 3.45 ms                                                | 3.29 ms: 1.05x faster                                                  |
| richards_super             | 51.9 ms                                                | 50.0 ms: 1.04x faster                                                  |
| json                       | 5.02 ms                                                | 4.88 ms: 1.03x faster                                                  |
| sqlite_synth               | 2.20 us                                                | 2.15 us: 1.03x faster                                                  |
| sympy_expand               | 468 ms                                                 | 460 ms: 1.02x faster                                                   |
| xml_etree_generate         | 85.2 ms                                                | 83.8 ms: 1.02x faster                                                  |
| pycparser                  | 1.17 sec                                               | 1.15 sec: 1.01x faster                                                 |
| django_template            | 34.7 ms                                                | 34.8 ms: 1.00x slower                                                  |
| xml_etree_process          | 59.0 ms                                                | 59.4 ms: 1.01x slower                                                  |
| regex_compile              | 142 ms                                                 | 144 ms: 1.01x slower                                                   |
| regex_dna                  | 168 ms                                                 | 171 ms: 1.02x slower                                                   |
| xml_etree_parse            | 139 ms                                                 | 141 ms: 1.02x slower                                                   |
| pickle_pure_python         | 308 us                                                 | 315 us: 1.02x slower                                                   |
| python_startup_no_site     | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                  |
| regex_v8                   | 20.6 ms                                                | 21.4 ms: 1.04x slower                                                  |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                   |
| gc_traversal               | 3.46 ms                                                | 3.74 ms: 1.08x slower                                                  |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                  |
| coverage                   | 71.4 ms                                                | 84.9 ms: 1.19x slower                                                  |
| bench_thread_pool          | 941 us                                                 | 1.32 ms: 1.41x slower                                                  |
| create_gc_cycles           | 1.09 ms                                                | 1.64 ms: 1.50x slower                                                  |
| telco                      | 6.53 ms                                                | 156 ms: 23.90x slower                                                  |
| bench_mp_pool              | 10.8 ms                                                | 271 ms: 25.06x slower                                                  |
| Geometric mean             | (ref)                                                  | 1.06x faster                                                           |

Benchmark hidden because not significant (6): nbody, json_loads, mako, meteor_contest, fannkuch, thrift
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9e6622a/bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.109x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.08x
- 95% likely to have a speedup of 1.07x
- 99% likely to have a speedup of 1.07x

# Memory
- memory change: 1.16x