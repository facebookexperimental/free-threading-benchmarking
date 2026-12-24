# Results vs. 3.13.0rc2

- fork: python
- ref: e1c03c5f8cce9eab33ec
- machine: linux-x86_64
- commit hash: e1c03c5
- commit date: 2026-12-22
- overall geometric mean: 1.069x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.03x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 250 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.25 sec: 1.17x faster                                                    |
| html5lib       | 68.6 ms                                                                | 58.8 ms: 1.17x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 222 ms: 1.69x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 334 ms: 1.38x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 655 ms: 1.35x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 517 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 523 ms: 1.21x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 281 ms: 1.18x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.2 ms: 1.05x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.25x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 164 ms: 1.32x faster                                                      |
| float          | 76.7 ms                                                                | 70.9 ms: 1.08x faster                                                     |
| nbody          | 85.3 ms                                                                | 90.9 ms: 1.07x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.10x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.77 ms: 1.16x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| regex_dna      | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.24 ms: 1.29x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.77 sec: 1.14x faster                                                    |
| json_loads           | 27.3 us                                                                | 25.8 us: 1.06x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.1 ms: 1.06x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 207 us: 1.01x faster                                                      |
| xml_etree_process    | 59.2 ms                                                                | 59.7 ms: 1.01x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 317 us: 1.09x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.00x slower                                                              |

Benchmark hidden because not significant (1): python_startup_no_site

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 10.9 ms: 1.03x faster                                                     |
| django_template | 34.2 ms                                                                | 34.9 ms: 1.02x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.00x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 123 ms: 2.57x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.13 sec: 2.08x faster                                                    |
| async_generators           | 375 ms                                                                 | 222 ms: 1.69x faster                                                      |
| deepcopy                   | 357 us                                                                 | 230 us: 1.56x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 104 us: 1.50x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.1 us: 1.40x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 334 ms: 1.38x faster                                                      |
| go                         | 141 ms                                                                 | 103 ms: 1.37x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 655 ms: 1.35x faster                                                      |
| pidigits                   | 216 ms                                                                 | 164 ms: 1.32x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.24 ms: 1.29x faster                                                     |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 517 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.27x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 106 ms: 1.26x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.57 us: 1.22x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 523 ms: 1.21x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 89.2 ms: 1.21x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 281 ms: 1.18x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 297 ms: 1.17x faster                                                      |
| pyflate                    | 449 ms                                                                 | 384 ms: 1.17x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.25 sec: 1.17x faster                                                    |
| html5lib                   | 68.6 ms                                                                | 58.8 ms: 1.17x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.77 ms: 1.16x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 64.6 ms: 1.15x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.77 sec: 1.14x faster                                                    |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.19 ms: 1.13x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.94 sec: 1.13x faster                                                    |
| hexiom                     | 5.95 ms                                                                | 5.42 ms: 1.10x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.09x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 60.7 ms: 1.08x faster                                                     |
| float                      | 76.7 ms                                                                | 70.9 ms: 1.08x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| json_loads                 | 27.3 us                                                                | 25.8 us: 1.06x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.1 ms: 1.06x faster                                                     |
| json                       | 4.98 ms                                                                | 4.71 ms: 1.06x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 107 ms: 1.05x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.2 ms: 1.05x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 683 ms: 1.05x faster                                                      |
| logging_silent             | 98.2 ns                                                                | 93.3 ns: 1.05x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.8 us: 1.05x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.39 sec: 1.04x faster                                                    |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.04x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 74.6 ms: 1.04x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.65 us: 1.04x faster                                                     |
| chaos                      | 56.3 ms                                                                | 54.2 ms: 1.04x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 363 ms: 1.04x faster                                                      |
| 2to3                       | 259 ms                                                                 | 250 ms: 1.04x faster                                                      |
| richards                   | 44.4 ms                                                                | 43.0 ms: 1.03x faster                                                     |
| mako                       | 11.2 ms                                                                | 10.9 ms: 1.03x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.19 us: 1.03x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 66.7 ms: 1.02x faster                                                     |
| richards_super             | 50.4 ms                                                                | 49.3 ms: 1.02x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 271 ms: 1.01x faster                                                      |
| logging_simple             | 6.14 us                                                                | 6.09 us: 1.01x faster                                                     |
| unpickle_pure_python       | 208 us                                                                 | 207 us: 1.01x faster                                                      |
| xml_etree_process          | 59.2 ms                                                                | 59.7 ms: 1.01x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 155 ms: 1.01x slower                                                      |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| raytrace                   | 250 ms                                                                 | 254 ms: 1.02x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 462 ms: 1.02x slower                                                      |
| django_template            | 34.2 ms                                                                | 34.9 ms: 1.02x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.15 sec: 1.02x slower                                                    |
| coverage                   | 82.5 ms                                                                | 84.6 ms: 1.03x slower                                                     |
| generators                 | 28.5 ms                                                                | 29.5 ms: 1.03x slower                                                     |
| thrift                     | 772 us                                                                 | 802 us: 1.04x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.29 ms: 1.06x slower                                                     |
| nbody                      | 85.3 ms                                                                | 90.9 ms: 1.07x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 317 us: 1.09x slower                                                      |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.61 ms: 1.21x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 4.13 ms: 1.24x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.33 ms: 1.44x slower                                                     |
| telco                      | 7.77 ms                                                                | 154 ms: 19.76x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 240 ms: 21.85x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (2): python_startup_no_site, meteor_contest
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261222-3.16.0a3+dev-e1c03c5/bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.069x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.04x
- 99% likely to have a speedup of 1.03x

# Memory
- memory change: 1.14x