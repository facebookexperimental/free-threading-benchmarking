# Results vs. 3.13.0rc2

- fork: python
- ref: d88a6b9c3eba75cdd9be
- machine: linux-x86_64
- commit hash: d88a6b9
- commit date: 2026-11-27
- overall geometric mean: 1.057x faster
- HPT reliability: 99.96%
- HPT 99th percentile: 1.01x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.28 sec: 1.15x faster                                                    |
| html5lib       | 68.6 ms                                                                | 58.6 ms: 1.17x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 332 ms: 1.38x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 659 ms: 1.34x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 508 ms: 1.31x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 692 ms: 1.30x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 279 ms: 1.19x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.01x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.25x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 185 ms: 1.17x faster                                                      |
| float          | 76.7 ms                                                                | 71.5 ms: 1.07x faster                                                     |
| nbody          | 85.3 ms                                                                | 91.5 ms: 1.07x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.70 ms: 1.19x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| regex_dna      | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| regex_compile  | 131 ms                                                                 | 146 ms: 1.11x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.43 ms: 1.26x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.7 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 84.7 ms: 1.01x faster                                                     |
| xml_etree_process    | 59.2 ms                                                                | 59.6 ms: 1.01x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 214 us: 1.03x slower                                                      |
| xml_etree_parse      | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 313 us: 1.07x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.03x faster                                                              |

Benchmark hidden because not significant (1): json_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.34 ms: 1.01x faster                                                     |
| python_startup         | 11.0 ms                                                                | 11.0 ms: 1.01x faster                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x faster                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.7 ms: 1.04x slower                                                     |
| django_template | 34.2 ms                                                                | 35.7 ms: 1.04x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.04x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 107 ms: 2.98x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.13 sec: 2.07x faster                                                    |
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| deepcopy                   | 357 us                                                                 | 228 us: 1.57x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 108 us: 1.44x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.5 us: 1.38x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 332 ms: 1.38x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 659 ms: 1.34x faster                                                      |
| go                         | 141 ms                                                                 | 106 ms: 1.33x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 508 ms: 1.31x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 692 ms: 1.30x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.43 ms: 1.26x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.52 us: 1.24x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 109 ms: 1.23x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 89.8 ms: 1.20x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 279 ms: 1.19x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.70 ms: 1.19x faster                                                     |
| html5lib                   | 68.6 ms                                                                | 58.6 ms: 1.17x faster                                                     |
| pidigits                   | 216 ms                                                                 | 185 ms: 1.17x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.28 sec: 1.15x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 65.2 ms: 1.14x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| pyflate                    | 449 ms                                                                 | 397 ms: 1.13x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 317 ms: 1.10x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 17.8 ms: 1.08x faster                                                     |
| float                      | 76.7 ms                                                                | 71.5 ms: 1.07x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.19 sec: 1.06x faster                                                    |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.7 ms: 1.05x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.8 us: 1.05x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 180 ms: 1.05x faster                                                      |
| hexiom                     | 5.95 ms                                                                | 5.73 ms: 1.04x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.67 us: 1.04x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 63.5 ms: 1.04x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.18 us: 1.03x faster                                                     |
| 2to3                       | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| nqueens                    | 77.7 ms                                                                | 75.6 ms: 1.03x faster                                                     |
| chaos                      | 56.3 ms                                                                | 54.8 ms: 1.03x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 19.2 ms: 1.02x faster                                                     |
| pycparser                  | 1.12 sec                                                               | 1.10 sec: 1.02x faster                                                    |
| scimark_lu                 | 112 ms                                                                 | 110 ms: 1.02x faster                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 67.0 ms: 1.02x faster                                                     |
| logging_simple             | 6.14 us                                                                | 6.06 us: 1.01x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.01x faster                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.34 ms: 1.01x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 84.7 ms: 1.01x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 373 ms: 1.01x faster                                                      |
| python_startup             | 11.0 ms                                                                | 11.0 ms: 1.01x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 59.6 ms: 1.01x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 102 ms: 1.01x slower                                                      |
| generators                 | 28.5 ms                                                                | 28.8 ms: 1.01x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 727 ms: 1.01x slower                                                      |
| logging_silent             | 98.2 ns                                                                | 99.4 ns: 1.01x slower                                                     |
| json                       | 4.98 ms                                                                | 5.05 ms: 1.01x slower                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.82 ms: 1.01x slower                                                     |
| richards_super             | 50.4 ms                                                                | 51.2 ms: 1.01x slower                                                     |
| richards                   | 44.4 ms                                                                | 45.1 ms: 1.02x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.48 sec: 1.02x slower                                                    |
| sympy_str                  | 274 ms                                                                 | 279 ms: 1.02x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 158 ms: 1.02x slower                                                      |
| unpickle_pure_python       | 208 us                                                                 | 214 us: 1.03x slower                                                      |
| thrift                     | 772 us                                                                 | 793 us: 1.03x slower                                                      |
| raytrace                   | 250 ms                                                                 | 257 ms: 1.03x slower                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.37 ms: 1.03x slower                                                     |
| coverage                   | 82.5 ms                                                                | 85.2 ms: 1.03x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| mako                       | 11.2 ms                                                                | 11.7 ms: 1.04x slower                                                     |
| django_template            | 34.2 ms                                                                | 35.7 ms: 1.04x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 474 ms: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| gc_traversal               | 3.32 ms                                                                | 3.54 ms: 1.07x slower                                                     |
| nbody                      | 85.3 ms                                                                | 91.5 ms: 1.07x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 313 us: 1.07x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.36 ms: 1.08x slower                                                     |
| regex_compile              | 131 ms                                                                 | 146 ms: 1.11x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.33 ms: 1.44x slower                                                     |
| telco                      | 7.77 ms                                                                | 159 ms: 20.43x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 272 ms: 24.70x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.01x faster                                                              |

Benchmark hidden because not significant (1): json_loads
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261127-3.16.0a2+dev-d88a6b9/bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.057x faster

# HPT report

- Reliability score: 99.96% likely to be faster
- 90% likely to have a speedup of 1.02x
- 95% likely to have a speedup of 1.02x
- 99% likely to have a speedup of 1.01x

# Memory
- memory change: 1.14x