# Results vs. 3.13.0rc2

- fork: python
- ref: e1c03c5f8cce9eab33ec
- machine: linux-x86_64
- commit hash: e1c03c5
- commit date: 2026-12-22
- overall geometric mean: 1.038x slower
- HPT reliability: 73.73%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 284 ms: 1.10x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.75 sec: 1.05x slower                                                    |
| html5lib       | 68.6 ms                                                                | 66.0 ms: 1.04x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 700 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 715 ms: 1.23x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 562 ms: 1.19x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 401 ms: 1.15x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 564 ms: 1.12x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 329 ms: 1.07x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 392 ms: 1.05x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 503 ms: 1.03x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 24.7 ms: 1.06x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.12x faster                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 168 ms: 1.29x faster                                                      |
| float          | 76.7 ms                                                                | 83.2 ms: 1.08x slower                                                     |
| nbody          | 85.3 ms                                                                | 116 ms: 1.36x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.72 ms: 1.18x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 20.4 ms: 1.14x faster                                                     |
| regex_dna      | 189 ms                                                                 | 168 ms: 1.12x faster                                                      |
| regex_compile  | 131 ms                                                                 | 166 ms: 1.26x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.11 ms: 1.17x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 94.0 ms: 1.00x faster                                                     |
| xml_etree_parse      | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| json_loads           | 27.3 us                                                                | 29.1 us: 1.06x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 346 us: 1.19x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 72.2 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.06x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.95 ms: 1.21x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.4 ms: 1.22x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 39.4 ms: 1.15x slower                                                     |
| mako            | 11.2 ms                                                                | 15.0 ms: 1.34x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.24x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.78x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.28 sec: 1.83x faster                                                    |
| gc_traversal               | 3.32 ms                                                                | 1.83 ms: 1.81x faster                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 6.52 ms: 1.69x faster                                                     |
| deepcopy                   | 357 us                                                                 | 264 us: 1.35x faster                                                      |
| pidigits                   | 216 ms                                                                 | 168 ms: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 700 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 291 ms: 1.29x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 122 us: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 715 ms: 1.23x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 562 ms: 1.19x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.72 ms: 1.18x faster                                                     |
| go                         | 141 ms                                                                 | 120 ms: 1.17x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 9.11 ms: 1.17x faster                                                     |
| deepcopy_memo              | 38.1 us                                                                | 32.6 us: 1.17x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 116 ms: 1.15x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 401 ms: 1.15x faster                                                      |
| regex_v8                   | 23.2 ms                                                                | 20.4 ms: 1.14x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 1.99 us: 1.13x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 309 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 564 ms: 1.12x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 168 ms: 1.12x faster                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.05 sec: 1.10x faster                                                    |
| async_tree_none            | 353 ms                                                                 | 329 ms: 1.07x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 18.0 ms: 1.07x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.93 us: 1.06x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 70.9 ms: 1.05x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 392 ms: 1.05x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 66.0 ms: 1.04x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                    |
| spectral_norm              | 108 ms                                                                 | 104 ms: 1.03x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 503 ms: 1.03x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.64 ms: 1.02x faster                                                     |
| pyflate                    | 449 ms                                                                 | 440 ms: 1.02x faster                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.33 ms: 1.01x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 94.0 ms: 1.00x faster                                                     |
| json                       | 4.98 ms                                                                | 5.11 ms: 1.03x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| pycparser                  | 1.12 sec                                                               | 1.17 sec: 1.04x slower                                                    |
| docutils                   | 2.63 sec                                                               | 2.75 sec: 1.05x slower                                                    |
| scimark_lu                 | 112 ms                                                                 | 118 ms: 1.05x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 24.7 ms: 1.06x slower                                                     |
| json_loads                 | 27.3 us                                                                | 29.1 us: 1.06x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 769 ms: 1.07x slower                                                      |
| chaos                      | 56.3 ms                                                                | 60.6 ms: 1.08x slower                                                     |
| float                      | 76.7 ms                                                                | 83.2 ms: 1.08x slower                                                     |
| comprehensions             | 16.6 us                                                                | 18.0 us: 1.09x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.58 sec: 1.09x slower                                                    |
| sympy_integrate            | 19.7 ms                                                                | 21.6 ms: 1.09x slower                                                     |
| 2to3                       | 259 ms                                                                 | 284 ms: 1.10x slower                                                      |
| hexiom                     | 5.95 ms                                                                | 6.53 ms: 1.10x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 108 ns: 1.10x slower                                                      |
| logging_format             | 6.92 us                                                                | 7.70 us: 1.11x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 232 us: 1.11x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 95.5 ms: 1.12x slower                                                     |
| nqueens                    | 77.7 ms                                                                | 87.8 ms: 1.13x slower                                                     |
| logging_simple             | 6.14 us                                                                | 6.95 us: 1.13x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 311 ms: 1.13x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 521 ms: 1.15x slower                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 75.7 ms: 1.15x slower                                                     |
| django_template            | 34.2 ms                                                                | 39.4 ms: 1.15x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 178 ms: 1.16x slower                                                      |
| generators                 | 28.5 ms                                                                | 33.5 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 294 ms: 1.18x slower                                                      |
| richards                   | 44.4 ms                                                                | 52.3 ms: 1.18x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 346 us: 1.19x slower                                                      |
| richards_super             | 50.4 ms                                                                | 59.9 ms: 1.19x slower                                                     |
| thrift                     | 772 us                                                                 | 920 us: 1.19x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.72 ms: 1.20x slower                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 8.95 ms: 1.21x slower                                                     |
| python_startup             | 11.0 ms                                                                | 13.4 ms: 1.22x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 72.2 ms: 1.22x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 124 ms: 1.22x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 472 ms: 1.26x slower                                                      |
| regex_compile              | 131 ms                                                                 | 166 ms: 1.26x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 88.8 ms: 1.30x slower                                                     |
| mako                       | 11.2 ms                                                                | 15.0 ms: 1.34x slower                                                     |
| nbody                      | 85.3 ms                                                                | 116 ms: 1.36x slower                                                      |
| coverage                   | 82.5 ms                                                                | 119 ms: 1.44x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.40 ms: 1.51x slower                                                     |
| telco                      | 7.77 ms                                                                | 169 ms: 21.76x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.04x slower                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261222-3.16.0a3+dev-e1c03c5-NOGIL/bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.038x slower

# HPT report

- Reliability score: 73.73% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x