# Results vs. 3.12.6

- fork: python
- ref: d8990167ca7a8acfbee4
- machine: linux-x86_64
- commit hash: d899016
- commit date: 2026-12-06
- overall geometric mean: 1.104x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.05x faster
- Memory change: 1.15x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 254 ms: 1.04x faster                                                      |
| docutils       | 2.64 sec                                               | 2.26 sec: 1.17x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 331 ms: 1.68x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 337 ms: 1.66x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 655 ms: 1.65x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 684 ms: 1.62x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 510 ms: 1.40x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 517 ms: 1.40x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.3 ms: 1.03x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.46x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 70.4 ms: 1.15x faster                                                     |
| pidigits       | 184 ms                                                 | 173 ms: 1.07x faster                                                      |
| Geometric mean | (ref)                                                  | 1.07x faster                                                              |

Benchmark hidden because not significant (1): nbody

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.58 ms: 1.23x faster                                                     |
| regex_compile  | 142 ms                                                 | 145 ms: 1.02x slower                                                      |
| regex_dna      | 168 ms                                                 | 172 ms: 1.03x slower                                                      |
| regex_v8       | 20.6 ms                                                | 21.3 ms: 1.04x slower                                                     |
| Geometric mean | (ref)                                                  | 1.03x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.45 ms: 1.23x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.78 sec: 1.18x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 89.4 ms: 1.08x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 206 us: 1.07x faster                                                      |
| xml_etree_generate   | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 58.4 ms: 1.01x faster                                                     |
| json_loads           | 26.5 us                                                | 27.0 us: 1.02x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| pickle_pure_python   | 308 us                                                 | 321 us: 1.04x slower                                                      |
| Geometric mean       | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.38 ms: 1.03x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.07x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako           | 11.0 ms                                                | 11.2 ms: 1.02x slower                                                     |
| Geometric mean | (ref)                                                  | 1.01x slower                                                              |

Benchmark hidden because not significant (1): django_template

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 107 ms: 2.97x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.14 sec: 2.13x faster                                                    |
| async_generators           | 384 ms                                                 | 226 ms: 1.70x faster                                                      |
| async_tree_none            | 464 ms                                                 | 277 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 331 ms: 1.68x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 337 ms: 1.66x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 655 ms: 1.65x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 684 ms: 1.62x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 104 us: 1.57x faster                                                      |
| deepcopy                   | 352 us                                                 | 232 us: 1.52x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 26.9 us: 1.50x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 510 ms: 1.40x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 517 ms: 1.40x faster                                                      |
| go                         | 139 ms                                                 | 104 ms: 1.34x faster                                                      |
| comprehensions             | 19.8 us                                                | 15.8 us: 1.26x faster                                                     |
| spectral_norm              | 110 ms                                                 | 88.7 ms: 1.24x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.58 ms: 1.23x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 8.45 ms: 1.23x faster                                                     |
| scimark_sor                | 130 ms                                                 | 106 ms: 1.22x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 64.6 ms: 1.22x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.6 ms: 1.22x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.53 us: 1.22x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.78 sec: 1.18x faster                                                    |
| bpe_tokeniser              | 4.74 sec                                               | 4.01 sec: 1.18x faster                                                    |
| scimark_fft                | 342 ms                                                 | 290 ms: 1.18x faster                                                      |
| docutils                   | 2.64 sec                                               | 2.26 sec: 1.17x faster                                                    |
| raytrace                   | 299 ms                                                 | 259 ms: 1.16x faster                                                      |
| float                      | 80.8 ms                                                | 70.4 ms: 1.15x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 66.8 ms: 1.15x faster                                                     |
| chaos                      | 62.8 ms                                                | 54.8 ms: 1.15x faster                                                     |
| generators                 | 32.2 ms                                                | 28.2 ms: 1.14x faster                                                     |
| logging_silent             | 109 ns                                                 | 96.3 ns: 1.13x faster                                                     |
| pyflate                    | 448 ms                                                 | 398 ms: 1.12x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 61.2 ms: 1.12x faster                                                     |
| html5lib                   | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 104 ms: 1.10x faster                                                      |
| hexiom                     | 6.17 ms                                                | 5.62 ms: 1.10x faster                                                     |
| logging_simple             | 6.63 us                                                | 6.07 us: 1.09x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.9 ms: 1.09x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.05 ms: 1.08x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 89.4 ms: 1.08x faster                                                     |
| logging_format             | 7.35 us                                                | 6.80 us: 1.08x faster                                                     |
| nqueens                    | 80.1 ms                                                | 74.5 ms: 1.07x faster                                                     |
| sympy_str                  | 292 ms                                                 | 272 ms: 1.07x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 206 us: 1.07x faster                                                      |
| pidigits                   | 184 ms                                                 | 173 ms: 1.07x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 156 ms: 1.06x faster                                                      |
| richards                   | 45.9 ms                                                | 43.8 ms: 1.05x faster                                                     |
| deltablue                  | 3.45 ms                                                | 3.30 ms: 1.04x faster                                                     |
| richards_super             | 51.9 ms                                                | 50.0 ms: 1.04x faster                                                     |
| 2to3                       | 264 ms                                                 | 254 ms: 1.04x faster                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.48 sec: 1.03x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 724 ms: 1.03x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.3 ms: 1.03x faster                                                     |
| json                       | 5.02 ms                                                | 4.93 ms: 1.02x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.16 us: 1.02x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 83.9 ms: 1.02x faster                                                     |
| meteor_contest             | 104 ms                                                 | 102 ms: 1.02x faster                                                      |
| fannkuch                   | 372 ms                                                 | 368 ms: 1.01x faster                                                      |
| xml_etree_process          | 59.0 ms                                                | 58.4 ms: 1.01x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.16 sec: 1.01x faster                                                    |
| sympy_expand               | 468 ms                                                 | 465 ms: 1.01x faster                                                      |
| regex_compile              | 142 ms                                                 | 145 ms: 1.02x slower                                                      |
| json_loads                 | 26.5 us                                                | 27.0 us: 1.02x slower                                                     |
| mako                       | 11.0 ms                                                | 11.2 ms: 1.02x slower                                                     |
| thrift                     | 791 us                                                 | 809 us: 1.02x slower                                                      |
| regex_dna                  | 168 ms                                                 | 172 ms: 1.03x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.38 ms: 1.03x slower                                                     |
| regex_v8                   | 20.6 ms                                                | 21.3 ms: 1.04x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 321 us: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 4.09 ms: 1.18x slower                                                     |
| coverage                   | 71.4 ms                                                | 84.8 ms: 1.19x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.33 ms: 1.42x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.59 ms: 1.46x slower                                                     |
| telco                      | 6.53 ms                                                | 158 ms: 24.17x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 281 ms: 26.03x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.06x faster                                                              |

Benchmark hidden because not significant (2): django_template, nbody
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261206-3.16.0a2+dev-d899016/bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.104x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.07x
- 95% likely to have a speedup of 1.06x
- 99% likely to have a speedup of 1.05x

# Memory
- memory change: 1.15x