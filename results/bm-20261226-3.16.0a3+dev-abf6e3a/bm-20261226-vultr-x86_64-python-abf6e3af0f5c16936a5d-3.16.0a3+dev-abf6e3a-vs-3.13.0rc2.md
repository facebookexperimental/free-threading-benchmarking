# Results vs. 3.13.0rc2

- fork: python
- ref: abf6e3af0f5c16936a5d
- machine: linux-x86_64
- commit hash: abf6e3a
- commit date: 2026-12-26
- overall geometric mean: 1.067x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 251 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.23 sec: 1.18x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.4 ms: 1.19x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 337 ms: 1.36x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 663 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 694 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 518 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 280 ms: 1.19x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.5 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.24x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 172 ms: 1.26x faster                                                      |
| float          | 76.7 ms                                                                | 70.6 ms: 1.09x faster                                                     |
| nbody          | 85.3 ms                                                                | 94.5 ms: 1.11x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.07x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.64 ms: 1.22x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 22.1 ms: 1.05x faster                                                     |
| regex_dna      | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.35 ms: 1.27x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.82 sec: 1.10x faster                                                    |
| json_loads           | 27.3 us                                                                | 26.0 us: 1.05x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 90.1 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 84.5 ms: 1.01x faster                                                     |
| xml_etree_process    | 59.2 ms                                                                | 59.6 ms: 1.01x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 210 us: 1.01x slower                                                      |
| xml_etree_parse      | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 323 us: 1.11x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.03x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.34 ms: 1.01x faster                                                     |
| Geometric mean         | (ref)                                                                  | 1.00x faster                                                              |

Benchmark hidden because not significant (1): python_startup

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                     |
| django_template | 34.2 ms                                                                | 34.5 ms: 1.01x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.00x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 123 ms: 2.58x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.12 sec: 2.08x faster                                                    |
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| deepcopy                   | 357 us                                                                 | 229 us: 1.56x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 103 us: 1.51x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.3 us: 1.40x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 337 ms: 1.36x faster                                                      |
| go                         | 141 ms                                                                 | 106 ms: 1.33x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 663 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 694 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 518 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 277 ms: 1.28x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.35 ms: 1.27x faster                                                     |
| pidigits                   | 216 ms                                                                 | 172 ms: 1.26x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 107 ms: 1.24x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.52 us: 1.24x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 283 ms: 1.23x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.64 ms: 1.22x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 3.93 ms: 1.21x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 57.4 ms: 1.19x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 280 ms: 1.19x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.23 sec: 1.18x faster                                                    |
| spectral_norm              | 108 ms                                                                 | 93.0 ms: 1.16x faster                                                     |
| pyflate                    | 449 ms                                                                 | 390 ms: 1.15x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 65.6 ms: 1.13x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.98 sec: 1.12x faster                                                    |
| scimark_monte_carlo        | 65.8 ms                                                                | 59.5 ms: 1.11x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.82 sec: 1.10x faster                                                    |
| pathlib                    | 19.3 ms                                                                | 17.5 ms: 1.10x faster                                                     |
| float                      | 76.7 ms                                                                | 70.6 ms: 1.09x faster                                                     |
| json                       | 4.98 ms                                                                | 4.70 ms: 1.06x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 106 ms: 1.06x faster                                                      |
| json_loads                 | 27.3 us                                                                | 26.0 us: 1.05x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.8 ms: 1.05x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 22.1 ms: 1.05x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 90.1 ms: 1.05x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 74.3 ms: 1.05x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| comprehensions             | 16.6 us                                                                | 15.9 us: 1.04x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.72 ms: 1.04x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 22.5 ms: 1.04x faster                                                     |
| 2to3                       | 259 ms                                                                 | 251 ms: 1.04x faster                                                      |
| pycparser                  | 1.12 sec                                                               | 1.08 sec: 1.04x faster                                                    |
| chaos                      | 56.3 ms                                                                | 54.8 ms: 1.03x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 700 ms: 1.03x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.21 us: 1.02x faster                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.43 sec: 1.02x faster                                                    |
| mako                       | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 84.5 ms: 1.01x faster                                                     |
| richards                   | 44.4 ms                                                                | 44.0 ms: 1.01x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.85 us: 1.01x faster                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.34 ms: 1.01x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 272 ms: 1.01x faster                                                      |
| fannkuch                   | 376 ms                                                                 | 374 ms: 1.01x faster                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 67.9 ms: 1.00x faster                                                     |
| richards_super             | 50.4 ms                                                                | 50.2 ms: 1.00x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 59.6 ms: 1.01x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 155 ms: 1.01x slower                                                      |
| logging_simple             | 6.14 us                                                                | 6.20 us: 1.01x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 210 us: 1.01x slower                                                      |
| django_template            | 34.2 ms                                                                | 34.5 ms: 1.01x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 460 ms: 1.01x slower                                                      |
| raytrace                   | 250 ms                                                                 | 255 ms: 1.02x slower                                                      |
| logging_silent             | 98.2 ns                                                                | 101 ns: 1.03x slower                                                      |
| thrift                     | 772 us                                                                 | 794 us: 1.03x slower                                                      |
| generators                 | 28.5 ms                                                                | 29.5 ms: 1.03x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.38 ms: 1.04x slower                                                     |
| coverage                   | 82.5 ms                                                                | 85.9 ms: 1.04x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.32 ms: 1.07x slower                                                     |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| nbody                      | 85.3 ms                                                                | 94.5 ms: 1.11x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 323 us: 1.11x slower                                                      |
| gc_traversal               | 3.32 ms                                                                | 3.90 ms: 1.17x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.34 ms: 1.45x slower                                                     |
| telco                      | 7.77 ms                                                                | 155 ms: 19.95x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 222 ms: 20.21x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (2): python_startup, meteor_contest
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261226-3.16.0a3+dev-abf6e3a/bm-20261226-vultr-x86_64-python-abf6e3af0f5c16936a5d-3.16.0a3+dev-abf6e3a.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.067x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x