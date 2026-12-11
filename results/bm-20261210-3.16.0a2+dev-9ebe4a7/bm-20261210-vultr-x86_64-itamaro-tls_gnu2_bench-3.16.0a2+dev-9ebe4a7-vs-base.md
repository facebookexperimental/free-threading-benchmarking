# Results vs. base

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.036x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.03x slower
- Memory change: 1.00x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 251 ms                                                                    | 261 ms: 1.04x slower                                                 |
| docutils       | 2.30 sec                                                                  | 2.32 sec: 1.01x slower                                               |
| html5lib       | 58.3 ms                                                                   | 59.5 ms: 1.02x slower                                                |
| Geometric mean | (ref)                                                                     | 1.02x slower                                                         |

Benchmark hidden because not significant (1): sphinx

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| asyncio_websockets         | 544 ms                                                                    | 543 ms: 1.00x faster                                                 |
| async_tree_io_tg           | 691 ms                                                                    | 712 ms: 1.03x slower                                                 |
| async_tree_none_tg         | 280 ms                                                                    | 290 ms: 1.04x slower                                                 |
| async_tree_memoization_tg  | 342 ms                                                                    | 354 ms: 1.04x slower                                                 |
| async_tree_io              | 663 ms                                                                    | 689 ms: 1.04x slower                                                 |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 529 ms: 1.04x slower                                                 |
| async_tree_memoization     | 334 ms                                                                    | 349 ms: 1.04x slower                                                 |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 528 ms: 1.05x slower                                                 |
| async_tree_none            | 276 ms                                                                    | 293 ms: 1.06x slower                                                 |
| coroutines                 | 22.9 ms                                                                   | 25.0 ms: 1.09x slower                                                |
| async_generators           | 228 ms                                                                    | 252 ms: 1.10x slower                                                 |
| Geometric mean             | (ref)                                                                     | 1.05x slower                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 160 ms                                                                    | 162 ms: 1.01x slower                                                 |
| float          | 71.6 ms                                                                   | 74.6 ms: 1.04x slower                                                |
| nbody          | 88.7 ms                                                                   | 98.9 ms: 1.11x slower                                                |
| Geometric mean | (ref)                                                                     | 1.06x slower                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_v8       | 21.8 ms                                                                   | 21.1 ms: 1.03x faster                                                |
| regex_dna      | 180 ms                                                                    | 176 ms: 1.03x faster                                                 |
| regex_compile  | 146 ms                                                                    | 151 ms: 1.03x slower                                                 |
| Geometric mean | (ref)                                                                     | 1.01x faster                                                         |

Benchmark hidden because not significant (1): regex_effbot

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 8.51 ms                                                                   | 8.55 ms: 1.00x slower                                                |
| unpickle_pure_python | 209 us                                                                    | 214 us: 1.03x slower                                                 |
| pickle_pure_python   | 318 us                                                                    | 328 us: 1.03x slower                                                 |
| xml_etree_parse      | 140 ms                                                                    | 146 ms: 1.04x slower                                                 |
| xml_etree_generate   | 84.1 ms                                                                   | 87.9 ms: 1.04x slower                                                |
| xml_etree_iterparse  | 88.5 ms                                                                   | 93.2 ms: 1.05x slower                                                |
| tomli_loads          | 1.78 sec                                                                  | 1.88 sec: 1.05x slower                                               |
| xml_etree_process    | 59.5 ms                                                                   | 62.8 ms: 1.05x slower                                                |
| json_loads           | 26.8 us                                                                   | 28.3 us: 1.06x slower                                                |
| Geometric mean       | (ref)                                                                     | 1.04x slower                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup         | 11.1 ms                                                                   | 11.4 ms: 1.02x slower                                                |
| python_startup_no_site | 7.42 ms                                                                   | 7.60 ms: 1.03x slower                                                |
| Geometric mean         | (ref)                                                                     | 1.02x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                   | 11.3 ms: 1.02x slower                                                |
| django_template | 35.4 ms                                                                   | 37.2 ms: 1.05x slower                                                |
| Geometric mean  | (ref)                                                                     | 1.03x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| gc_traversal               | 3.78 ms                                                                   | 3.63 ms: 1.04x faster                                                |
| regex_v8                   | 21.8 ms                                                                   | 21.1 ms: 1.03x faster                                                |
| regex_dna                  | 180 ms                                                                    | 176 ms: 1.03x faster                                                 |
| create_gc_cycles           | 1.62 ms                                                                   | 1.61 ms: 1.01x faster                                                |
| asyncio_websockets         | 544 ms                                                                    | 543 ms: 1.00x faster                                                 |
| many_optionals             | 883 us                                                                    | 886 us: 1.00x slower                                                 |
| connected_components       | 391 ms                                                                    | 392 ms: 1.00x slower                                                 |
| json_dumps                 | 8.51 ms                                                                   | 8.55 ms: 1.00x slower                                                |
| sympy_sum                  | 156 ms                                                                    | 158 ms: 1.01x slower                                                 |
| docutils                   | 2.30 sec                                                                  | 2.32 sec: 1.01x slower                                               |
| pycparser                  | 1.16 sec                                                                  | 1.17 sec: 1.01x slower                                               |
| pidigits                   | 160 ms                                                                    | 162 ms: 1.01x slower                                                 |
| bench_thread_pool          | 1.34 ms                                                                   | 1.36 ms: 1.01x slower                                                |
| sympy_integrate            | 18.9 ms                                                                   | 19.2 ms: 1.02x slower                                                |
| mako                       | 11.2 ms                                                                   | 11.3 ms: 1.02x slower                                                |
| go                         | 106 ms                                                                    | 108 ms: 1.02x slower                                                 |
| generators                 | 27.9 ms                                                                   | 28.4 ms: 1.02x slower                                                |
| python_startup             | 11.1 ms                                                                   | 11.4 ms: 1.02x slower                                                |
| html5lib                   | 58.3 ms                                                                   | 59.5 ms: 1.02x slower                                                |
| deltablue                  | 3.28 ms                                                                   | 3.36 ms: 1.02x slower                                                |
| telco                      | 155 ms                                                                    | 159 ms: 1.02x slower                                                 |
| sqlglot_v2_transpile       | 1.44 ms                                                                   | 1.48 ms: 1.02x slower                                                |
| richards                   | 43.5 ms                                                                   | 44.6 ms: 1.02x slower                                                |
| python_startup_no_site     | 7.42 ms                                                                   | 7.60 ms: 1.03x slower                                                |
| unpickle_pure_python       | 209 us                                                                    | 214 us: 1.03x slower                                                 |
| richards_super             | 49.7 ms                                                                   | 51.0 ms: 1.03x slower                                                |
| scimark_lu                 | 109 ms                                                                    | 112 ms: 1.03x slower                                                 |
| raytrace                   | 257 ms                                                                    | 265 ms: 1.03x slower                                                 |
| async_tree_io_tg           | 691 ms                                                                    | 712 ms: 1.03x slower                                                 |
| pylint                     | 107 ms                                                                    | 110 ms: 1.03x slower                                                 |
| sqlglot_v2_parse           | 1.14 ms                                                                   | 1.18 ms: 1.03x slower                                                |
| json                       | 4.91 ms                                                                   | 5.07 ms: 1.03x slower                                                |
| subparsers                 | 8.69 ms                                                                   | 8.98 ms: 1.03x slower                                                |
| pickle_pure_python         | 318 us                                                                    | 328 us: 1.03x slower                                                 |
| logging_format             | 6.63 us                                                                   | 6.86 us: 1.03x slower                                                |
| hexiom                     | 5.70 ms                                                                   | 5.90 ms: 1.03x slower                                                |
| regex_compile              | 146 ms                                                                    | 151 ms: 1.03x slower                                                 |
| deepcopy_memo              | 27.4 us                                                                   | 28.3 us: 1.03x slower                                                |
| meteor_contest             | 102 ms                                                                    | 105 ms: 1.04x slower                                                 |
| sympy_str                  | 272 ms                                                                    | 282 ms: 1.04x slower                                                 |
| async_tree_none_tg         | 280 ms                                                                    | 290 ms: 1.04x slower                                                 |
| logging_silent             | 97.6 ns                                                                   | 101 ns: 1.04x slower                                                 |
| async_tree_memoization_tg  | 342 ms                                                                    | 354 ms: 1.04x slower                                                 |
| pathlib                    | 17.6 ms                                                                   | 18.3 ms: 1.04x slower                                                |
| async_tree_io              | 663 ms                                                                    | 689 ms: 1.04x slower                                                 |
| dulwich_log                | 64.8 ms                                                                   | 67.3 ms: 1.04x slower                                                |
| 2to3                       | 251 ms                                                                    | 261 ms: 1.04x slower                                                 |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 529 ms: 1.04x slower                                                 |
| logging_simple             | 6.02 us                                                                   | 6.26 us: 1.04x slower                                                |
| float                      | 71.6 ms                                                                   | 74.6 ms: 1.04x slower                                                |
| xml_etree_parse            | 140 ms                                                                    | 146 ms: 1.04x slower                                                 |
| async_tree_memoization     | 334 ms                                                                    | 349 ms: 1.04x slower                                                 |
| xml_etree_generate         | 84.1 ms                                                                   | 87.9 ms: 1.04x slower                                                |
| scimark_monte_carlo        | 61.0 ms                                                                   | 63.9 ms: 1.05x slower                                                |
| sympy_expand               | 463 ms                                                                    | 485 ms: 1.05x slower                                                 |
| pyflate                    | 397 ms                                                                    | 417 ms: 1.05x slower                                                 |
| pprint_pformat             | 1.41 sec                                                                  | 1.48 sec: 1.05x slower                                               |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 528 ms: 1.05x slower                                                 |
| django_template            | 35.4 ms                                                                   | 37.2 ms: 1.05x slower                                                |
| chaos                      | 55.2 ms                                                                   | 58.1 ms: 1.05x slower                                                |
| xml_etree_iterparse        | 88.5 ms                                                                   | 93.2 ms: 1.05x slower                                                |
| scimark_sor                | 108 ms                                                                    | 113 ms: 1.05x slower                                                 |
| tomli_loads                | 1.78 sec                                                                  | 1.88 sec: 1.05x slower                                               |
| xml_etree_process          | 59.5 ms                                                                   | 62.8 ms: 1.05x slower                                                |
| scimark_sparse_mat_mult    | 4.22 ms                                                                   | 4.45 ms: 1.05x slower                                                |
| typing_runtime_protocols   | 105 us                                                                    | 111 us: 1.06x slower                                                 |
| crypto_pyaes               | 67.2 ms                                                                   | 71.0 ms: 1.06x slower                                                |
| coverage                   | 84.6 ms                                                                   | 89.4 ms: 1.06x slower                                                |
| json_loads                 | 26.8 us                                                                   | 28.3 us: 1.06x slower                                                |
| pprint_safe_repr           | 692 ms                                                                    | 732 ms: 1.06x slower                                                 |
| async_tree_none            | 276 ms                                                                    | 293 ms: 1.06x slower                                                 |
| sqlglot_v2_optimize        | 47.5 ms                                                                   | 50.4 ms: 1.06x slower                                                |
| comprehensions             | 15.8 us                                                                   | 16.7 us: 1.06x slower                                                |
| mdp                        | 1.13 sec                                                                  | 1.20 sec: 1.06x slower                                               |
| thrift                     | 779 us                                                                    | 833 us: 1.07x slower                                                 |
| nqueens                    | 74.8 ms                                                                   | 80.0 ms: 1.07x slower                                                |
| bpe_tokeniser              | 4.04 sec                                                                  | 4.33 sec: 1.07x slower                                               |
| deepcopy                   | 229 us                                                                    | 246 us: 1.08x slower                                                 |
| sqlglot_v2_normalize       | 95.0 ms                                                                   | 103 ms: 1.08x slower                                                 |
| sqlite_synth               | 2.10 us                                                                   | 2.27 us: 1.08x slower                                                |
| coroutines                 | 22.9 ms                                                                   | 25.0 ms: 1.09x slower                                                |
| fannkuch                   | 373 ms                                                                    | 407 ms: 1.09x slower                                                 |
| deepcopy_reduce            | 2.58 us                                                                   | 2.82 us: 1.09x slower                                                |
| scimark_fft                | 291 ms                                                                    | 319 ms: 1.09x slower                                                 |
| spectral_norm              | 91.5 ms                                                                   | 101 ms: 1.10x slower                                                 |
| async_generators           | 228 ms                                                                    | 252 ms: 1.10x slower                                                 |
| nbody                      | 88.7 ms                                                                   | 98.9 ms: 1.11x slower                                                |
| Geometric mean             | (ref)                                                                     | 1.04x slower                                                         |

Benchmark hidden because not significant (5): regex_effbot, shortest_path, k_core, sphinx, bench_mp_pool

- Geometric mean (including insignificant results): 1.036x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.03x
- 95% likely to have a slowdown of 1.03x
- 99% likely to have a slowdown of 1.03x

# Memory
- memory change: 1.00x