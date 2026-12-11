# Results vs. 3.12.6

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.026x faster
- HPT reliability: 90.86%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.16x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 267 ms: 1.01x slower                                                       |
| docutils       | 2.64 sec                                               | 2.42 sec: 1.09x faster                                                     |
| html5lib       | 63.6 ms                                                | 59.3 ms: 1.07x faster                                                      |
| Geometric mean | (ref)                                                  | 1.05x faster                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_memoization     | 555 ms                                                 | 364 ms: 1.53x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 368 ms: 1.52x faster                                                       |
| async_tree_none            | 464 ms                                                 | 305 ms: 1.52x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 712 ms: 1.52x faster                                                       |
| async_tree_io_tg           | 1.11 sec                                               | 735 ms: 1.51x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 302 ms: 1.48x faster                                                       |
| async_generators           | 384 ms                                                 | 273 ms: 1.41x faster                                                       |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 548 ms: 1.32x faster                                                       |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 544 ms: 1.31x faster                                                       |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                       |
| coroutines                 | 23.9 ms                                                | 26.1 ms: 1.09x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.34x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 176 ms: 1.05x faster                                                       |
| float          | 80.8 ms                                                | 78.2 ms: 1.03x faster                                                      |
| nbody          | 89.3 ms                                                | 109 ms: 1.22x slower                                                       |
| Geometric mean | (ref)                                                  | 1.04x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.71 ms: 1.17x faster                                                      |
| regex_dna      | 168 ms                                                 | 180 ms: 1.07x slower                                                       |
| regex_v8       | 20.6 ms                                                | 22.4 ms: 1.09x slower                                                      |
| regex_compile  | 142 ms                                                 | 156 ms: 1.09x slower                                                       |
| Geometric mean | (ref)                                                  | 1.02x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.72 ms: 1.19x faster                                                      |
| tomli_loads          | 2.11 sec                                               | 1.94 sec: 1.09x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 215 us: 1.03x faster                                                       |
| xml_etree_iterparse  | 96.7 ms                                                | 98.4 ms: 1.02x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 328 us: 1.07x slower                                                       |
| xml_etree_generate   | 85.2 ms                                                | 92.3 ms: 1.08x slower                                                      |
| xml_etree_parse      | 139 ms                                                 | 152 ms: 1.10x slower                                                       |
| json_loads           | 26.5 us                                                | 29.3 us: 1.10x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 65.6 ms: 1.11x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.02x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.71 ms: 1.08x slower                                                      |
| python_startup         | 9.93 ms                                                | 11.6 ms: 1.17x slower                                                      |
| Geometric mean         | (ref)                                                  | 1.12x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 11.4 ms: 1.03x slower                                                      |
| django_template | 34.7 ms                                                | 38.8 ms: 1.12x slower                                                      |
| Geometric mean  | (ref)                                                  | 1.07x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.80x faster                                                       |
| mdp                        | 2.42 sec                                               | 1.27 sec: 1.91x faster                                                     |
| async_tree_memoization     | 555 ms                                                 | 364 ms: 1.53x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 368 ms: 1.52x faster                                                       |
| async_tree_none            | 464 ms                                                 | 305 ms: 1.52x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 712 ms: 1.52x faster                                                       |
| async_tree_io_tg           | 1.11 sec                                               | 735 ms: 1.51x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 302 ms: 1.48x faster                                                       |
| deepcopy_memo              | 40.3 us                                                | 28.6 us: 1.41x faster                                                      |
| async_generators           | 384 ms                                                 | 273 ms: 1.41x faster                                                       |
| typing_runtime_protocols   | 163 us                                                 | 119 us: 1.37x faster                                                       |
| deepcopy                   | 352 us                                                 | 261 us: 1.35x faster                                                       |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 548 ms: 1.32x faster                                                       |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 544 ms: 1.31x faster                                                       |
| go                         | 139 ms                                                 | 107 ms: 1.30x faster                                                       |
| json_dumps                 | 10.4 ms                                                | 8.72 ms: 1.19x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 67.4 ms: 1.17x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.71 ms: 1.17x faster                                                      |
| pathlib                    | 21.5 ms                                                | 18.8 ms: 1.14x faster                                                      |
| comprehensions             | 19.8 us                                                | 17.3 us: 1.14x faster                                                      |
| generators                 | 32.2 ms                                                | 28.9 ms: 1.11x faster                                                      |
| pyflate                    | 448 ms                                                 | 409 ms: 1.10x faster                                                       |
| docutils                   | 2.64 sec                                               | 2.42 sec: 1.09x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.94 sec: 1.09x faster                                                     |
| scimark_sor                | 130 ms                                                 | 119 ms: 1.09x faster                                                       |
| html5lib                   | 63.6 ms                                                | 59.3 ms: 1.07x faster                                                      |
| logging_silent             | 109 ns                                                 | 102 ns: 1.07x faster                                                       |
| raytrace                   | 299 ms                                                 | 281 ms: 1.06x faster                                                       |
| logging_format             | 7.35 us                                                | 6.93 us: 1.06x faster                                                      |
| deepcopy_reduce            | 3.08 us                                                | 2.91 us: 1.06x faster                                                      |
| spectral_norm              | 110 ms                                                 | 105 ms: 1.05x faster                                                       |
| logging_simple             | 6.63 us                                                | 6.30 us: 1.05x faster                                                      |
| pidigits                   | 184 ms                                                 | 176 ms: 1.05x faster                                                       |
| richards                   | 45.9 ms                                                | 44.1 ms: 1.04x faster                                                      |
| crypto_pyaes               | 76.6 ms                                                | 73.9 ms: 1.04x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 66.1 ms: 1.04x faster                                                      |
| float                      | 80.8 ms                                                | 78.2 ms: 1.03x faster                                                      |
| hexiom                     | 6.17 ms                                                | 5.99 ms: 1.03x faster                                                      |
| richards_super             | 51.9 ms                                                | 50.4 ms: 1.03x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 215 us: 1.03x faster                                                       |
| sympy_integrate            | 20.5 ms                                                | 20.1 ms: 1.02x faster                                                      |
| scimark_fft                | 342 ms                                                 | 334 ms: 1.02x faster                                                       |
| bpe_tokeniser              | 4.74 sec                                               | 4.64 sec: 1.02x faster                                                     |
| chaos                      | 62.8 ms                                                | 61.7 ms: 1.02x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 167 ms: 1.01x slower                                                       |
| pprint_pformat             | 1.52 sec                                               | 1.53 sec: 1.01x slower                                                     |
| 2to3                       | 264 ms                                                 | 267 ms: 1.01x slower                                                       |
| scimark_lu                 | 114 ms                                                 | 116 ms: 1.01x slower                                                       |
| pprint_safe_repr           | 743 ms                                                 | 755 ms: 1.02x slower                                                       |
| xml_etree_iterparse        | 96.7 ms                                                | 98.4 ms: 1.02x slower                                                      |
| sympy_str                  | 292 ms                                                 | 297 ms: 1.02x slower                                                       |
| pycparser                  | 1.17 sec                                               | 1.20 sec: 1.03x slower                                                     |
| mako                       | 11.0 ms                                                | 11.4 ms: 1.03x slower                                                      |
| meteor_contest             | 104 ms                                                 | 107 ms: 1.03x slower                                                       |
| json                       | 5.02 ms                                                | 5.27 ms: 1.05x slower                                                      |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                       |
| pickle_pure_python         | 308 us                                                 | 328 us: 1.07x slower                                                       |
| nqueens                    | 80.1 ms                                                | 85.7 ms: 1.07x slower                                                      |
| regex_dna                  | 168 ms                                                 | 180 ms: 1.07x slower                                                       |
| python_startup_no_site     | 7.16 ms                                                | 7.71 ms: 1.08x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 92.3 ms: 1.08x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 22.4 ms: 1.09x slower                                                      |
| regex_compile              | 142 ms                                                 | 156 ms: 1.09x slower                                                       |
| coroutines                 | 23.9 ms                                                | 26.1 ms: 1.09x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.80 ms: 1.09x slower                                                      |
| sympy_expand               | 468 ms                                                 | 511 ms: 1.09x slower                                                       |
| xml_etree_parse            | 139 ms                                                 | 152 ms: 1.10x slower                                                       |
| thrift                     | 791 us                                                 | 869 us: 1.10x slower                                                       |
| json_loads                 | 26.5 us                                                | 29.3 us: 1.10x slower                                                      |
| gc_traversal               | 3.46 ms                                                | 3.83 ms: 1.11x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 65.6 ms: 1.11x slower                                                      |
| django_template            | 34.7 ms                                                | 38.8 ms: 1.12x slower                                                      |
| sqlite_synth               | 2.20 us                                                | 2.48 us: 1.12x slower                                                      |
| fannkuch                   | 372 ms                                                 | 426 ms: 1.14x slower                                                       |
| python_startup             | 9.93 ms                                                | 11.6 ms: 1.17x slower                                                      |
| nbody                      | 89.3 ms                                                | 109 ms: 1.22x slower                                                       |
| coverage                   | 71.4 ms                                                | 93.7 ms: 1.31x slower                                                      |
| bench_thread_pool          | 941 us                                                 | 1.39 ms: 1.48x slower                                                      |
| create_gc_cycles           | 1.09 ms                                                | 1.62 ms: 1.49x slower                                                      |
| bench_mp_pool              | 10.8 ms                                                | 267 ms: 24.68x slower                                                      |
| telco                      | 6.53 ms                                                | 164 ms: 25.14x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.02x slower                                                               |

Benchmark hidden because not significant (1): deltablue
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.026x faster

# HPT report

- Reliability score: 90.86% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.16x