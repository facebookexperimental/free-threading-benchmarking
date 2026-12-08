# Results vs. 3.13.0rc2

- fork: python
- ref: d8990167ca7a8acfbee4
- machine: linux-x86_64
- commit hash: d899016
- commit date: 2026-12-06
- overall geometric mean: 1.042x slower
- HPT reliability: 77.77%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 289 ms: 1.11x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.77 sec: 1.06x slower                                                    |
| html5lib       | 68.6 ms                                                                | 64.5 ms: 1.06x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 289 ms: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 697 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 720 ms: 1.22x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 569 ms: 1.17x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 407 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 571 ms: 1.11x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 339 ms: 1.04x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 25.6 ms: 1.10x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.10x faster                                                              |

Benchmark hidden because not significant (2): async_tree_memoization_tg, async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 169 ms: 1.28x faster                                                      |
| float          | 76.7 ms                                                                | 82.6 ms: 1.08x slower                                                     |
| nbody          | 85.3 ms                                                                | 118 ms: 1.38x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.05x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 20.9 ms: 1.11x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 2.96 ms: 1.09x faster                                                     |
| regex_dna      | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| regex_compile  | 131 ms                                                                 | 166 ms: 1.26x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.00x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.18 ms: 1.16x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                    |
| xml_etree_parse      | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| unpickle_pure_python | 208 us                                                                 | 229 us: 1.10x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 95.7 ms: 1.12x slower                                                     |
| json_loads           | 27.3 us                                                                | 30.9 us: 1.13x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 349 us: 1.20x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 71.8 ms: 1.21x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.06x slower                                                              |

Benchmark hidden because not significant (1): xml_etree_iterparse

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.92 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.3 ms: 1.21x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 39.7 ms: 1.16x slower                                                     |
| mako            | 11.2 ms                                                                | 16.0 ms: 1.42x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.29x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.79x faster                                                      |
| gc_traversal               | 3.32 ms                                                                | 1.82 ms: 1.82x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.28 sec: 1.82x faster                                                    |
| bench_mp_pool              | 11.0 ms                                                                | 6.53 ms: 1.68x faster                                                     |
| deepcopy                   | 357 us                                                                 | 267 us: 1.34x faster                                                      |
| async_generators           | 375 ms                                                                 | 289 ms: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 697 ms: 1.29x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 120 us: 1.29x faster                                                      |
| pidigits                   | 216 ms                                                                 | 169 ms: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 720 ms: 1.22x faster                                                      |
| go                         | 141 ms                                                                 | 119 ms: 1.18x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 113 ms: 1.18x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 569 ms: 1.17x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 32.6 us: 1.17x faster                                                     |
| json_dumps                 | 10.6 ms                                                                | 9.18 ms: 1.16x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 303 ms: 1.15x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 407 ms: 1.13x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.00 us: 1.12x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 20.9 ms: 1.11x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 571 ms: 1.11x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.37 ms: 1.09x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.96 ms: 1.09x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.11 sec: 1.09x faster                                                    |
| spectral_norm              | 108 ms                                                                 | 101 ms: 1.07x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 64.5 ms: 1.06x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 70.1 ms: 1.06x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.95 us: 1.06x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 18.3 ms: 1.05x faster                                                     |
| pyflate                    | 449 ms                                                                 | 428 ms: 1.05x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 339 ms: 1.04x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                    |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.34 ms: 1.01x slower                                                     |
| scimark_lu                 | 112 ms                                                                 | 115 ms: 1.02x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| comprehensions             | 16.6 us                                                                | 17.5 us: 1.05x slower                                                     |
| docutils                   | 2.63 sec                                                               | 2.77 sec: 1.06x slower                                                    |
| pycparser                  | 1.12 sec                                                               | 1.19 sec: 1.07x slower                                                    |
| float                      | 76.7 ms                                                                | 82.6 ms: 1.08x slower                                                     |
| hexiom                     | 5.95 ms                                                                | 6.47 ms: 1.09x slower                                                     |
| sympy_integrate            | 19.7 ms                                                                | 21.5 ms: 1.09x slower                                                     |
| chaos                      | 56.3 ms                                                                | 61.5 ms: 1.09x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 108 ns: 1.10x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 25.6 ms: 1.10x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 229 us: 1.10x slower                                                      |
| json                       | 4.98 ms                                                                | 5.49 ms: 1.10x slower                                                     |
| logging_format             | 6.92 us                                                                | 7.69 us: 1.11x slower                                                     |
| 2to3                       | 259 ms                                                                 | 289 ms: 1.11x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 95.7 ms: 1.12x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 308 ms: 1.12x slower                                                      |
| nqueens                    | 77.7 ms                                                                | 87.4 ms: 1.12x slower                                                     |
| json_loads                 | 27.3 us                                                                | 30.9 us: 1.13x slower                                                     |
| generators                 | 28.5 ms                                                                | 32.3 ms: 1.13x slower                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 74.6 ms: 1.13x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 514 ms: 1.13x slower                                                      |
| pprint_safe_repr           | 719 ms                                                                 | 816 ms: 1.14x slower                                                      |
| logging_simple             | 6.14 us                                                                | 7.00 us: 1.14x slower                                                     |
| deltablue                  | 3.10 ms                                                                | 3.56 ms: 1.15x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 178 ms: 1.15x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.68 sec: 1.16x slower                                                    |
| richards                   | 44.4 ms                                                                | 51.5 ms: 1.16x slower                                                     |
| django_template            | 34.2 ms                                                                | 39.7 ms: 1.16x slower                                                     |
| richards_super             | 50.4 ms                                                                | 59.1 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 293 ms: 1.17x slower                                                      |
| thrift                     | 772 us                                                                 | 913 us: 1.18x slower                                                      |
| pickle_pure_python         | 292 us                                                                 | 349 us: 1.20x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 8.92 ms: 1.20x slower                                                     |
| python_startup             | 11.0 ms                                                                | 13.3 ms: 1.21x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 71.8 ms: 1.21x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 124 ms: 1.22x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 465 ms: 1.24x slower                                                      |
| regex_compile              | 131 ms                                                                 | 166 ms: 1.26x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 87.4 ms: 1.28x slower                                                     |
| nbody                      | 85.3 ms                                                                | 118 ms: 1.38x slower                                                      |
| mako                       | 11.2 ms                                                                | 16.0 ms: 1.42x slower                                                     |
| coverage                   | 82.5 ms                                                                | 119 ms: 1.45x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.40 ms: 1.52x slower                                                     |
| telco                      | 7.77 ms                                                                | 169 ms: 21.69x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.04x slower                                                              |

Benchmark hidden because not significant (3): async_tree_memoization_tg, xml_etree_iterparse, async_tree_none_tg
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261206-3.16.0a2+dev-d899016-NOGIL/bm-20261206-vultr-x86_64-python-d8990167ca7a8acfbee4-3.16.0a2+dev-d899016.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.042x slower

# HPT report

- Reliability score: 77.77% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x