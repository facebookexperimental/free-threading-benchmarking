# Results vs. 3.12.6

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.069x slower
- HPT reliability: 96.64%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 301 ms: 1.14x slower                                                       |
| docutils       | 2.64 sec                                               | 2.86 sec: 1.09x slower                                                     |
| html5lib       | 63.6 ms                                                | 67.6 ms: 1.06x slower                                                      |
| Geometric mean | (ref)                                                  | 1.10x slower                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 742 ms: 1.49x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 767 ms: 1.41x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 424 ms: 1.32x faster                                                       |
| async_tree_none            | 464 ms                                                 | 361 ms: 1.29x faster                                                       |
| async_tree_memoization     | 555 ms                                                 | 433 ms: 1.28x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 355 ms: 1.26x faster                                                       |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 594 ms: 1.22x faster                                                       |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 603 ms: 1.19x faster                                                       |
| async_generators           | 384 ms                                                 | 329 ms: 1.17x faster                                                       |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                       |
| coroutines                 | 23.9 ms                                                | 28.1 ms: 1.17x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.22x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 178 ms: 1.03x faster                                                       |
| float          | 80.8 ms                                                | 91.5 ms: 1.13x slower                                                      |
| nbody          | 89.3 ms                                                | 143 ms: 1.60x slower                                                       |
| Geometric mean | (ref)                                                  | 1.21x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.78 ms: 1.14x faster                                                      |
| regex_v8       | 20.6 ms                                                | 20.8 ms: 1.01x slower                                                      |
| regex_dna      | 168 ms                                                 | 177 ms: 1.05x slower                                                       |
| regex_compile  | 142 ms                                                 | 176 ms: 1.23x slower                                                       |
| Geometric mean | (ref)                                                  | 1.04x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.75 ms: 1.06x faster                                                      |
| tomli_loads          | 2.11 sec                                               | 2.01 sec: 1.05x faster                                                     |
| xml_etree_iterparse  | 96.7 ms                                                | 103 ms: 1.06x slower                                                       |
| unpickle_pure_python | 221 us                                                 | 236 us: 1.07x slower                                                       |
| xml_etree_parse      | 139 ms                                                 | 150 ms: 1.08x slower                                                       |
| pickle_pure_python   | 308 us                                                 | 357 us: 1.16x slower                                                       |
| json_loads           | 26.5 us                                                | 31.9 us: 1.20x slower                                                      |
| xml_etree_generate   | 85.2 ms                                                | 107 ms: 1.26x slower                                                       |
| xml_etree_process    | 59.0 ms                                                | 78.3 ms: 1.33x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.11x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 9.21 ms: 1.29x slower                                                      |
| python_startup         | 9.93 ms                                                | 13.8 ms: 1.39x slower                                                      |
| Geometric mean         | (ref)                                                  | 1.34x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 43.0 ms: 1.24x slower                                                      |
| mako            | 11.0 ms                                                | 15.2 ms: 1.38x slower                                                      |
| Geometric mean  | (ref)                                                  | 1.31x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 119 ms: 2.67x faster                                                       |
| gc_traversal               | 3.46 ms                                                | 1.83 ms: 1.89x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.38 sec: 1.75x faster                                                     |
| bench_mp_pool              | 10.8 ms                                                | 6.64 ms: 1.63x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 742 ms: 1.49x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 767 ms: 1.41x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 424 ms: 1.32x faster                                                       |
| async_tree_none            | 464 ms                                                 | 361 ms: 1.29x faster                                                       |
| async_tree_memoization     | 555 ms                                                 | 433 ms: 1.28x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 355 ms: 1.26x faster                                                       |
| deepcopy                   | 352 us                                                 | 287 us: 1.23x faster                                                       |
| typing_runtime_protocols   | 163 us                                                 | 134 us: 1.22x faster                                                       |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 594 ms: 1.22x faster                                                       |
| deepcopy_memo              | 40.3 us                                                | 33.7 us: 1.20x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 603 ms: 1.19x faster                                                       |
| async_generators           | 384 ms                                                 | 329 ms: 1.17x faster                                                       |
| go                         | 139 ms                                                 | 121 ms: 1.15x faster                                                       |
| regex_effbot               | 3.17 ms                                                | 2.78 ms: 1.14x faster                                                      |
| pathlib                    | 21.5 ms                                                | 19.0 ms: 1.14x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 72.0 ms: 1.10x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.75 ms: 1.06x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 2.01 sec: 1.05x faster                                                     |
| comprehensions             | 19.8 us                                                | 19.1 us: 1.04x faster                                                      |
| pidigits                   | 184 ms                                                 | 178 ms: 1.03x faster                                                       |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                       |
| scimark_sor                | 130 ms                                                 | 127 ms: 1.02x faster                                                       |
| bpe_tokeniser              | 4.74 sec                                               | 4.67 sec: 1.01x faster                                                     |
| regex_v8                   | 20.6 ms                                                | 20.8 ms: 1.01x slower                                                      |
| sqlite_synth               | 2.20 us                                                | 2.25 us: 1.02x slower                                                      |
| logging_silent             | 109 ns                                                 | 112 ns: 1.03x slower                                                       |
| pyflate                    | 448 ms                                                 | 464 ms: 1.04x slower                                                       |
| deepcopy_reduce            | 3.08 us                                                | 3.21 us: 1.04x slower                                                      |
| pycparser                  | 1.17 sec                                               | 1.22 sec: 1.05x slower                                                     |
| scimark_fft                | 342 ms                                                 | 359 ms: 1.05x slower                                                       |
| regex_dna                  | 168 ms                                                 | 177 ms: 1.05x slower                                                       |
| spectral_norm              | 110 ms                                                 | 117 ms: 1.06x slower                                                       |
| xml_etree_iterparse        | 96.7 ms                                                | 103 ms: 1.06x slower                                                       |
| html5lib                   | 63.6 ms                                                | 67.6 ms: 1.06x slower                                                      |
| unpickle_pure_python       | 221 us                                                 | 236 us: 1.07x slower                                                       |
| raytrace                   | 299 ms                                                 | 323 ms: 1.08x slower                                                       |
| xml_etree_parse            | 139 ms                                                 | 150 ms: 1.08x slower                                                       |
| chaos                      | 62.8 ms                                                | 68.1 ms: 1.08x slower                                                      |
| docutils                   | 2.64 sec                                               | 2.86 sec: 1.09x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 814 ms: 1.10x slower                                                       |
| deltablue                  | 3.45 ms                                                | 3.80 ms: 1.10x slower                                                      |
| sympy_integrate            | 20.5 ms                                                | 22.7 ms: 1.10x slower                                                      |
| scimark_lu                 | 114 ms                                                 | 127 ms: 1.11x slower                                                       |
| logging_format             | 7.35 us                                                | 8.15 us: 1.11x slower                                                      |
| generators                 | 32.2 ms                                                | 35.8 ms: 1.11x slower                                                      |
| hexiom                     | 6.17 ms                                                | 6.85 ms: 1.11x slower                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.69 sec: 1.11x slower                                                     |
| logging_simple             | 6.63 us                                                | 7.40 us: 1.12x slower                                                      |
| float                      | 80.8 ms                                                | 91.5 ms: 1.13x slower                                                      |
| sympy_sum                  | 166 ms                                                 | 189 ms: 1.14x slower                                                       |
| json                       | 5.02 ms                                                | 5.72 ms: 1.14x slower                                                      |
| sympy_str                  | 292 ms                                                 | 333 ms: 1.14x slower                                                       |
| 2to3                       | 264 ms                                                 | 301 ms: 1.14x slower                                                       |
| pickle_pure_python         | 308 us                                                 | 357 us: 1.16x slower                                                       |
| richards                   | 45.9 ms                                                | 53.5 ms: 1.16x slower                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 80.3 ms: 1.17x slower                                                      |
| coroutines                 | 23.9 ms                                                | 28.1 ms: 1.17x slower                                                      |
| richards_super             | 51.9 ms                                                | 61.5 ms: 1.19x slower                                                      |
| nqueens                    | 80.1 ms                                                | 95.5 ms: 1.19x slower                                                      |
| json_loads                 | 26.5 us                                                | 31.9 us: 1.20x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 5.30 ms: 1.21x slower                                                      |
| sympy_expand               | 468 ms                                                 | 569 ms: 1.22x slower                                                       |
| crypto_pyaes               | 76.6 ms                                                | 94.2 ms: 1.23x slower                                                      |
| regex_compile              | 142 ms                                                 | 176 ms: 1.23x slower                                                       |
| django_template            | 34.7 ms                                                | 43.0 ms: 1.24x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 107 ms: 1.26x slower                                                       |
| create_gc_cycles           | 1.09 ms                                                | 1.38 ms: 1.26x slower                                                      |
| meteor_contest             | 104 ms                                                 | 131 ms: 1.27x slower                                                       |
| thrift                     | 791 us                                                 | 1.00 ms: 1.27x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 9.21 ms: 1.29x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 78.3 ms: 1.33x slower                                                      |
| mako                       | 11.0 ms                                                | 15.2 ms: 1.38x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.8 ms: 1.39x slower                                                      |
| fannkuch                   | 372 ms                                                 | 527 ms: 1.41x slower                                                       |
| bench_thread_pool          | 941 us                                                 | 1.43 ms: 1.52x slower                                                      |
| nbody                      | 89.3 ms                                                | 143 ms: 1.60x slower                                                       |
| coverage                   | 71.4 ms                                                | 129 ms: 1.80x slower                                                       |
| telco                      | 6.53 ms                                                | 176 ms: 27.01x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.07x slower                                                               |
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.069x slower

# HPT report

- Reliability score: 96.64% likely to be slow
- 90% likely to have a slowdown of 1.03x
- 95% likely to have a slowdown of 1.01x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.31x