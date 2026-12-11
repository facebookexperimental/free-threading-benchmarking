# Results vs. base

- fork: itamaro
- ref: tls_dialect_gnu2
- machine: linux-x86_64
- commit hash: 9e6622a
- commit date: 2026-12-10
- overall geometric mean: 1.004x faster
- HPT reliability: 99.00%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.00x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| docutils       | 2.30 sec                                                                  | 2.28 sec: 1.01x faster                                                 |
| html5lib       | 58.3 ms                                                                   | 57.1 ms: 1.02x faster                                                  |
| Geometric mean | (ref)                                                                     | 1.01x faster                                                           |

Benchmark hidden because not significant (2): 2to3, sphinx

Benchmarks with tag 'asyncio':
==============================

| Benchmark        | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|------------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| async_generators | 228 ms                                                                    | 226 ms: 1.01x faster                                                   |
| coroutines       | 22.9 ms                                                                   | 22.8 ms: 1.01x faster                                                  |
| Geometric mean   | (ref)                                                                     | 1.00x faster                                                           |

Benchmark hidden because not significant (9): async_tree_memoization_tg, async_tree_none_tg, async_tree_io, async_tree_io_tg, async_tree_cpu_io_mixed_tg, asyncio_websockets, async_tree_memoization, async_tree_cpu_io_mixed, async_tree_none

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| pidigits       | 160 ms                                                                    | 161 ms: 1.01x slower                                                   |
| float          | 71.6 ms                                                                   | 72.4 ms: 1.01x slower                                                  |
| Geometric mean | (ref)                                                                     | 1.01x slower                                                           |

Benchmark hidden because not significant (1): nbody

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| regex_dna      | 180 ms                                                                    | 171 ms: 1.06x faster                                                   |
| regex_effbot   | 2.69 ms                                                                   | 2.57 ms: 1.05x faster                                                  |
| regex_v8       | 21.8 ms                                                                   | 21.4 ms: 1.02x faster                                                  |
| regex_compile  | 146 ms                                                                    | 144 ms: 1.01x faster                                                   |
| Geometric mean | (ref)                                                                     | 1.03x faster                                                           |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| json_dumps           | 8.51 ms                                                                   | 8.23 ms: 1.03x faster                                                  |
| unpickle_pure_python | 209 us                                                                    | 207 us: 1.01x faster                                                   |
| json_loads           | 26.8 us                                                                   | 26.5 us: 1.01x faster                                                  |
| pickle_pure_python   | 318 us                                                                    | 315 us: 1.01x faster                                                   |
| xml_etree_parse      | 140 ms                                                                    | 141 ms: 1.01x slower                                                   |
| xml_etree_iterparse  | 88.5 ms                                                                   | 89.7 ms: 1.01x slower                                                  |
| Geometric mean       | (ref)                                                                     | 1.01x faster                                                           |

Benchmark hidden because not significant (3): xml_etree_generate, tomli_loads, xml_etree_process

Benchmarks with tag 'startup':
==============================

Benchmark hidden because not significant (2): python_startup_no_site, python_startup

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|-----------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                   | 11.0 ms: 1.02x faster                                                  |
| django_template | 35.4 ms                                                                   | 34.8 ms: 1.02x faster                                                  |
| Geometric mean  | (ref)                                                                     | 1.02x faster                                                           |

All benchmarks:
===============

| Benchmark               | bm-20261210-vultr-x86_64-python-84466d1469a8e4e4b637-3.16.0a2+dev-84466d1 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|-------------------------|:-------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| regex_dna               | 180 ms                                                                    | 171 ms: 1.06x faster                                                   |
| scimark_lu              | 109 ms                                                                    | 103 ms: 1.05x faster                                                   |
| regex_effbot            | 2.69 ms                                                                   | 2.57 ms: 1.05x faster                                                  |
| json_dumps              | 8.51 ms                                                                   | 8.23 ms: 1.03x faster                                                  |
| scimark_sparse_mat_mult | 4.22 ms                                                                   | 4.08 ms: 1.03x faster                                                  |
| regex_v8                | 21.8 ms                                                                   | 21.4 ms: 1.02x faster                                                  |
| html5lib                | 58.3 ms                                                                   | 57.1 ms: 1.02x faster                                                  |
| deepcopy_reduce         | 2.58 us                                                                   | 2.53 us: 1.02x faster                                                  |
| deepcopy_memo           | 27.4 us                                                                   | 26.9 us: 1.02x faster                                                  |
| mako                    | 11.2 ms                                                                   | 11.0 ms: 1.02x faster                                                  |
| django_template         | 35.4 ms                                                                   | 34.8 ms: 1.02x faster                                                  |
| raytrace                | 257 ms                                                                    | 254 ms: 1.01x faster                                                   |
| logging_silent          | 97.6 ns                                                                   | 96.3 ns: 1.01x faster                                                  |
| subparsers              | 8.69 ms                                                                   | 8.58 ms: 1.01x faster                                                  |
| sqlglot_v2_optimize     | 47.5 ms                                                                   | 47.0 ms: 1.01x faster                                                  |
| bench_thread_pool       | 1.34 ms                                                                   | 1.32 ms: 1.01x faster                                                  |
| docutils                | 2.30 sec                                                                  | 2.28 sec: 1.01x faster                                                 |
| sympy_sum               | 156 ms                                                                    | 155 ms: 1.01x faster                                                   |
| gc_traversal            | 3.78 ms                                                                   | 3.74 ms: 1.01x faster                                                  |
| unpickle_pure_python    | 209 us                                                                    | 207 us: 1.01x faster                                                   |
| regex_compile           | 146 ms                                                                    | 144 ms: 1.01x faster                                                   |
| json_loads              | 26.8 us                                                                   | 26.5 us: 1.01x faster                                                  |
| spectral_norm           | 91.5 ms                                                                   | 90.6 ms: 1.01x faster                                                  |
| async_generators        | 228 ms                                                                    | 226 ms: 1.01x faster                                                   |
| sqlglot_v2_transpile    | 1.44 ms                                                                   | 1.43 ms: 1.01x faster                                                  |
| pickle_pure_python      | 318 us                                                                    | 315 us: 1.01x faster                                                   |
| sympy_expand            | 463 ms                                                                    | 460 ms: 1.01x faster                                                   |
| hexiom                  | 5.70 ms                                                                   | 5.66 ms: 1.01x faster                                                  |
| go                      | 106 ms                                                                    | 105 ms: 1.01x faster                                                   |
| logging_format          | 6.63 us                                                                   | 6.59 us: 1.01x faster                                                  |
| scimark_fft             | 291 ms                                                                    | 289 ms: 1.01x faster                                                   |
| pycparser               | 1.16 sec                                                                  | 1.15 sec: 1.01x faster                                                 |
| sqlglot_v2_normalize    | 95.0 ms                                                                   | 94.4 ms: 1.01x faster                                                  |
| scimark_monte_carlo     | 61.0 ms                                                                   | 60.6 ms: 1.01x faster                                                  |
| sympy_integrate         | 18.9 ms                                                                   | 18.8 ms: 1.01x faster                                                  |
| coroutines              | 22.9 ms                                                                   | 22.8 ms: 1.01x faster                                                  |
| sympy_str               | 272 ms                                                                    | 271 ms: 1.00x faster                                                   |
| crypto_pyaes            | 67.2 ms                                                                   | 67.0 ms: 1.00x faster                                                  |
| many_optionals          | 883 us                                                                    | 880 us: 1.00x faster                                                   |
| coverage                | 84.6 ms                                                                   | 84.9 ms: 1.00x slower                                                  |
| deltablue               | 3.28 ms                                                                   | 3.29 ms: 1.00x slower                                                  |
| xml_etree_parse         | 140 ms                                                                    | 141 ms: 1.01x slower                                                   |
| richards_super          | 49.7 ms                                                                   | 50.0 ms: 1.01x slower                                                  |
| pathlib                 | 17.6 ms                                                                   | 17.8 ms: 1.01x slower                                                  |
| connected_components    | 391 ms                                                                    | 394 ms: 1.01x slower                                                   |
| pidigits                | 160 ms                                                                    | 161 ms: 1.01x slower                                                   |
| dulwich_log             | 64.8 ms                                                                   | 65.3 ms: 1.01x slower                                                  |
| scimark_sor             | 108 ms                                                                    | 109 ms: 1.01x slower                                                   |
| mdp                     | 1.13 sec                                                                  | 1.14 sec: 1.01x slower                                                 |
| float                   | 71.6 ms                                                                   | 72.4 ms: 1.01x slower                                                  |
| create_gc_cycles        | 1.62 ms                                                                   | 1.64 ms: 1.01x slower                                                  |
| xml_etree_iterparse     | 88.5 ms                                                                   | 89.7 ms: 1.01x slower                                                  |
| pyflate                 | 397 ms                                                                    | 402 ms: 1.01x slower                                                   |
| generators              | 27.9 ms                                                                   | 28.2 ms: 1.01x slower                                                  |
| nqueens                 | 74.8 ms                                                                   | 75.9 ms: 1.01x slower                                                  |
| shortest_path           | 434 ms                                                                    | 442 ms: 1.02x slower                                                   |
| meteor_contest          | 102 ms                                                                    | 103 ms: 1.02x slower                                                   |
| thrift                  | 779 us                                                                    | 794 us: 1.02x slower                                                   |
| sqlite_synth            | 2.10 us                                                                   | 2.15 us: 1.02x slower                                                  |
| Geometric mean          | (ref)                                                                     | 1.00x faster                                                           |

Benchmark hidden because not significant (33): async_tree_memoization_tg, k_core, async_tree_none_tg, json, async_tree_io, sphinx, xml_etree_generate, tomli_loads, pprint_safe_repr, xml_etree_process, chaos, 2to3, pprint_pformat, logging_simple, sqlglot_v2_parse, async_tree_io_tg, async_tree_cpu_io_mixed_tg, comprehensions, python_startup_no_site, python_startup, fannkuch, nbody, bpe_tokeniser, typing_runtime_protocols, pylint, asyncio_websockets, richards, deepcopy, telco, async_tree_memoization, async_tree_cpu_io_mixed, async_tree_none, bench_mp_pool

- Geometric mean (including insignificant results): 1.004x faster

# HPT report

- Reliability score: 99.00% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.00x