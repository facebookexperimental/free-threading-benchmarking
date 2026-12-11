# Results vs. base

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.069x slower
- HPT reliability: 100.00%
- HPT 99th percentile: 1.06x slower
- Memory change: 1.00x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 251 ms                                                                    | 267 ms: 1.06x slower                                                       |
| docutils       | 2.30 sec                                                                  | 2.42 sec: 1.05x slower                                                     |
| html5lib       | 58.3 ms                                                                   | 59.3 ms: 1.02x slower                                                      |
| sphinx         | 960 ms                                                                    | 995 ms: 1.04x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.04x slower                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_io_tg           | 691 ms                                                                    | 735 ms: 1.06x slower                                                       |
| async_tree_io              | 663 ms                                                                    | 712 ms: 1.07x slower                                                       |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 548 ms: 1.07x slower                                                       |
| async_tree_memoization_tg  | 342 ms                                                                    | 368 ms: 1.08x slower                                                       |
| async_tree_none_tg         | 280 ms                                                                    | 302 ms: 1.08x slower                                                       |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 544 ms: 1.08x slower                                                       |
| async_tree_memoization     | 334 ms                                                                    | 364 ms: 1.09x slower                                                       |
| async_tree_none            | 276 ms                                                                    | 305 ms: 1.10x slower                                                       |
| coroutines                 | 22.9 ms                                                                   | 26.1 ms: 1.14x slower                                                      |
| async_generators           | 228 ms                                                                    | 273 ms: 1.20x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.09x slower                                                               |

Benchmark hidden because not significant (1): asyncio_websockets

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| float          | 71.6 ms                                                                   | 78.2 ms: 1.09x slower                                                      |
| pidigits       | 160 ms                                                                    | 176 ms: 1.10x slower                                                       |
| nbody          | 88.7 ms                                                                   | 109 ms: 1.22x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.14x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 2.69 ms                                                                   | 2.71 ms: 1.01x slower                                                      |
| regex_v8       | 21.8 ms                                                                   | 22.4 ms: 1.02x slower                                                      |
| regex_compile  | 146 ms                                                                    | 156 ms: 1.07x slower                                                       |
| Geometric mean | (ref)                                                                     | 1.02x slower                                                               |

Benchmark hidden because not significant (1): regex_dna

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 8.51 ms                                                                   | 8.72 ms: 1.02x slower                                                      |
| unpickle_pure_python | 209 us                                                                    | 215 us: 1.03x slower                                                       |
| pickle_pure_python   | 318 us                                                                    | 328 us: 1.03x slower                                                       |
| xml_etree_parse      | 140 ms                                                                    | 152 ms: 1.08x slower                                                       |
| tomli_loads          | 1.78 sec                                                                  | 1.94 sec: 1.09x slower                                                     |
| json_loads           | 26.8 us                                                                   | 29.3 us: 1.09x slower                                                      |
| xml_etree_generate   | 84.1 ms                                                                   | 92.3 ms: 1.10x slower                                                      |
| xml_etree_process    | 59.5 ms                                                                   | 65.6 ms: 1.10x slower                                                      |
| xml_etree_iterparse  | 88.5 ms                                                                   | 98.4 ms: 1.11x slower                                                      |
| Geometric mean       | (ref)                                                                     | 1.07x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup         | 11.1 ms                                                                   | 11.6 ms: 1.04x slower                                                      |
| python_startup_no_site | 7.42 ms                                                                   | 7.71 ms: 1.04x slower                                                      |
| Geometric mean         | (ref)                                                                     | 1.04x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                   | 11.4 ms: 1.02x slower                                                      |
| django_template | 35.4 ms                                                                   | 38.8 ms: 1.10x slower                                                      |
| Geometric mean  | (ref)                                                                     | 1.06x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:-------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot               | 2.69 ms                                                                   | 2.71 ms: 1.01x slower                                                      |
| go                         | 106 ms                                                                    | 107 ms: 1.01x slower                                                       |
| richards                   | 43.5 ms                                                                   | 44.1 ms: 1.01x slower                                                      |
| gc_traversal               | 3.78 ms                                                                   | 3.83 ms: 1.01x slower                                                      |
| connected_components       | 391 ms                                                                    | 396 ms: 1.01x slower                                                       |
| richards_super             | 49.7 ms                                                                   | 50.4 ms: 1.02x slower                                                      |
| shortest_path              | 434 ms                                                                    | 441 ms: 1.02x slower                                                       |
| mako                       | 11.2 ms                                                                   | 11.4 ms: 1.02x slower                                                      |
| html5lib                   | 58.3 ms                                                                   | 59.3 ms: 1.02x slower                                                      |
| k_core                     | 2.03 sec                                                                  | 2.06 sec: 1.02x slower                                                     |
| regex_v8                   | 21.8 ms                                                                   | 22.4 ms: 1.02x slower                                                      |
| json_dumps                 | 8.51 ms                                                                   | 8.72 ms: 1.02x slower                                                      |
| unpickle_pure_python       | 209 us                                                                    | 215 us: 1.03x slower                                                       |
| pyflate                    | 397 ms                                                                    | 409 ms: 1.03x slower                                                       |
| pickle_pure_python         | 318 us                                                                    | 328 us: 1.03x slower                                                       |
| many_optionals             | 883 us                                                                    | 914 us: 1.04x slower                                                       |
| pycparser                  | 1.16 sec                                                                  | 1.20 sec: 1.04x slower                                                     |
| sphinx                     | 960 ms                                                                    | 995 ms: 1.04x slower                                                       |
| bench_thread_pool          | 1.34 ms                                                                   | 1.39 ms: 1.04x slower                                                      |
| python_startup             | 11.1 ms                                                                   | 11.6 ms: 1.04x slower                                                      |
| generators                 | 27.9 ms                                                                   | 28.9 ms: 1.04x slower                                                      |
| python_startup_no_site     | 7.42 ms                                                                   | 7.71 ms: 1.04x slower                                                      |
| dulwich_log                | 64.8 ms                                                                   | 67.4 ms: 1.04x slower                                                      |
| deepcopy_memo              | 27.4 us                                                                   | 28.6 us: 1.04x slower                                                      |
| logging_format             | 6.63 us                                                                   | 6.93 us: 1.04x slower                                                      |
| logging_simple             | 6.02 us                                                                   | 6.30 us: 1.05x slower                                                      |
| logging_silent             | 97.6 ns                                                                   | 102 ns: 1.05x slower                                                       |
| hexiom                     | 5.70 ms                                                                   | 5.99 ms: 1.05x slower                                                      |
| deltablue                  | 3.28 ms                                                                   | 3.44 ms: 1.05x slower                                                      |
| meteor_contest             | 102 ms                                                                    | 107 ms: 1.05x slower                                                       |
| docutils                   | 2.30 sec                                                                  | 2.42 sec: 1.05x slower                                                     |
| telco                      | 155 ms                                                                    | 164 ms: 1.06x slower                                                       |
| sqlglot_v2_parse           | 1.14 ms                                                                   | 1.20 ms: 1.06x slower                                                      |
| sqlglot_v2_transpile       | 1.44 ms                                                                   | 1.52 ms: 1.06x slower                                                      |
| sympy_integrate            | 18.9 ms                                                                   | 20.1 ms: 1.06x slower                                                      |
| async_tree_io_tg           | 691 ms                                                                    | 735 ms: 1.06x slower                                                       |
| 2to3                       | 251 ms                                                                    | 267 ms: 1.06x slower                                                       |
| pylint                     | 107 ms                                                                    | 114 ms: 1.06x slower                                                       |
| pathlib                    | 17.6 ms                                                                   | 18.8 ms: 1.07x slower                                                      |
| scimark_lu                 | 109 ms                                                                    | 116 ms: 1.07x slower                                                       |
| regex_compile              | 146 ms                                                                    | 156 ms: 1.07x slower                                                       |
| sympy_sum                  | 156 ms                                                                    | 167 ms: 1.07x slower                                                       |
| async_tree_io              | 663 ms                                                                    | 712 ms: 1.07x slower                                                       |
| async_tree_cpu_io_mixed_tg | 510 ms                                                                    | 548 ms: 1.07x slower                                                       |
| json                       | 4.91 ms                                                                   | 5.27 ms: 1.07x slower                                                      |
| async_tree_memoization_tg  | 342 ms                                                                    | 368 ms: 1.08x slower                                                       |
| async_tree_none_tg         | 280 ms                                                                    | 302 ms: 1.08x slower                                                       |
| async_tree_cpu_io_mixed    | 502 ms                                                                    | 544 ms: 1.08x slower                                                       |
| scimark_monte_carlo        | 61.0 ms                                                                   | 66.1 ms: 1.08x slower                                                      |
| xml_etree_parse            | 140 ms                                                                    | 152 ms: 1.08x slower                                                       |
| tomli_loads                | 1.78 sec                                                                  | 1.94 sec: 1.09x slower                                                     |
| pprint_pformat             | 1.41 sec                                                                  | 1.53 sec: 1.09x slower                                                     |
| async_tree_memoization     | 334 ms                                                                    | 364 ms: 1.09x slower                                                       |
| pprint_safe_repr           | 692 ms                                                                    | 755 ms: 1.09x slower                                                       |
| subparsers                 | 8.69 ms                                                                   | 9.48 ms: 1.09x slower                                                      |
| float                      | 71.6 ms                                                                   | 78.2 ms: 1.09x slower                                                      |
| sympy_str                  | 272 ms                                                                    | 297 ms: 1.09x slower                                                       |
| raytrace                   | 257 ms                                                                    | 281 ms: 1.09x slower                                                       |
| json_loads                 | 26.8 us                                                                   | 29.3 us: 1.09x slower                                                      |
| django_template            | 35.4 ms                                                                   | 38.8 ms: 1.10x slower                                                      |
| xml_etree_generate         | 84.1 ms                                                                   | 92.3 ms: 1.10x slower                                                      |
| pidigits                   | 160 ms                                                                    | 176 ms: 1.10x slower                                                       |
| crypto_pyaes               | 67.2 ms                                                                   | 73.9 ms: 1.10x slower                                                      |
| comprehensions             | 15.8 us                                                                   | 17.3 us: 1.10x slower                                                      |
| xml_etree_process          | 59.5 ms                                                                   | 65.6 ms: 1.10x slower                                                      |
| sympy_expand               | 463 ms                                                                    | 511 ms: 1.10x slower                                                       |
| async_tree_none            | 276 ms                                                                    | 305 ms: 1.10x slower                                                       |
| scimark_sor                | 108 ms                                                                    | 119 ms: 1.11x slower                                                       |
| coverage                   | 84.6 ms                                                                   | 93.7 ms: 1.11x slower                                                      |
| xml_etree_iterparse        | 88.5 ms                                                                   | 98.4 ms: 1.11x slower                                                      |
| sqlglot_v2_optimize        | 47.5 ms                                                                   | 52.9 ms: 1.11x slower                                                      |
| thrift                     | 779 us                                                                    | 869 us: 1.12x slower                                                       |
| chaos                      | 55.2 ms                                                                   | 61.7 ms: 1.12x slower                                                      |
| mdp                        | 1.13 sec                                                                  | 1.27 sec: 1.13x slower                                                     |
| deepcopy_reduce            | 2.58 us                                                                   | 2.91 us: 1.13x slower                                                      |
| typing_runtime_protocols   | 105 us                                                                    | 119 us: 1.13x slower                                                       |
| scimark_sparse_mat_mult    | 4.22 ms                                                                   | 4.80 ms: 1.14x slower                                                      |
| deepcopy                   | 229 us                                                                    | 261 us: 1.14x slower                                                       |
| coroutines                 | 22.9 ms                                                                   | 26.1 ms: 1.14x slower                                                      |
| spectral_norm              | 91.5 ms                                                                   | 105 ms: 1.14x slower                                                       |
| fannkuch                   | 373 ms                                                                    | 426 ms: 1.14x slower                                                       |
| sqlglot_v2_normalize       | 95.0 ms                                                                   | 109 ms: 1.14x slower                                                       |
| nqueens                    | 74.8 ms                                                                   | 85.7 ms: 1.15x slower                                                      |
| bpe_tokeniser              | 4.04 sec                                                                  | 4.64 sec: 1.15x slower                                                     |
| scimark_fft                | 291 ms                                                                    | 334 ms: 1.15x slower                                                       |
| sqlite_synth               | 2.10 us                                                                   | 2.48 us: 1.18x slower                                                      |
| async_generators           | 228 ms                                                                    | 273 ms: 1.20x slower                                                       |
| nbody                      | 88.7 ms                                                                   | 109 ms: 1.22x slower                                                       |
| Geometric mean             | (ref)                                                                     | 1.07x slower                                                               |

Benchmark hidden because not significant (4): asyncio_websockets, regex_dna, create_gc_cycles, bench_mp_pool

- Geometric mean (including insignificant results): 1.069x slower

# HPT report

- Reliability score: 100.00% likely to be slow
- 90% likely to have a slowdown of 1.06x
- 95% likely to have a slowdown of 1.06x
- 99% likely to have a slowdown of 1.06x

# Memory
- memory change: 1.00x