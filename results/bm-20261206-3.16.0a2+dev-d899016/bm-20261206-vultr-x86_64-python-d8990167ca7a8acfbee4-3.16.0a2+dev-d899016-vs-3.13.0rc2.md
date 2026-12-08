# Results vs. 3.13.0rc2

- fork: python
- ref: d8990167ca7a8acfbee4
- machine: linux-x86_64
- commit hash: d899016
- commit date: 2026-12-06
- overall geometric mean: 1.067x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 254 ms: 1.02x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.26 sec: 1.17x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 331 ms: 1.39x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 655 ms: 1.35x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 684 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 510 ms: 1.31x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 517 ms: 1.23x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 337 ms: 1.22x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.25x faster                                                              |

Benchmark hidden because not significant (1): coroutines

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 173 ms: 1.25x faster                                                      |
| float          | 76.7 ms                                                                | 70.4 ms: 1.09x faster                                                     |
| nbody          | 85.3 ms                                                                | 89.8 ms: 1.05x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.09x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.58 ms: 1.24x faster                                                     |
| regex_dna      | 189 ms                                                                 | 172 ms: 1.09x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 21.3 ms: 1.09x faster                                                     |
| regex_compile  | 131 ms                                                                 | 145 ms: 1.10x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.08x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.45 ms: 1.26x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.4 ms: 1.06x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| xml_etree_process    | 59.2 ms                                                                | 58.4 ms: 1.01x faster                                                     |
| json_loads           | 27.3 us                                                                | 27.0 us: 1.01x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 206 us: 1.01x faster                                                      |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 321 us: 1.10x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.38 ms: 1.01x faster                                                     |
| python_startup         | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.00x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 34.7 ms: 1.02x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.01x slower                                                              |

Benchmark hidden because not significant (1): mako

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 107 ms: 2.96x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.14 sec: 2.06x faster                                                    |
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| deepcopy                   | 357 us                                                                 | 232 us: 1.54x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 104 us: 1.49x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 26.9 us: 1.42x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 331 ms: 1.39x faster                                                      |
| go                         | 141 ms                                                                 | 104 ms: 1.35x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 655 ms: 1.35x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 684 ms: 1.32x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 510 ms: 1.31x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.28x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 106 ms: 1.26x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.45 ms: 1.26x faster                                                     |
| pidigits                   | 216 ms                                                                 | 173 ms: 1.25x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.58 ms: 1.24x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.53 us: 1.23x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 517 ms: 1.23x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 337 ms: 1.22x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 88.7 ms: 1.21x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 290 ms: 1.20x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.05 ms: 1.17x faster                                                     |
| docutils                   | 2.63 sec                                                               | 2.26 sec: 1.17x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 64.6 ms: 1.15x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| pyflate                    | 449 ms                                                                 | 398 ms: 1.13x faster                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.01 sec: 1.11x faster                                                    |
| regex_dna                  | 189 ms                                                                 | 172 ms: 1.09x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.09x faster                                                     |
| float                      | 76.7 ms                                                                | 70.4 ms: 1.09x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.3 ms: 1.09x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 104 ms: 1.09x faster                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 61.2 ms: 1.08x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.62 ms: 1.06x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.4 ms: 1.06x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.8 us: 1.05x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.04x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 74.5 ms: 1.04x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.16 us: 1.04x faster                                                     |
| chaos                      | 56.3 ms                                                                | 54.8 ms: 1.03x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 368 ms: 1.02x faster                                                      |
| 2to3                       | 259 ms                                                                 | 254 ms: 1.02x faster                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 66.8 ms: 1.02x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 96.3 ns: 1.02x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.80 us: 1.02x faster                                                     |
| richards                   | 44.4 ms                                                                | 43.8 ms: 1.01x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 58.4 ms: 1.01x faster                                                     |
| json_loads                 | 27.3 us                                                                | 27.0 us: 1.01x faster                                                     |
| unpickle_pure_python       | 208 us                                                                 | 206 us: 1.01x faster                                                      |
| logging_simple             | 6.14 us                                                                | 6.07 us: 1.01x faster                                                     |
| generators                 | 28.5 ms                                                                | 28.2 ms: 1.01x faster                                                     |
| json                       | 4.98 ms                                                                | 4.93 ms: 1.01x faster                                                     |
| richards_super             | 50.4 ms                                                                | 50.0 ms: 1.01x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 272 ms: 1.01x faster                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 7.38 ms: 1.01x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 724 ms: 1.01x slower                                                      |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 156 ms: 1.01x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.48 sec: 1.02x slower                                                    |
| django_template            | 34.2 ms                                                                | 34.7 ms: 1.02x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 465 ms: 1.02x slower                                                      |
| coverage                   | 82.5 ms                                                                | 84.8 ms: 1.03x slower                                                     |
| raytrace                   | 250 ms                                                                 | 259 ms: 1.03x slower                                                      |
| pycparser                  | 1.12 sec                                                               | 1.16 sec: 1.04x slower                                                    |
| thrift                     | 772 us                                                                 | 809 us: 1.05x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| nbody                      | 85.3 ms                                                                | 89.8 ms: 1.05x slower                                                     |
| deltablue                  | 3.10 ms                                                                | 3.30 ms: 1.07x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 321 us: 1.10x slower                                                      |
| regex_compile              | 131 ms                                                                 | 145 ms: 1.10x slower                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.59 ms: 1.19x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 4.09 ms: 1.23x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.33 ms: 1.44x slower                                                     |
| telco                      | 7.77 ms                                                                | 158 ms: 20.30x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 281 ms: 25.56x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (3): coroutines, mako, meteor_contest
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261206-3.16.0a2+dev-d899016/bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.067x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.02x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x