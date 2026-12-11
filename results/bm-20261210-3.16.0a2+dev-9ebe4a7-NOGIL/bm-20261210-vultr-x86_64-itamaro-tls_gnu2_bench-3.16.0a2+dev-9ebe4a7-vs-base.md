# Results vs. base

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.035x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x slower
- Memory change: 1.00x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 287 ms                                                                    | 297 ms: 1.03x slower                                                 |
| docutils       | 2.76 sec                                                                  | 2.85 sec: 1.03x slower                                               |
| html5lib       | 64.5 ms                                                                   | 65.1 ms: 1.01x slower                                                |
| sphinx         | 1.07 sec                                                                  | 1.10 sec: 1.03x slower                                               |
| Geometric mean | (ref)                                                                     | 1.03x slower                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_tree_none            | 340 ms                                                                    | 344 ms: 1.01x slower                                                 |
| async_tree_memoization_tg  | 404 ms                                                                    | 409 ms: 1.01x slower                                                 |
| async_tree_cpu_io_mixed_tg | 572 ms                                                                    | 580 ms: 1.01x slower                                                 |
| async_tree_io_tg           | 700 ms                                                                    | 711 ms: 1.02x slower                                                 |
| async_tree_cpu_io_mixed    | 574 ms                                                                    | 585 ms: 1.02x slower                                                 |
| async_tree_io              | 717 ms                                                                    | 737 ms: 1.03x slower                                                 |
| async_tree_memoization     | 408 ms                                                                    | 419 ms: 1.03x slower                                                 |
| async_generators           | 290 ms                                                                    | 308 ms: 1.06x slower                                                 |
| coroutines                 | 25.2 ms                                                                   | 27.5 ms: 1.09x slower                                                |
| Geometric mean             | (ref)                                                                     | 1.03x slower                                                         |

Benchmark hidden because not significant (2): asyncio_websockets, async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 175 ms                                                                    | 161 ms: 1.09x faster                                                 |
| float          | 81.8 ms                                                                   | 85.9 ms: 1.05x slower                                                |
| nbody          | 117 ms                                                                    | 131 ms: 1.12x slower                                                 |
| Geometric mean | (ref)                                                                     | 1.03x slower                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_v8       | 20.4 ms                                                                   | 20.0 ms: 1.02x faster                                                |
| regex_dna      | 176 ms                                                                    | 173 ms: 1.02x faster                                                 |
| regex_effbot   | 2.82 ms                                                                   | 2.86 ms: 1.02x slower                                                |
| regex_compile  | 167 ms                                                                    | 172 ms: 1.03x slower                                                 |
| Geometric mean | (ref)                                                                     | 1.00x slower                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_loads           | 30.8 us                                                                   | 31.3 us: 1.02x slower                                                |
| unpickle_pure_python | 230 us                                                                    | 235 us: 1.02x slower                                                 |
| pickle_pure_python   | 350 us                                                                    | 359 us: 1.03x slower                                                 |
| xml_etree_parse      | 141 ms                                                                    | 146 ms: 1.04x slower                                                 |
| json_dumps           | 9.09 ms                                                                   | 9.49 ms: 1.04x slower                                                |
| tomli_loads          | 1.92 sec                                                                  | 2.01 sec: 1.05x slower                                               |
| xml_etree_process    | 71.6 ms                                                                   | 75.0 ms: 1.05x slower                                                |
| xml_etree_iterparse  | 93.5 ms                                                                   | 99.5 ms: 1.06x slower                                                |
| xml_etree_generate   | 94.6 ms                                                                   | 101 ms: 1.07x slower                                                 |
| Geometric mean       | (ref)                                                                     | 1.04x slower                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup         | 13.4 ms                                                                   | 13.6 ms: 1.02x slower                                                |
| python_startup_no_site | 8.88 ms                                                                   | 9.10 ms: 1.02x slower                                                |
| Geometric mean         | (ref)                                                                     | 1.02x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| mako            | 15.0 ms                                                                   | 15.4 ms: 1.03x slower                                                |
| django_template | 39.9 ms                                                                   | 42.2 ms: 1.06x slower                                                |
| Geometric mean  | (ref)                                                                     | 1.04x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits                   | 175 ms                                                                    | 161 ms: 1.09x faster                                                 |
| regex_v8                   | 20.4 ms                                                                   | 20.0 ms: 1.02x faster                                                |
| regex_dna                  | 176 ms                                                                    | 173 ms: 1.02x faster                                                 |
| create_gc_cycles           | 1.36 ms                                                                   | 1.34 ms: 1.01x faster                                                |
| deepcopy_memo              | 32.8 us                                                                   | 33.1 us: 1.01x slower                                                |
| connected_components       | 481 ms                                                                    | 485 ms: 1.01x slower                                                 |
| html5lib                   | 64.5 ms                                                                   | 65.1 ms: 1.01x slower                                                |
| k_core                     | 2.22 sec                                                                  | 2.25 sec: 1.01x slower                                               |
| bench_thread_pool          | 1.40 ms                                                                   | 1.42 ms: 1.01x slower                                                |
| many_optionals             | 977 us                                                                    | 989 us: 1.01x slower                                                 |
| async_tree_none            | 340 ms                                                                    | 344 ms: 1.01x slower                                                 |
| sympy_sum                  | 180 ms                                                                    | 183 ms: 1.01x slower                                                 |
| shortest_path              | 541 ms                                                                    | 548 ms: 1.01x slower                                                 |
| async_tree_memoization_tg  | 404 ms                                                                    | 409 ms: 1.01x slower                                                 |
| async_tree_cpu_io_mixed_tg | 572 ms                                                                    | 580 ms: 1.01x slower                                                 |
| bench_mp_pool              | 6.54 ms                                                                   | 6.63 ms: 1.01x slower                                                |
| sympy_integrate            | 21.8 ms                                                                   | 22.2 ms: 1.01x slower                                                |
| regex_effbot               | 2.82 ms                                                                   | 2.86 ms: 1.02x slower                                                |
| json_loads                 | 30.8 us                                                                   | 31.3 us: 1.02x slower                                                |
| async_tree_io_tg           | 700 ms                                                                    | 711 ms: 1.02x slower                                                 |
| pprint_pformat             | 1.60 sec                                                                  | 1.63 sec: 1.02x slower                                               |
| python_startup             | 13.4 ms                                                                   | 13.6 ms: 1.02x slower                                                |
| dulwich_log                | 71.6 ms                                                                   | 72.9 ms: 1.02x slower                                                |
| async_tree_cpu_io_mixed    | 574 ms                                                                    | 585 ms: 1.02x slower                                                 |
| json                       | 5.48 ms                                                                   | 5.59 ms: 1.02x slower                                                |
| unpickle_pure_python       | 230 us                                                                    | 235 us: 1.02x slower                                                 |
| meteor_contest             | 123 ms                                                                    | 126 ms: 1.02x slower                                                 |
| go                         | 119 ms                                                                    | 122 ms: 1.02x slower                                                 |
| pprint_safe_repr           | 772 ms                                                                    | 791 ms: 1.02x slower                                                 |
| python_startup_no_site     | 8.88 ms                                                                   | 9.10 ms: 1.02x slower                                                |
| richards_super             | 59.5 ms                                                                   | 61.1 ms: 1.03x slower                                                |
| pickle_pure_python         | 350 us                                                                    | 359 us: 1.03x slower                                                 |
| subparsers                 | 10.1 ms                                                                   | 10.4 ms: 1.03x slower                                                |
| pycparser                  | 1.18 sec                                                                  | 1.21 sec: 1.03x slower                                               |
| regex_compile              | 167 ms                                                                    | 172 ms: 1.03x slower                                                 |
| sqlglot_v2_parse           | 1.39 ms                                                                   | 1.43 ms: 1.03x slower                                                |
| mako                       | 15.0 ms                                                                   | 15.4 ms: 1.03x slower                                                |
| telco                      | 168 ms                                                                    | 172 ms: 1.03x slower                                                 |
| async_tree_io              | 717 ms                                                                    | 737 ms: 1.03x slower                                                 |
| async_tree_memoization     | 408 ms                                                                    | 419 ms: 1.03x slower                                                 |
| pylint                     | 114 ms                                                                    | 117 ms: 1.03x slower                                                 |
| sqlglot_v2_transpile       | 1.70 ms                                                                   | 1.75 ms: 1.03x slower                                                |
| sphinx                     | 1.07 sec                                                                  | 1.10 sec: 1.03x slower                                               |
| logging_simple             | 6.94 us                                                                   | 7.16 us: 1.03x slower                                                |
| richards                   | 51.9 ms                                                                   | 53.5 ms: 1.03x slower                                                |
| hexiom                     | 6.45 ms                                                                   | 6.65 ms: 1.03x slower                                                |
| docutils                   | 2.76 sec                                                                  | 2.85 sec: 1.03x slower                                               |
| comprehensions             | 17.8 us                                                                   | 18.4 us: 1.03x slower                                                |
| 2to3                       | 287 ms                                                                    | 297 ms: 1.03x slower                                                 |
| crypto_pyaes               | 88.2 ms                                                                   | 91.1 ms: 1.03x slower                                                |
| logging_format             | 7.65 us                                                                   | 7.91 us: 1.03x slower                                                |
| deepcopy                   | 269 us                                                                    | 279 us: 1.04x slower                                                 |
| generators                 | 33.5 ms                                                                   | 34.9 ms: 1.04x slower                                                |
| xml_etree_parse            | 141 ms                                                                    | 146 ms: 1.04x slower                                                 |
| sympy_str                  | 312 ms                                                                    | 325 ms: 1.04x slower                                                 |
| thrift                     | 940 us                                                                    | 980 us: 1.04x slower                                                 |
| pyflate                    | 437 ms                                                                    | 455 ms: 1.04x slower                                                 |
| json_dumps                 | 9.09 ms                                                                   | 9.49 ms: 1.04x slower                                                |
| deepcopy_reduce            | 2.97 us                                                                   | 3.10 us: 1.05x slower                                                |
| tomli_loads                | 1.92 sec                                                                  | 2.01 sec: 1.05x slower                                               |
| xml_etree_process          | 71.6 ms                                                                   | 75.0 ms: 1.05x slower                                                |
| pathlib                    | 17.9 ms                                                                   | 18.7 ms: 1.05x slower                                                |
| coverage                   | 118 ms                                                                    | 124 ms: 1.05x slower                                                 |
| deltablue                  | 3.58 ms                                                                   | 3.76 ms: 1.05x slower                                                |
| sqlglot_v2_optimize        | 53.7 ms                                                                   | 56.4 ms: 1.05x slower                                                |
| sympy_expand               | 524 ms                                                                    | 550 ms: 1.05x slower                                                 |
| logging_silent             | 105 ns                                                                    | 111 ns: 1.05x slower                                                 |
| float                      | 81.8 ms                                                                   | 85.9 ms: 1.05x slower                                                |
| sqlglot_v2_normalize       | 109 ms                                                                    | 114 ms: 1.05x slower                                                 |
| scimark_lu                 | 115 ms                                                                    | 121 ms: 1.05x slower                                                 |
| nqueens                    | 85.5 ms                                                                   | 90.2 ms: 1.06x slower                                                |
| mdp                        | 1.28 sec                                                                  | 1.35 sec: 1.06x slower                                               |
| django_template            | 39.9 ms                                                                   | 42.2 ms: 1.06x slower                                                |
| scimark_monte_carlo        | 75.0 ms                                                                   | 79.4 ms: 1.06x slower                                                |
| async_generators           | 290 ms                                                                    | 308 ms: 1.06x slower                                                 |
| xml_etree_iterparse        | 93.5 ms                                                                   | 99.5 ms: 1.06x slower                                                |
| bpe_tokeniser              | 4.12 sec                                                                  | 4.38 sec: 1.06x slower                                               |
| sqlite_synth               | 1.99 us                                                                   | 2.12 us: 1.07x slower                                                |
| xml_etree_generate         | 94.6 ms                                                                   | 101 ms: 1.07x slower                                                 |
| chaos                      | 61.3 ms                                                                   | 65.8 ms: 1.07x slower                                                |
| fannkuch                   | 461 ms                                                                    | 495 ms: 1.08x slower                                                 |
| spectral_norm              | 101 ms                                                                    | 110 ms: 1.09x slower                                                 |
| raytrace                   | 293 ms                                                                    | 318 ms: 1.09x slower                                                 |
| scimark_sor                | 113 ms                                                                    | 124 ms: 1.09x slower                                                 |
| typing_runtime_protocols   | 119 us                                                                    | 130 us: 1.09x slower                                                 |
| coroutines                 | 25.2 ms                                                                   | 27.5 ms: 1.09x slower                                                |
| nbody                      | 117 ms                                                                    | 131 ms: 1.12x slower                                                 |
| scimark_fft                | 301 ms                                                                    | 348 ms: 1.15x slower                                                 |
| scimark_sparse_mat_mult    | 4.35 ms                                                                   | 5.18 ms: 1.19x slower                                                |
| Geometric mean             | (ref)                                                                     | 1.04x slower                                                         |

Benchmark hidden because not significant (3): gc_traversal, asyncio_websockets, async_tree_none_tg

- Geometric mean (including insignificant results): 1.035x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.02x
- 95% likely to have a slowdown of 1.02x
- 99% likely to have a slowdown of 1.02x

# Memory
- memory change: 1.00x