# Results vs. 3.12.6

- fork: python
- ref: e1c03c5f8cce9eab33ec
- machine: linux-x86_64
- commit hash: e1c03c5
- commit date: 2026-12-22
- overall geometric mean: 1.107x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.06x faster
- Memory change: 1.16x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 250 ms: 1.05x faster                                                      |
| docutils       | 2.64 sec                                               | 2.25 sec: 1.17x faster                                                    |
| html5lib       | 63.6 ms                                                | 58.8 ms: 1.08x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 222 ms: 1.73x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 334 ms: 1.66x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 655 ms: 1.65x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 281 ms: 1.59x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 517 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 523 ms: 1.38x faster                                                      |
| coroutines                 | 23.9 ms                                                | 22.2 ms: 1.08x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.46x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 70.9 ms: 1.14x faster                                                     |
| pidigits       | 184 ms                                                 | 164 ms: 1.12x faster                                                      |
| nbody          | 89.3 ms                                                | 90.9 ms: 1.02x slower                                                     |
| Geometric mean | (ref)                                                  | 1.08x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.77 ms: 1.14x faster                                                     |
| regex_compile  | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| regex_v8       | 20.6 ms                                                | 21.7 ms: 1.05x slower                                                     |
| regex_dna      | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| Geometric mean | (ref)                                                  | 1.00x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.24 ms: 1.26x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.77 sec: 1.19x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 89.1 ms: 1.09x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 207 us: 1.07x faster                                                      |
| json_loads           | 26.5 us                                                | 25.8 us: 1.03x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 59.7 ms: 1.01x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 317 us: 1.03x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.06x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 10.9 ms: 1.01x faster                                                     |
| django_template | 34.7 ms                                                | 34.9 ms: 1.01x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.00x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 123 ms: 2.58x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.13 sec: 2.15x faster                                                    |
| async_generators           | 384 ms                                                 | 222 ms: 1.73x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 334 ms: 1.66x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 655 ms: 1.65x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 342 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 691 ms: 1.61x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 281 ms: 1.59x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 104 us: 1.58x faster                                                      |
| deepcopy                   | 352 us                                                 | 230 us: 1.53x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 27.1 us: 1.49x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 517 ms: 1.38x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 523 ms: 1.38x faster                                                      |
| go                         | 139 ms                                                 | 103 ms: 1.35x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 8.24 ms: 1.26x faster                                                     |
| comprehensions             | 19.8 us                                                | 15.8 us: 1.26x faster                                                     |
| spectral_norm              | 110 ms                                                 | 89.2 ms: 1.24x faster                                                     |
| scimark_sor                | 130 ms                                                 | 106 ms: 1.23x faster                                                      |
| pathlib                    | 21.5 ms                                                | 17.6 ms: 1.22x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 64.6 ms: 1.22x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 3.94 sec: 1.20x faster                                                    |
| deepcopy_reduce            | 3.08 us                                                | 2.57 us: 1.20x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.77 sec: 1.19x faster                                                    |
| raytrace                   | 299 ms                                                 | 254 ms: 1.18x faster                                                      |
| docutils                   | 2.64 sec                                               | 2.25 sec: 1.17x faster                                                    |
| pyflate                    | 448 ms                                                 | 384 ms: 1.17x faster                                                      |
| logging_silent             | 109 ns                                                 | 93.3 ns: 1.17x faster                                                     |
| chaos                      | 62.8 ms                                                | 54.2 ms: 1.16x faster                                                     |
| scimark_fft                | 342 ms                                                 | 297 ms: 1.15x faster                                                      |
| crypto_pyaes               | 76.6 ms                                                | 66.7 ms: 1.15x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.77 ms: 1.14x faster                                                     |
| float                      | 80.8 ms                                                | 70.9 ms: 1.14x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.42 ms: 1.14x faster                                                     |
| scimark_monte_carlo        | 68.4 ms                                                | 60.7 ms: 1.13x faster                                                     |
| pidigits                   | 184 ms                                                 | 164 ms: 1.12x faster                                                      |
| logging_format             | 7.35 us                                                | 6.65 us: 1.10x faster                                                     |
| generators                 | 32.2 ms                                                | 29.5 ms: 1.09x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.39 sec: 1.09x faster                                                    |
| logging_simple             | 6.63 us                                                | 6.09 us: 1.09x faster                                                     |
| pprint_safe_repr           | 743 ms                                                 | 683 ms: 1.09x faster                                                      |
| sympy_integrate            | 20.5 ms                                                | 18.9 ms: 1.09x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 89.1 ms: 1.09x faster                                                     |
| html5lib                   | 63.6 ms                                                | 58.8 ms: 1.08x faster                                                     |
| coroutines                 | 23.9 ms                                                | 22.2 ms: 1.08x faster                                                     |
| sympy_str                  | 292 ms                                                 | 271 ms: 1.08x faster                                                      |
| nqueens                    | 80.1 ms                                                | 74.6 ms: 1.07x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 107 ms: 1.07x faster                                                      |
| richards                   | 45.9 ms                                                | 43.0 ms: 1.07x faster                                                     |
| unpickle_pure_python       | 221 us                                                 | 207 us: 1.07x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 155 ms: 1.07x faster                                                      |
| json                       | 5.02 ms                                                | 4.71 ms: 1.07x faster                                                     |
| 2to3                       | 264 ms                                                 | 250 ms: 1.05x faster                                                      |
| richards_super             | 51.9 ms                                                | 49.3 ms: 1.05x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.19 ms: 1.05x faster                                                     |
| deltablue                  | 3.45 ms                                                | 3.29 ms: 1.05x faster                                                     |
| json_loads                 | 26.5 us                                                | 25.8 us: 1.03x faster                                                     |
| fannkuch                   | 372 ms                                                 | 363 ms: 1.03x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.15 sec: 1.02x faster                                                    |
| meteor_contest             | 104 ms                                                 | 102 ms: 1.02x faster                                                      |
| xml_etree_generate         | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| sympy_expand               | 468 ms                                                 | 462 ms: 1.01x faster                                                      |
| mako                       | 11.0 ms                                                | 10.9 ms: 1.01x faster                                                     |
| django_template            | 34.7 ms                                                | 34.9 ms: 1.01x slower                                                     |
| regex_compile              | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 59.7 ms: 1.01x slower                                                     |
| thrift                     | 791 us                                                 | 802 us: 1.01x slower                                                      |
| nbody                      | 89.3 ms                                                | 90.9 ms: 1.02x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| pickle_pure_python         | 308 us                                                 | 317 us: 1.03x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.41 ms: 1.04x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 21.7 ms: 1.05x slower                                                     |
| regex_dna                  | 168 ms                                                 | 180 ms: 1.07x slower                                                      |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| coverage                   | 71.4 ms                                                | 84.6 ms: 1.18x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 4.13 ms: 1.19x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.33 ms: 1.42x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.61 ms: 1.47x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 240 ms: 22.26x slower                                                     |
| telco                      | 6.53 ms                                                | 154 ms: 23.54x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.06x faster                                                              |

Benchmark hidden because not significant (1): sqlite_synth
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261222-3.16.0a3+dev-e1c03c5/bm-20261222-vultr-x86_64-python-e1c03c5f8cce9eab33ec-3.16.0a3+dev-e1c03c5.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.107x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.08x
- 95% likely to have a speedup of 1.08x
- 99% likely to have a speedup of 1.06x

# Memory
- memory change: 1.16x