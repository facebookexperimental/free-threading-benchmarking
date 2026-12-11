# Results vs. default_base_vs_NOGIL

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.158x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.17x slower
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 251 ms                                                                    | 301 ms: 1.20x slower                                                       |
| docutils       | 2.30 sec                                                                  | 2.86 sec: 1.25x slower                                                     |
| html5lib       | 58.3 ms                                                                   | 67.6 ms: 1.16x slower                                                      |
| sphinx         | 960 ms                                                                    | 1.11 sec: 1.16x slower                                                     |
| Geometric mean | (ref)                                                                     | 1.19x slower                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| asyncio_websockets         | 544 ms                                                                    | 502 ms: 1.08x faster                                                       |
| async_tree_io_tg           | 691 ms                                                                    | 742 ms: 1.07x slower                                                       |
| async_tree_io              | 663 ms                                                                    | 767 ms: 1.16x slower                                                       |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 594 ms: 1.17x slower                                                       |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 603 ms: 1.20x slower                                                       |
| coroutines                 | 22.9 ms                                                                   | 28.1 ms: 1.23x slower                                                      |
| async_tree_memoization_tg  | 342 ms                                                                    | 424 ms: 1.24x slower                                                       |
| async_tree_none_tg         | 280 ms                                                                    | 355 ms: 1.27x slower                                                       |
| async_tree_memoization     | 334 ms                                                                    | 433 ms: 1.30x slower                                                       |
| async_tree_none            | 276 ms                                                                    | 361 ms: 1.31x slower                                                       |
| async_generators           | 228 ms                                                                    | 329 ms: 1.44x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.20x slower                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 160 ms                                                                    | 178 ms: 1.11x slower                                                       |
| float          | 71.6 ms                                                                   | 91.5 ms: 1.28x slower                                                      |
| nbody          | 88.7 ms                                                                   | 143 ms: 1.61x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.32x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_v8       | 21.8 ms                                                                   | 20.8 ms: 1.05x faster                                                      |
| regex_dna      | 180 ms                                                                    | 177 ms: 1.02x faster                                                       |
| regex_effbot   | 2.69 ms                                                                   | 2.78 ms: 1.03x slower                                                      |
| regex_compile  | 146 ms                                                                    | 176 ms: 1.21x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.04x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| xml_etree_parse      | 140 ms                                                                    | 150 ms: 1.07x slower                                                       |
| pickle_pure_python   | 318 us                                                                    | 357 us: 1.12x slower                                                       |
| tomli_loads          | 1.78 sec                                                                  | 2.01 sec: 1.12x slower                                                     |
| unpickle_pure_python | 209 us                                                                    | 236 us: 1.13x slower                                                       |
| json_dumps           | 8.51 ms                                                                   | 9.75 ms: 1.15x slower                                                      |
| xml_etree_iterparse  | 88.5 ms                                                                   | 103 ms: 1.16x slower                                                       |
| json_loads           | 26.8 us                                                                   | 31.9 us: 1.19x slower                                                      |
| xml_etree_generate   | 84.1 ms                                                                   | 107 ms: 1.28x slower                                                       |
| xml_etree_process    | 59.5 ms                                                                   | 78.3 ms: 1.32x slower                                                      |
| Geometric mean       | (ref)                                                                     | 1.17x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup         | 11.1 ms                                                                   | 13.8 ms: 1.24x slower                                                      |
| python_startup_no_site | 7.42 ms                                                                   | 9.21 ms: 1.24x slower                                                      |
| Geometric mean         | (ref)                                                                     | 1.24x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| django_template | 35.4 ms                                                                   | 43.0 ms: 1.22x slower                                                      |
| mako            | 11.2 ms                                                                   | 15.2 ms: 1.36x slower                                                      |
| Geometric mean  | (ref)                                                                     | 1.28x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| bench_mp_pool              | 260 ms                                                                    | 6.64 ms: 39.13x faster                                                     |
| gc_traversal               | 3.78 ms                                                                   | 1.83 ms: 2.07x faster                                                      |
| create_gc_cycles           | 1.62 ms                                                                   | 1.38 ms: 1.18x faster                                                      |
| asyncio_websockets         | 544 ms                                                                    | 502 ms: 1.08x faster                                                       |
| regex_v8                   | 21.8 ms                                                                   | 20.8 ms: 1.05x faster                                                      |
| regex_dna                  | 180 ms                                                                    | 177 ms: 1.02x faster                                                       |
| regex_effbot               | 2.69 ms                                                                   | 2.78 ms: 1.03x slower                                                      |
| pycparser                  | 1.16 sec                                                                  | 1.22 sec: 1.05x slower                                                     |
| xml_etree_parse            | 140 ms                                                                    | 150 ms: 1.07x slower                                                       |
| bench_thread_pool          | 1.34 ms                                                                   | 1.43 ms: 1.07x slower                                                      |
| sqlite_synth               | 2.10 us                                                                   | 2.25 us: 1.07x slower                                                      |
| async_tree_io_tg           | 691 ms                                                                    | 742 ms: 1.07x slower                                                       |
| pathlib                    | 17.6 ms                                                                   | 19.0 ms: 1.07x slower                                                      |
| many_optionals             | 883 us                                                                    | 980 us: 1.11x slower                                                       |
| dulwich_log                | 64.8 ms                                                                   | 72.0 ms: 1.11x slower                                                      |
| pidigits                   | 160 ms                                                                    | 178 ms: 1.11x slower                                                       |
| pylint                     | 107 ms                                                                    | 119 ms: 1.11x slower                                                       |
| pickle_pure_python         | 318 us                                                                    | 357 us: 1.12x slower                                                       |
| tomli_loads                | 1.78 sec                                                                  | 2.01 sec: 1.12x slower                                                     |
| unpickle_pure_python       | 209 us                                                                    | 236 us: 1.13x slower                                                       |
| k_core                     | 2.03 sec                                                                  | 2.29 sec: 1.13x slower                                                     |
| telco                      | 155 ms                                                                    | 176 ms: 1.13x slower                                                       |
| json_dumps                 | 8.51 ms                                                                   | 9.75 ms: 1.15x slower                                                      |
| go                         | 106 ms                                                                    | 121 ms: 1.15x slower                                                       |
| logging_silent             | 97.6 ns                                                                   | 112 ns: 1.15x slower                                                       |
| bpe_tokeniser              | 4.04 sec                                                                  | 4.67 sec: 1.15x slower                                                     |
| async_tree_io              | 663 ms                                                                    | 767 ms: 1.16x slower                                                       |
| deltablue                  | 3.28 ms                                                                   | 3.80 ms: 1.16x slower                                                      |
| xml_etree_iterparse        | 88.5 ms                                                                   | 103 ms: 1.16x slower                                                       |
| html5lib                   | 58.3 ms                                                                   | 67.6 ms: 1.16x slower                                                      |
| sphinx                     | 960 ms                                                                    | 1.11 sec: 1.16x slower                                                     |
| scimark_lu                 | 109 ms                                                                    | 127 ms: 1.16x slower                                                       |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 594 ms: 1.17x slower                                                       |
| json                       | 4.91 ms                                                                   | 5.72 ms: 1.17x slower                                                      |
| pyflate                    | 397 ms                                                                    | 464 ms: 1.17x slower                                                       |
| pprint_safe_repr           | 692 ms                                                                    | 814 ms: 1.18x slower                                                       |
| scimark_sor                | 108 ms                                                                    | 127 ms: 1.18x slower                                                       |
| json_loads                 | 26.8 us                                                                   | 31.9 us: 1.19x slower                                                      |
| pprint_pformat             | 1.41 sec                                                                  | 1.69 sec: 1.20x slower                                                     |
| 2to3                       | 251 ms                                                                    | 301 ms: 1.20x slower                                                       |
| sympy_integrate            | 18.9 ms                                                                   | 22.7 ms: 1.20x slower                                                      |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 603 ms: 1.20x slower                                                       |
| hexiom                     | 5.70 ms                                                                   | 6.85 ms: 1.20x slower                                                      |
| regex_compile              | 146 ms                                                                    | 176 ms: 1.21x slower                                                       |
| subparsers                 | 8.69 ms                                                                   | 10.5 ms: 1.21x slower                                                      |
| sympy_sum                  | 156 ms                                                                    | 189 ms: 1.21x slower                                                       |
| comprehensions             | 15.8 us                                                                   | 19.1 us: 1.21x slower                                                      |
| django_template            | 35.4 ms                                                                   | 43.0 ms: 1.22x slower                                                      |
| sqlglot_v2_optimize        | 47.5 ms                                                                   | 58.0 ms: 1.22x slower                                                      |
| sympy_str                  | 272 ms                                                                    | 333 ms: 1.22x slower                                                       |
| coroutines                 | 22.9 ms                                                                   | 28.1 ms: 1.23x slower                                                      |
| logging_format             | 6.63 us                                                                   | 8.15 us: 1.23x slower                                                      |
| mdp                        | 1.13 sec                                                                  | 1.38 sec: 1.23x slower                                                     |
| sympy_expand               | 463 ms                                                                    | 569 ms: 1.23x slower                                                       |
| richards                   | 43.5 ms                                                                   | 53.5 ms: 1.23x slower                                                      |
| logging_simple             | 6.02 us                                                                   | 7.40 us: 1.23x slower                                                      |
| deepcopy_memo              | 27.4 us                                                                   | 33.7 us: 1.23x slower                                                      |
| scimark_fft                | 291 ms                                                                    | 359 ms: 1.23x slower                                                       |
| chaos                      | 55.2 ms                                                                   | 68.1 ms: 1.23x slower                                                      |
| sqlglot_v2_transpile       | 1.44 ms                                                                   | 1.78 ms: 1.23x slower                                                      |
| python_startup             | 11.1 ms                                                                   | 13.8 ms: 1.24x slower                                                      |
| richards_super             | 49.7 ms                                                                   | 61.5 ms: 1.24x slower                                                      |
| async_tree_memoization_tg  | 342 ms                                                                    | 424 ms: 1.24x slower                                                       |
| python_startup_no_site     | 7.42 ms                                                                   | 9.21 ms: 1.24x slower                                                      |
| deepcopy_reduce            | 2.58 us                                                                   | 3.21 us: 1.24x slower                                                      |
| docutils                   | 2.30 sec                                                                  | 2.86 sec: 1.25x slower                                                     |
| connected_components       | 391 ms                                                                    | 487 ms: 1.25x slower                                                       |
| sqlglot_v2_normalize       | 95.0 ms                                                                   | 119 ms: 1.25x slower                                                       |
| deepcopy                   | 229 us                                                                    | 287 us: 1.25x slower                                                       |
| raytrace                   | 257 ms                                                                    | 323 ms: 1.25x slower                                                       |
| scimark_sparse_mat_mult    | 4.22 ms                                                                   | 5.30 ms: 1.26x slower                                                      |
| shortest_path              | 434 ms                                                                    | 547 ms: 1.26x slower                                                       |
| async_tree_none_tg         | 280 ms                                                                    | 355 ms: 1.27x slower                                                       |
| spectral_norm              | 91.5 ms                                                                   | 117 ms: 1.27x slower                                                       |
| xml_etree_generate         | 84.1 ms                                                                   | 107 ms: 1.28x slower                                                       |
| nqueens                    | 74.8 ms                                                                   | 95.5 ms: 1.28x slower                                                      |
| sqlglot_v2_parse           | 1.14 ms                                                                   | 1.45 ms: 1.28x slower                                                      |
| typing_runtime_protocols   | 105 us                                                                    | 134 us: 1.28x slower                                                       |
| float                      | 71.6 ms                                                                   | 91.5 ms: 1.28x slower                                                      |
| generators                 | 27.9 ms                                                                   | 35.8 ms: 1.28x slower                                                      |
| thrift                     | 779 us                                                                    | 1.00 ms: 1.29x slower                                                      |
| meteor_contest             | 102 ms                                                                    | 131 ms: 1.29x slower                                                       |
| async_tree_memoization     | 334 ms                                                                    | 433 ms: 1.30x slower                                                       |
| async_tree_none            | 276 ms                                                                    | 361 ms: 1.31x slower                                                       |
| xml_etree_process          | 59.5 ms                                                                   | 78.3 ms: 1.32x slower                                                      |
| scimark_monte_carlo        | 61.0 ms                                                                   | 80.3 ms: 1.32x slower                                                      |
| mako                       | 11.2 ms                                                                   | 15.2 ms: 1.36x slower                                                      |
| crypto_pyaes               | 67.2 ms                                                                   | 94.2 ms: 1.40x slower                                                      |
| fannkuch                   | 373 ms                                                                    | 527 ms: 1.41x slower                                                       |
| async_generators           | 228 ms                                                                    | 329 ms: 1.44x slower                                                       |
| coverage                   | 84.6 ms                                                                   | 129 ms: 1.52x slower                                                       |
| nbody                      | 88.7 ms                                                                   | 143 ms: 1.61x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.14x slower                                                               |

- Geometric mean (including insignificant results): 1.158x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.19x
- 95% likely to have a slowdown of 1.18x
- 99% likely to have a slowdown of 1.17x

# Memory
- memory change: 1.14x