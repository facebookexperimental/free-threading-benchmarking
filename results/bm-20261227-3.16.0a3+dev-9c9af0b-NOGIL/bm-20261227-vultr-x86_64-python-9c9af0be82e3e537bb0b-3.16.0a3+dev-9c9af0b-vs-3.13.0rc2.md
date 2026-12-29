# Results vs. 3.13.0rc2

- fork: python
- ref: 9c9af0be82e3e537bb0b
- machine: linux-x86_64
- commit hash: 9c9af0b
- commit date: 2026-12-27
- overall geometric mean: 1.033x slower
- HPT reliability: 68.81%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 287 ms: 1.10x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.77 sec: 1.05x slower                                                    |
| html5lib       | 68.6 ms                                                                | 66.7 ms: 1.03x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 712 ms: 1.24x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 560 ms: 1.19x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 397 ms: 1.16x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 562 ms: 1.13x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 328 ms: 1.08x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 389 ms: 1.05x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 501 ms: 1.03x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 25.2 ms: 1.08x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.12x faster                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 160 ms: 1.35x faster                                                      |
| float          | 76.7 ms                                                                | 83.3 ms: 1.09x slower                                                     |
| nbody          | 85.3 ms                                                                | 117 ms: 1.37x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.74 ms: 1.17x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 20.2 ms: 1.15x faster                                                     |
| regex_dna      | 189 ms                                                                 | 167 ms: 1.13x faster                                                      |
| regex_compile  | 131 ms                                                                 | 165 ms: 1.25x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.33 ms: 1.14x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 95.1 ms: 1.01x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| json_loads           | 27.3 us                                                                | 29.2 us: 1.07x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 95.6 ms: 1.12x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 345 us: 1.18x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 72.1 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.06x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.93 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.4 ms: 1.22x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 40.0 ms: 1.17x slower                                                     |
| mako            | 11.2 ms                                                                | 15.1 ms: 1.34x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.25x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.78x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.24 sec: 1.89x faster                                                    |
| gc_traversal               | 3.32 ms                                                                | 1.82 ms: 1.82x faster                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 6.52 ms: 1.69x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 248 ms: 1.41x faster                                                      |
| pidigits                   | 216 ms                                                                 | 160 ms: 1.35x faster                                                      |
| deepcopy                   | 357 us                                                                 | 266 us: 1.34x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 121 us: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 712 ms: 1.24x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 560 ms: 1.19x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 113 ms: 1.18x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.74 ms: 1.17x faster                                                     |
| deepcopy_memo              | 38.1 us                                                                | 32.5 us: 1.17x faster                                                     |
| go                         | 141 ms                                                                 | 120 ms: 1.17x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 397 ms: 1.16x faster                                                      |
| regex_v8                   | 23.2 ms                                                                | 20.2 ms: 1.15x faster                                                     |
| json_dumps                 | 10.6 ms                                                                | 9.33 ms: 1.14x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 1.99 us: 1.13x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 167 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 562 ms: 1.13x faster                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.04 sec: 1.10x faster                                                    |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.32 ms: 1.10x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 328 ms: 1.08x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 18.2 ms: 1.06x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 389 ms: 1.05x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 102 ms: 1.05x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.98 us: 1.05x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                    |
| pyflate                    | 449 ms                                                                 | 435 ms: 1.03x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 501 ms: 1.03x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 66.7 ms: 1.03x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 72.5 ms: 1.03x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 110 ms: 1.03x faster                                                      |
| xml_etree_iterparse        | 94.4 ms                                                                | 95.1 ms: 1.01x slower                                                     |
| json                       | 4.98 ms                                                                | 5.18 ms: 1.04x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| docutils                   | 2.63 sec                                                               | 2.77 sec: 1.05x slower                                                    |
| pprint_safe_repr           | 719 ms                                                                 | 762 ms: 1.06x slower                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 70.1 ms: 1.07x slower                                                     |
| json_loads                 | 27.3 us                                                                | 29.2 us: 1.07x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.20 sec: 1.07x slower                                                    |
| chaos                      | 56.3 ms                                                                | 60.6 ms: 1.08x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.57 sec: 1.08x slower                                                    |
| coroutines                 | 23.3 ms                                                                | 25.2 ms: 1.08x slower                                                     |
| comprehensions             | 16.6 us                                                                | 17.9 us: 1.08x slower                                                     |
| float                      | 76.7 ms                                                                | 83.3 ms: 1.09x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 108 ns: 1.10x slower                                                      |
| hexiom                     | 5.95 ms                                                                | 6.56 ms: 1.10x slower                                                     |
| 2to3                       | 259 ms                                                                 | 287 ms: 1.10x slower                                                      |
| sympy_integrate            | 19.7 ms                                                                | 21.9 ms: 1.11x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 95.6 ms: 1.12x slower                                                     |
| logging_format             | 6.92 us                                                                | 7.78 us: 1.12x slower                                                     |
| nqueens                    | 77.7 ms                                                                | 87.7 ms: 1.13x slower                                                     |
| logging_simple             | 6.14 us                                                                | 7.00 us: 1.14x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 313 ms: 1.14x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 525 ms: 1.16x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 180 ms: 1.17x slower                                                      |
| richards                   | 44.4 ms                                                                | 51.9 ms: 1.17x slower                                                     |
| django_template            | 34.2 ms                                                                | 40.0 ms: 1.17x slower                                                     |
| richards_super             | 50.4 ms                                                                | 59.4 ms: 1.18x slower                                                     |
| thrift                     | 772 us                                                                 | 912 us: 1.18x slower                                                      |
| pickle_pure_python         | 292 us                                                                 | 345 us: 1.18x slower                                                      |
| raytrace                   | 250 ms                                                                 | 296 ms: 1.18x slower                                                      |
| generators                 | 28.5 ms                                                                | 34.1 ms: 1.20x slower                                                     |
| deltablue                  | 3.10 ms                                                                | 3.71 ms: 1.20x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 122 ms: 1.20x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 8.93 ms: 1.20x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 72.1 ms: 1.22x slower                                                     |
| python_startup             | 11.0 ms                                                                | 13.4 ms: 1.22x slower                                                     |
| fannkuch                   | 376 ms                                                                 | 463 ms: 1.23x slower                                                      |
| regex_compile              | 131 ms                                                                 | 165 ms: 1.25x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 88.0 ms: 1.29x slower                                                     |
| mako                       | 11.2 ms                                                                | 15.1 ms: 1.34x slower                                                     |
| nbody                      | 85.3 ms                                                                | 117 ms: 1.37x slower                                                      |
| coverage                   | 82.5 ms                                                                | 118 ms: 1.43x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.40 ms: 1.51x slower                                                     |
| telco                      | 7.77 ms                                                                | 168 ms: 21.64x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.03x slower                                                              |

Benchmark hidden because not significant (2): async_tree_none_tg, create_gc_cycles
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261227-3.16.0a3+dev-9c9af0b-NOGIL/bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.033x slower

# HPT report

- Reliability score: 68.81% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x