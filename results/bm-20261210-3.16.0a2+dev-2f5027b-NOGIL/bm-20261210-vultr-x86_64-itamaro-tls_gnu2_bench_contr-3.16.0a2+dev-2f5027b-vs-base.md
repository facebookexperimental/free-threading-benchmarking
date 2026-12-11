# Results vs. base

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.060x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.04x slower
- Memory change: 1.00x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 287 ms                                                                    | 301 ms: 1.05x slower                                                       |
| docutils       | 2.76 sec                                                                  | 2.86 sec: 1.04x slower                                                     |
| html5lib       | 64.5 ms                                                                   | 67.6 ms: 1.05x slower                                                      |
| sphinx         | 1.07 sec                                                                  | 1.11 sec: 1.04x slower                                                     |
| Geometric mean | (ref)                                                                     | 1.04x slower                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_cpu_io_mixed_tg | 572 ms                                                                    | 594 ms: 1.04x slower                                                       |
| async_tree_memoization_tg  | 404 ms                                                                    | 424 ms: 1.05x slower                                                       |
| async_tree_cpu_io_mixed    | 574 ms                                                                    | 603 ms: 1.05x slower                                                       |
| async_tree_none_tg         | 337 ms                                                                    | 355 ms: 1.05x slower                                                       |
| async_tree_io_tg           | 700 ms                                                                    | 742 ms: 1.06x slower                                                       |
| async_tree_memoization     | 408 ms                                                                    | 433 ms: 1.06x slower                                                       |
| async_tree_none            | 340 ms                                                                    | 361 ms: 1.06x slower                                                       |
| async_tree_io              | 717 ms                                                                    | 767 ms: 1.07x slower                                                       |
| coroutines                 | 25.2 ms                                                                   | 28.1 ms: 1.12x slower                                                      |
| async_generators           | 290 ms                                                                    | 329 ms: 1.14x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.06x slower                                                               |

Benchmark hidden because not significant (1): asyncio_websockets

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 175 ms                                                                    | 178 ms: 1.02x slower                                                       |
| float          | 81.8 ms                                                                   | 91.5 ms: 1.12x slower                                                      |
| nbody          | 117 ms                                                                    | 143 ms: 1.22x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.12x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 2.82 ms                                                                   | 2.78 ms: 1.02x faster                                                      |
| regex_dna      | 176 ms                                                                    | 177 ms: 1.01x slower                                                       |
| regex_v8       | 20.4 ms                                                                   | 20.8 ms: 1.02x slower                                                      |
| regex_compile  | 167 ms                                                                    | 176 ms: 1.05x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.01x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pickle_pure_python   | 350 us                                                                    | 357 us: 1.02x slower                                                       |
| unpickle_pure_python | 230 us                                                                    | 236 us: 1.02x slower                                                       |
| json_loads           | 30.8 us                                                                   | 31.9 us: 1.04x slower                                                      |
| tomli_loads          | 1.92 sec                                                                  | 2.01 sec: 1.05x slower                                                     |
| xml_etree_parse      | 141 ms                                                                    | 150 ms: 1.06x slower                                                       |
| json_dumps           | 9.09 ms                                                                   | 9.75 ms: 1.07x slower                                                      |
| xml_etree_process    | 71.6 ms                                                                   | 78.3 ms: 1.09x slower                                                      |
| xml_etree_iterparse  | 93.5 ms                                                                   | 103 ms: 1.10x slower                                                       |
| xml_etree_generate   | 94.6 ms                                                                   | 107 ms: 1.13x slower                                                       |
| Geometric mean       | (ref)                                                                     | 1.07x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup         | 13.4 ms                                                                   | 13.8 ms: 1.03x slower                                                      |
| python_startup_no_site | 8.88 ms                                                                   | 9.21 ms: 1.04x slower                                                      |
| Geometric mean         | (ref)                                                                     | 1.03x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 15.0 ms                                                                   | 15.2 ms: 1.01x slower                                                      |
| django_template | 39.9 ms                                                                   | 43.0 ms: 1.08x slower                                                      |
| Geometric mean  | (ref)                                                                     | 1.04x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot               | 2.82 ms                                                                   | 2.78 ms: 1.02x faster                                                      |
| regex_dna                  | 176 ms                                                                    | 177 ms: 1.01x slower                                                       |
| gc_traversal               | 1.82 ms                                                                   | 1.83 ms: 1.01x slower                                                      |
| dulwich_log                | 71.6 ms                                                                   | 72.0 ms: 1.01x slower                                                      |
| shortest_path              | 541 ms                                                                    | 547 ms: 1.01x slower                                                       |
| mako                       | 15.0 ms                                                                   | 15.2 ms: 1.01x slower                                                      |
| create_gc_cycles           | 1.36 ms                                                                   | 1.38 ms: 1.01x slower                                                      |
| connected_components       | 481 ms                                                                    | 487 ms: 1.01x slower                                                       |
| bench_mp_pool              | 6.54 ms                                                                   | 6.64 ms: 1.02x slower                                                      |
| regex_v8                   | 20.4 ms                                                                   | 20.8 ms: 1.02x slower                                                      |
| pidigits                   | 175 ms                                                                    | 178 ms: 1.02x slower                                                       |
| go                         | 119 ms                                                                    | 121 ms: 1.02x slower                                                       |
| bench_thread_pool          | 1.40 ms                                                                   | 1.43 ms: 1.02x slower                                                      |
| pickle_pure_python         | 350 us                                                                    | 357 us: 1.02x slower                                                       |
| unpickle_pure_python       | 230 us                                                                    | 236 us: 1.02x slower                                                       |
| deepcopy_memo              | 32.8 us                                                                   | 33.7 us: 1.03x slower                                                      |
| python_startup             | 13.4 ms                                                                   | 13.8 ms: 1.03x slower                                                      |
| richards                   | 51.9 ms                                                                   | 53.5 ms: 1.03x slower                                                      |
| richards_super             | 59.5 ms                                                                   | 61.5 ms: 1.03x slower                                                      |
| k_core                     | 2.22 sec                                                                  | 2.29 sec: 1.03x slower                                                     |
| docutils                   | 2.76 sec                                                                  | 2.86 sec: 1.04x slower                                                     |
| python_startup_no_site     | 8.88 ms                                                                   | 9.21 ms: 1.04x slower                                                      |
| json_loads                 | 30.8 us                                                                   | 31.9 us: 1.04x slower                                                      |
| async_tree_cpu_io_mixed_tg | 572 ms                                                                    | 594 ms: 1.04x slower                                                       |
| subparsers                 | 10.1 ms                                                                   | 10.5 ms: 1.04x slower                                                      |
| sphinx                     | 1.07 sec                                                                  | 1.11 sec: 1.04x slower                                                     |
| pycparser                  | 1.18 sec                                                                  | 1.22 sec: 1.04x slower                                                     |
| sympy_integrate            | 21.8 ms                                                                   | 22.7 ms: 1.04x slower                                                      |
| json                       | 5.48 ms                                                                   | 5.72 ms: 1.04x slower                                                      |
| sqlglot_v2_transpile       | 1.70 ms                                                                   | 1.78 ms: 1.05x slower                                                      |
| tomli_loads                | 1.92 sec                                                                  | 2.01 sec: 1.05x slower                                                     |
| sympy_sum                  | 180 ms                                                                    | 189 ms: 1.05x slower                                                       |
| pylint                     | 114 ms                                                                    | 119 ms: 1.05x slower                                                       |
| sqlglot_v2_parse           | 1.39 ms                                                                   | 1.45 ms: 1.05x slower                                                      |
| html5lib                   | 64.5 ms                                                                   | 67.6 ms: 1.05x slower                                                      |
| 2to3                       | 287 ms                                                                    | 301 ms: 1.05x slower                                                       |
| async_tree_memoization_tg  | 404 ms                                                                    | 424 ms: 1.05x slower                                                       |
| async_tree_cpu_io_mixed    | 574 ms                                                                    | 603 ms: 1.05x slower                                                       |
| regex_compile              | 167 ms                                                                    | 176 ms: 1.05x slower                                                       |
| telco                      | 168 ms                                                                    | 176 ms: 1.05x slower                                                       |
| async_tree_none_tg         | 337 ms                                                                    | 355 ms: 1.05x slower                                                       |
| pprint_pformat             | 1.60 sec                                                                  | 1.69 sec: 1.05x slower                                                     |
| pprint_safe_repr           | 772 ms                                                                    | 814 ms: 1.05x slower                                                       |
| pathlib                    | 17.9 ms                                                                   | 19.0 ms: 1.06x slower                                                      |
| deltablue                  | 3.58 ms                                                                   | 3.80 ms: 1.06x slower                                                      |
| async_tree_io_tg           | 700 ms                                                                    | 742 ms: 1.06x slower                                                       |
| async_tree_memoization     | 408 ms                                                                    | 433 ms: 1.06x slower                                                       |
| pyflate                    | 437 ms                                                                    | 464 ms: 1.06x slower                                                       |
| hexiom                     | 6.45 ms                                                                   | 6.85 ms: 1.06x slower                                                      |
| async_tree_none            | 340 ms                                                                    | 361 ms: 1.06x slower                                                       |
| logging_format             | 7.65 us                                                                   | 8.15 us: 1.06x slower                                                      |
| meteor_contest             | 123 ms                                                                    | 131 ms: 1.06x slower                                                       |
| xml_etree_parse            | 141 ms                                                                    | 150 ms: 1.06x slower                                                       |
| logging_simple             | 6.94 us                                                                   | 7.40 us: 1.07x slower                                                      |
| logging_silent             | 105 ns                                                                    | 112 ns: 1.07x slower                                                       |
| generators                 | 33.5 ms                                                                   | 35.8 ms: 1.07x slower                                                      |
| thrift                     | 940 us                                                                    | 1.00 ms: 1.07x slower                                                      |
| crypto_pyaes               | 88.2 ms                                                                   | 94.2 ms: 1.07x slower                                                      |
| deepcopy                   | 269 us                                                                    | 287 us: 1.07x slower                                                       |
| sympy_str                  | 312 ms                                                                    | 333 ms: 1.07x slower                                                       |
| async_tree_io              | 717 ms                                                                    | 767 ms: 1.07x slower                                                       |
| comprehensions             | 17.8 us                                                                   | 19.1 us: 1.07x slower                                                      |
| scimark_monte_carlo        | 75.0 ms                                                                   | 80.3 ms: 1.07x slower                                                      |
| json_dumps                 | 9.09 ms                                                                   | 9.75 ms: 1.07x slower                                                      |
| django_template            | 39.9 ms                                                                   | 43.0 ms: 1.08x slower                                                      |
| sqlglot_v2_optimize        | 53.7 ms                                                                   | 58.0 ms: 1.08x slower                                                      |
| deepcopy_reduce            | 2.97 us                                                                   | 3.21 us: 1.08x slower                                                      |
| mdp                        | 1.28 sec                                                                  | 1.38 sec: 1.08x slower                                                     |
| sympy_expand               | 524 ms                                                                    | 569 ms: 1.09x slower                                                       |
| coverage                   | 118 ms                                                                    | 129 ms: 1.09x slower                                                       |
| xml_etree_process          | 71.6 ms                                                                   | 78.3 ms: 1.09x slower                                                      |
| sqlglot_v2_normalize       | 109 ms                                                                    | 119 ms: 1.10x slower                                                       |
| xml_etree_iterparse        | 93.5 ms                                                                   | 103 ms: 1.10x slower                                                       |
| raytrace                   | 293 ms                                                                    | 323 ms: 1.10x slower                                                       |
| scimark_lu                 | 115 ms                                                                    | 127 ms: 1.10x slower                                                       |
| chaos                      | 61.3 ms                                                                   | 68.1 ms: 1.11x slower                                                      |
| nqueens                    | 85.5 ms                                                                   | 95.5 ms: 1.12x slower                                                      |
| coroutines                 | 25.2 ms                                                                   | 28.1 ms: 1.12x slower                                                      |
| float                      | 81.8 ms                                                                   | 91.5 ms: 1.12x slower                                                      |
| scimark_sor                | 113 ms                                                                    | 127 ms: 1.12x slower                                                       |
| typing_runtime_protocols   | 119 us                                                                    | 134 us: 1.13x slower                                                       |
| sqlite_synth               | 1.99 us                                                                   | 2.25 us: 1.13x slower                                                      |
| bpe_tokeniser              | 4.12 sec                                                                  | 4.67 sec: 1.13x slower                                                     |
| xml_etree_generate         | 94.6 ms                                                                   | 107 ms: 1.13x slower                                                       |
| async_generators           | 290 ms                                                                    | 329 ms: 1.14x slower                                                       |
| fannkuch                   | 461 ms                                                                    | 527 ms: 1.14x slower                                                       |
| spectral_norm              | 101 ms                                                                    | 117 ms: 1.15x slower                                                       |
| scimark_fft                | 301 ms                                                                    | 359 ms: 1.19x slower                                                       |
| scimark_sparse_mat_mult    | 4.35 ms                                                                   | 5.30 ms: 1.22x slower                                                      |
| nbody                      | 117 ms                                                                    | 143 ms: 1.22x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.06x slower                                                               |

Benchmark hidden because not significant (2): asyncio_websockets, many_optionals

- Geometric mean (including insignificant results): 1.060x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.05x
- 95% likely to have a slowdown of 1.05x
- 99% likely to have a slowdown of 1.04x

# Memory
- memory change: 1.00x