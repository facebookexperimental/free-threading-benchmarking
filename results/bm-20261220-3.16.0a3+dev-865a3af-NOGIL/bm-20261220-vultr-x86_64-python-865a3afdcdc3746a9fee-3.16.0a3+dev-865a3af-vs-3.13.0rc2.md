# Results vs. 3.13.0rc2

- fork: python
- ref: 865a3afdcdc3746a9fee
- machine: linux-x86_64
- commit hash: 865a3af
- commit date: 2026-12-20
- overall geometric mean: 1.035x slower
- HPT reliability: 75.64%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 285 ms: 1.10x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.74 sec: 1.04x slower                                                    |
| html5lib       | 68.6 ms                                                                | 66.9 ms: 1.03x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 698 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 715 ms: 1.23x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 555 ms: 1.20x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 398 ms: 1.15x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 563 ms: 1.12x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 329 ms: 1.08x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 393 ms: 1.04x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 24.8 ms: 1.06x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.12x faster                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 164 ms: 1.32x faster                                                      |
| float          | 76.7 ms                                                                | 82.9 ms: 1.08x slower                                                     |
| nbody          | 85.3 ms                                                                | 114 ms: 1.33x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.82 ms: 1.14x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 20.4 ms: 1.14x faster                                                     |
| regex_dna      | 189 ms                                                                 | 175 ms: 1.08x faster                                                      |
| regex_compile  | 131 ms                                                                 | 165 ms: 1.25x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.03x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.30 ms: 1.14x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                    |
| json_loads           | 27.3 us                                                                | 28.7 us: 1.05x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| unpickle_pure_python | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 95.3 ms: 1.12x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 72.1 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.06x slower                                                              |

Benchmark hidden because not significant (1): xml_etree_iterparse

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.93 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 39.8 ms: 1.17x slower                                                     |
| mako            | 11.2 ms                                                                | 15.1 ms: 1.35x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.25x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.79x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.28 sec: 1.84x faster                                                    |
| gc_traversal               | 3.32 ms                                                                | 1.83 ms: 1.82x faster                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 6.50 ms: 1.69x faster                                                     |
| deepcopy                   | 357 us                                                                 | 266 us: 1.35x faster                                                      |
| pidigits                   | 216 ms                                                                 | 164 ms: 1.32x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 120 us: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 698 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 715 ms: 1.23x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 555 ms: 1.20x faster                                                      |
| go                         | 141 ms                                                                 | 119 ms: 1.18x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 297 ms: 1.17x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 32.8 us: 1.16x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 398 ms: 1.15x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 116 ms: 1.15x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 9.30 ms: 1.14x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.82 ms: 1.14x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 20.4 ms: 1.14x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 563 ms: 1.12x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.00 us: 1.12x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.29 ms: 1.11x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.05 sec: 1.10x faster                                                    |
| regex_dna                  | 189 ms                                                                 | 175 ms: 1.08x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 329 ms: 1.08x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.92 us: 1.07x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 18.0 ms: 1.07x faster                                                     |
| spectral_norm              | 108 ms                                                                 | 102 ms: 1.06x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 393 ms: 1.04x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 71.7 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| pyflate                    | 449 ms                                                                 | 438 ms: 1.03x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 66.9 ms: 1.03x faster                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.35 ms: 1.01x slower                                                     |
| json                       | 4.98 ms                                                                | 5.07 ms: 1.02x slower                                                     |
| scimark_lu                 | 112 ms                                                                 | 116 ms: 1.03x slower                                                      |
| docutils                   | 2.63 sec                                                               | 2.74 sec: 1.04x slower                                                    |
| pycparser                  | 1.12 sec                                                               | 1.17 sec: 1.05x slower                                                    |
| json_loads                 | 27.3 us                                                                | 28.7 us: 1.05x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| comprehensions             | 16.6 us                                                                | 17.5 us: 1.06x slower                                                     |
| coroutines                 | 23.3 ms                                                                | 24.8 ms: 1.06x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 770 ms: 1.07x slower                                                      |
| chaos                      | 56.3 ms                                                                | 60.5 ms: 1.07x slower                                                     |
| hexiom                     | 5.95 ms                                                                | 6.41 ms: 1.08x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 106 ns: 1.08x slower                                                      |
| float                      | 76.7 ms                                                                | 82.9 ms: 1.08x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.60 sec: 1.10x slower                                                    |
| sympy_integrate            | 19.7 ms                                                                | 21.6 ms: 1.10x slower                                                     |
| 2to3                       | 259 ms                                                                 | 285 ms: 1.10x slower                                                      |
| nqueens                    | 77.7 ms                                                                | 86.0 ms: 1.11x slower                                                     |
| logging_format             | 6.92 us                                                                | 7.69 us: 1.11x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 95.3 ms: 1.12x slower                                                     |
| logging_simple             | 6.14 us                                                                | 6.94 us: 1.13x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 311 ms: 1.13x slower                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 74.8 ms: 1.14x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 523 ms: 1.15x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 178 ms: 1.16x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.59 ms: 1.16x slower                                                     |
| django_template            | 34.2 ms                                                                | 39.8 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 291 ms: 1.17x slower                                                      |
| richards                   | 44.4 ms                                                                | 51.9 ms: 1.17x slower                                                     |
| generators                 | 28.5 ms                                                                | 33.6 ms: 1.18x slower                                                     |
| richards_super             | 50.4 ms                                                                | 59.5 ms: 1.18x slower                                                     |
| thrift                     | 772 us                                                                 | 918 us: 1.19x slower                                                      |
| pickle_pure_python         | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 8.93 ms: 1.20x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 122 ms: 1.21x slower                                                      |
| python_startup             | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 72.1 ms: 1.22x slower                                                     |
| fannkuch                   | 376 ms                                                                 | 464 ms: 1.23x slower                                                      |
| regex_compile              | 131 ms                                                                 | 165 ms: 1.25x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 88.1 ms: 1.29x slower                                                     |
| nbody                      | 85.3 ms                                                                | 114 ms: 1.33x slower                                                      |
| mako                       | 11.2 ms                                                                | 15.1 ms: 1.35x slower                                                     |
| coverage                   | 82.5 ms                                                                | 118 ms: 1.43x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.40 ms: 1.51x slower                                                     |
| telco                      | 7.77 ms                                                                | 169 ms: 21.69x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.03x slower                                                              |

Benchmark hidden because not significant (2): async_tree_none_tg, xml_etree_iterparse
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261220-3.16.0a3+dev-865a3af-NOGIL/bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.035x slower

# HPT report

- Reliability score: 75.64% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x