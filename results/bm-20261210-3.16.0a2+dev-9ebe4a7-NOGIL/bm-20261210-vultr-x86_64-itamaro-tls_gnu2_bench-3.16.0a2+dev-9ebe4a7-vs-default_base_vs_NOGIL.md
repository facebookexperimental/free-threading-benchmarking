# Results vs. default_base_vs_NOGIL

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.136x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.14x slower
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 251 ms                                                                    | 297 ms: 1.18x slower                                                 |
| docutils       | 2.30 sec                                                                  | 2.85 sec: 1.24x slower                                               |
| html5lib       | 58.3 ms                                                                   | 65.1 ms: 1.12x slower                                                |
| sphinx         | 960 ms                                                                    | 1.10 sec: 1.15x slower                                               |
| Geometric mean | (ref)                                                                     | 1.17x slower                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| asyncio_websockets         | 544 ms                                                                    | 502 ms: 1.08x faster                                                 |
| async_tree_io_tg           | 691 ms                                                                    | 711 ms: 1.03x slower                                                 |
| async_tree_io              | 663 ms                                                                    | 737 ms: 1.11x slower                                                 |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 580 ms: 1.14x slower                                                 |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 585 ms: 1.17x slower                                                 |
| async_tree_memoization_tg  | 342 ms                                                                    | 409 ms: 1.20x slower                                                 |
| coroutines                 | 22.9 ms                                                                   | 27.5 ms: 1.20x slower                                                |
| async_tree_none_tg         | 280 ms                                                                    | 341 ms: 1.22x slower                                                 |
| async_tree_none            | 276 ms                                                                    | 344 ms: 1.24x slower                                                 |
| async_tree_memoization     | 334 ms                                                                    | 419 ms: 1.25x slower                                                 |
| async_generators           | 228 ms                                                                    | 308 ms: 1.35x slower                                                 |
| Geometric mean             | (ref)                                                                     | 1.16x slower                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 160 ms                                                                    | 161 ms: 1.00x slower                                                 |
| float          | 71.6 ms                                                                   | 85.9 ms: 1.20x slower                                                |
| nbody          | 88.7 ms                                                                   | 131 ms: 1.48x slower                                                 |
| Geometric mean | (ref)                                                                     | 1.21x slower                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_v8       | 21.8 ms                                                                   | 20.0 ms: 1.09x faster                                                |
| regex_dna      | 180 ms                                                                    | 173 ms: 1.04x faster                                                 |
| regex_effbot   | 2.69 ms                                                                   | 2.86 ms: 1.06x slower                                                |
| regex_compile  | 146 ms                                                                    | 172 ms: 1.18x slower                                                 |
| Geometric mean | (ref)                                                                     | 1.03x slower                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| xml_etree_parse      | 140 ms                                                                    | 146 ms: 1.04x slower                                                 |
| json_dumps           | 8.51 ms                                                                   | 9.49 ms: 1.12x slower                                                |
| xml_etree_iterparse  | 88.5 ms                                                                   | 99.5 ms: 1.12x slower                                                |
| tomli_loads          | 1.78 sec                                                                  | 2.01 sec: 1.13x slower                                               |
| unpickle_pure_python | 209 us                                                                    | 235 us: 1.13x slower                                                 |
| pickle_pure_python   | 318 us                                                                    | 359 us: 1.13x slower                                                 |
| json_loads           | 26.8 us                                                                   | 31.3 us: 1.17x slower                                                |
| xml_etree_generate   | 84.1 ms                                                                   | 101 ms: 1.21x slower                                                 |
| xml_etree_process    | 59.5 ms                                                                   | 75.0 ms: 1.26x slower                                                |
| Geometric mean       | (ref)                                                                     | 1.14x slower                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup         | 11.1 ms                                                                   | 13.6 ms: 1.22x slower                                                |
| python_startup_no_site | 7.42 ms                                                                   | 9.10 ms: 1.23x slower                                                |
| Geometric mean         | (ref)                                                                     | 1.22x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| django_template | 35.4 ms                                                                   | 42.2 ms: 1.19x slower                                                |
| mako            | 11.2 ms                                                                   | 15.4 ms: 1.38x slower                                                |
| Geometric mean  | (ref)                                                                     | 1.28x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| bench_mp_pool              | 260 ms                                                                    | 6.63 ms: 39.17x faster                                               |
| gc_traversal               | 3.78 ms                                                                   | 1.82 ms: 2.08x faster                                                |
| create_gc_cycles           | 1.62 ms                                                                   | 1.34 ms: 1.21x faster                                                |
| regex_v8                   | 21.8 ms                                                                   | 20.0 ms: 1.09x faster                                                |
| asyncio_websockets         | 544 ms                                                                    | 502 ms: 1.08x faster                                                 |
| regex_dna                  | 180 ms                                                                    | 173 ms: 1.04x faster                                                 |
| pidigits                   | 160 ms                                                                    | 161 ms: 1.00x slower                                                 |
| sqlite_synth               | 2.10 us                                                                   | 2.12 us: 1.01x slower                                                |
| async_tree_io_tg           | 691 ms                                                                    | 711 ms: 1.03x slower                                                 |
| pycparser                  | 1.16 sec                                                                  | 1.21 sec: 1.04x slower                                               |
| xml_etree_parse            | 140 ms                                                                    | 146 ms: 1.04x slower                                                 |
| bench_thread_pool          | 1.34 ms                                                                   | 1.42 ms: 1.06x slower                                                |
| pathlib                    | 17.6 ms                                                                   | 18.7 ms: 1.06x slower                                                |
| regex_effbot               | 2.69 ms                                                                   | 2.86 ms: 1.06x slower                                                |
| bpe_tokeniser              | 4.04 sec                                                                  | 4.38 sec: 1.08x slower                                               |
| pylint                     | 107 ms                                                                    | 117 ms: 1.10x slower                                                 |
| telco                      | 155 ms                                                                    | 172 ms: 1.11x slower                                                 |
| k_core                     | 2.03 sec                                                                  | 2.25 sec: 1.11x slower                                               |
| async_tree_io              | 663 ms                                                                    | 737 ms: 1.11x slower                                                 |
| scimark_lu                 | 109 ms                                                                    | 121 ms: 1.11x slower                                                 |
| json_dumps                 | 8.51 ms                                                                   | 9.49 ms: 1.12x slower                                                |
| html5lib                   | 58.3 ms                                                                   | 65.1 ms: 1.12x slower                                                |
| many_optionals             | 883 us                                                                    | 989 us: 1.12x slower                                                 |
| xml_etree_iterparse        | 88.5 ms                                                                   | 99.5 ms: 1.12x slower                                                |
| tomli_loads                | 1.78 sec                                                                  | 2.01 sec: 1.13x slower                                               |
| dulwich_log                | 64.8 ms                                                                   | 72.9 ms: 1.13x slower                                                |
| unpickle_pure_python       | 209 us                                                                    | 235 us: 1.13x slower                                                 |
| pickle_pure_python         | 318 us                                                                    | 359 us: 1.13x slower                                                 |
| logging_silent             | 97.6 ns                                                                   | 111 ns: 1.13x slower                                                 |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 580 ms: 1.14x slower                                                 |
| json                       | 4.91 ms                                                                   | 5.59 ms: 1.14x slower                                                |
| pprint_safe_repr           | 692 ms                                                                    | 791 ms: 1.14x slower                                                 |
| deltablue                  | 3.28 ms                                                                   | 3.76 ms: 1.15x slower                                                |
| pyflate                    | 397 ms                                                                    | 455 ms: 1.15x slower                                                 |
| scimark_sor                | 108 ms                                                                    | 124 ms: 1.15x slower                                                 |
| go                         | 106 ms                                                                    | 122 ms: 1.15x slower                                                 |
| sphinx                     | 960 ms                                                                    | 1.10 sec: 1.15x slower                                               |
| pprint_pformat             | 1.41 sec                                                                  | 1.63 sec: 1.16x slower                                               |
| hexiom                     | 5.70 ms                                                                   | 6.65 ms: 1.17x slower                                                |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 585 ms: 1.17x slower                                                 |
| comprehensions             | 15.8 us                                                                   | 18.4 us: 1.17x slower                                                |
| json_loads                 | 26.8 us                                                                   | 31.3 us: 1.17x slower                                                |
| sympy_sum                  | 156 ms                                                                    | 183 ms: 1.17x slower                                                 |
| sympy_integrate            | 18.9 ms                                                                   | 22.2 ms: 1.17x slower                                                |
| regex_compile              | 146 ms                                                                    | 172 ms: 1.18x slower                                                 |
| 2to3                       | 251 ms                                                                    | 297 ms: 1.18x slower                                                 |
| sqlglot_v2_optimize        | 47.5 ms                                                                   | 56.4 ms: 1.19x slower                                                |
| sympy_expand               | 463 ms                                                                    | 550 ms: 1.19x slower                                                 |
| logging_simple             | 6.02 us                                                                   | 7.16 us: 1.19x slower                                                |
| chaos                      | 55.2 ms                                                                   | 65.8 ms: 1.19x slower                                                |
| sympy_str                  | 272 ms                                                                    | 325 ms: 1.19x slower                                                 |
| logging_format             | 6.63 us                                                                   | 7.91 us: 1.19x slower                                                |
| django_template            | 35.4 ms                                                                   | 42.2 ms: 1.19x slower                                                |
| subparsers                 | 8.69 ms                                                                   | 10.4 ms: 1.19x slower                                                |
| scimark_fft                | 291 ms                                                                    | 348 ms: 1.19x slower                                                 |
| mdp                        | 1.13 sec                                                                  | 1.35 sec: 1.20x slower                                               |
| async_tree_memoization_tg  | 342 ms                                                                    | 409 ms: 1.20x slower                                                 |
| coroutines                 | 22.9 ms                                                                   | 27.5 ms: 1.20x slower                                                |
| float                      | 71.6 ms                                                                   | 85.9 ms: 1.20x slower                                                |
| deepcopy_reduce            | 2.58 us                                                                   | 3.10 us: 1.20x slower                                                |
| spectral_norm              | 91.5 ms                                                                   | 110 ms: 1.20x slower                                                 |
| sqlglot_v2_normalize       | 95.0 ms                                                                   | 114 ms: 1.20x slower                                                 |
| xml_etree_generate         | 84.1 ms                                                                   | 101 ms: 1.21x slower                                                 |
| nqueens                    | 74.8 ms                                                                   | 90.2 ms: 1.21x slower                                                |
| deepcopy_memo              | 27.4 us                                                                   | 33.1 us: 1.21x slower                                                |
| sqlglot_v2_transpile       | 1.44 ms                                                                   | 1.75 ms: 1.21x slower                                                |
| deepcopy                   | 229 us                                                                    | 279 us: 1.22x slower                                                 |
| async_tree_none_tg         | 280 ms                                                                    | 341 ms: 1.22x slower                                                 |
| python_startup             | 11.1 ms                                                                   | 13.6 ms: 1.22x slower                                                |
| python_startup_no_site     | 7.42 ms                                                                   | 9.10 ms: 1.23x slower                                                |
| scimark_sparse_mat_mult    | 4.22 ms                                                                   | 5.18 ms: 1.23x slower                                                |
| richards                   | 43.5 ms                                                                   | 53.5 ms: 1.23x slower                                                |
| richards_super             | 49.7 ms                                                                   | 61.1 ms: 1.23x slower                                                |
| typing_runtime_protocols   | 105 us                                                                    | 130 us: 1.23x slower                                                 |
| meteor_contest             | 102 ms                                                                    | 126 ms: 1.24x slower                                                 |
| docutils                   | 2.30 sec                                                                  | 2.85 sec: 1.24x slower                                               |
| raytrace                   | 257 ms                                                                    | 318 ms: 1.24x slower                                                 |
| connected_components       | 391 ms                                                                    | 485 ms: 1.24x slower                                                 |
| async_tree_none            | 276 ms                                                                    | 344 ms: 1.24x slower                                                 |
| generators                 | 27.9 ms                                                                   | 34.9 ms: 1.25x slower                                                |
| sqlglot_v2_parse           | 1.14 ms                                                                   | 1.43 ms: 1.25x slower                                                |
| async_tree_memoization     | 334 ms                                                                    | 419 ms: 1.25x slower                                                 |
| thrift                     | 779 us                                                                    | 980 us: 1.26x slower                                                 |
| xml_etree_process          | 59.5 ms                                                                   | 75.0 ms: 1.26x slower                                                |
| shortest_path              | 434 ms                                                                    | 548 ms: 1.26x slower                                                 |
| scimark_monte_carlo        | 61.0 ms                                                                   | 79.4 ms: 1.30x slower                                                |
| fannkuch                   | 373 ms                                                                    | 495 ms: 1.33x slower                                                 |
| async_generators           | 228 ms                                                                    | 308 ms: 1.35x slower                                                 |
| crypto_pyaes               | 67.2 ms                                                                   | 91.1 ms: 1.36x slower                                                |
| mako                       | 11.2 ms                                                                   | 15.4 ms: 1.38x slower                                                |
| coverage                   | 84.6 ms                                                                   | 124 ms: 1.47x slower                                                 |
| nbody                      | 88.7 ms                                                                   | 131 ms: 1.48x slower                                                 |
| Geometric mean             | (ref)                                                                     | 1.11x slower                                                         |

- Geometric mean (including insignificant results): 1.136x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.15x
- 95% likely to have a slowdown of 1.15x
- 99% likely to have a slowdown of 1.14x

# Memory
- memory change: 1.14x