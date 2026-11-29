# Results vs. 3.13.0rc2

- fork: python
- ref: d88a6b9c3eba75cdd9be
- machine: linux-x86_64
- commit hash: d88a6b9
- commit date: 2026-11-27
- overall geometric mean: 1.052x slower
- HPT reliability: 84.58%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 288 ms: 1.11x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.80 sec: 1.07x slower                                                    |
| html5lib       | 68.6 ms                                                                | 64.8 ms: 1.06x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 702 ms: 1.28x faster                                                      |
| async_generators           | 375 ms                                                                 | 292 ms: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 713 ms: 1.24x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 407 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 593 ms: 1.12x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 570 ms: 1.11x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 337 ms: 1.05x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 26.2 ms: 1.12x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.10x faster                                                              |

Benchmark hidden because not significant (2): async_tree_memoization_tg, async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 177 ms: 1.22x faster                                                      |
| float          | 76.7 ms                                                                | 81.6 ms: 1.06x slower                                                     |
| nbody          | 85.3 ms                                                                | 117 ms: 1.37x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.06x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 20.3 ms: 1.15x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 2.88 ms: 1.12x faster                                                     |
| regex_dna      | 189 ms                                                                 | 177 ms: 1.06x faster                                                      |
| regex_compile  | 131 ms                                                                 | 168 ms: 1.28x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.01x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.44 ms: 1.13x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.97 sec: 1.02x faster                                                    |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| json_loads           | 27.3 us                                                                | 30.4 us: 1.11x slower                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 95.9 ms: 1.12x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 238 us: 1.14x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 72.3 ms: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.07x slower                                                              |

Benchmark hidden because not significant (1): xml_etree_iterparse

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.89 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 40.2 ms: 1.17x slower                                                     |
| mako            | 11.2 ms                                                                | 15.9 ms: 1.41x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.29x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 115 ms: 2.77x faster                                                      |
| gc_traversal               | 3.32 ms                                                                | 1.79 ms: 1.85x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.30 sec: 1.81x faster                                                    |
| bench_mp_pool              | 11.0 ms                                                                | 6.64 ms: 1.66x faster                                                     |
| deepcopy                   | 357 us                                                                 | 265 us: 1.35x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 121 us: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 702 ms: 1.28x faster                                                      |
| async_generators           | 375 ms                                                                 | 292 ms: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 713 ms: 1.24x faster                                                      |
| pidigits                   | 216 ms                                                                 | 177 ms: 1.22x faster                                                      |
| go                         | 141 ms                                                                 | 119 ms: 1.18x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 32.4 us: 1.18x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 20.3 ms: 1.15x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 117 ms: 1.14x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 407 ms: 1.13x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 9.44 ms: 1.13x faster                                                     |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 593 ms: 1.12x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.00 us: 1.12x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.88 ms: 1.12x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 570 ms: 1.11x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 323 ms: 1.08x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.91 us: 1.07x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 18.0 ms: 1.07x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 177 ms: 1.06x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 64.8 ms: 1.06x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 337 ms: 1.05x faster                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.26 sec: 1.05x faster                                                    |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 72.5 ms: 1.03x faster                                                     |
| spectral_norm              | 108 ms                                                                 | 105 ms: 1.02x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.97 sec: 1.02x faster                                                    |
| create_gc_cycles           | 1.33 ms                                                                | 1.32 ms: 1.01x faster                                                     |
| pyflate                    | 449 ms                                                                 | 446 ms: 1.01x faster                                                      |
| pycparser                  | 1.12 sec                                                               | 1.17 sec: 1.04x slower                                                    |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 5.00 ms: 1.05x slower                                                     |
| scimark_lu                 | 112 ms                                                                 | 118 ms: 1.05x slower                                                      |
| float                      | 76.7 ms                                                                | 81.6 ms: 1.06x slower                                                     |
| docutils                   | 2.63 sec                                                               | 2.80 sec: 1.07x slower                                                    |
| comprehensions             | 16.6 us                                                                | 17.9 us: 1.08x slower                                                     |
| chaos                      | 56.3 ms                                                                | 61.4 ms: 1.09x slower                                                     |
| json                       | 4.98 ms                                                                | 5.46 ms: 1.10x slower                                                     |
| hexiom                     | 5.95 ms                                                                | 6.52 ms: 1.10x slower                                                     |
| json_loads                 | 27.3 us                                                                | 30.4 us: 1.11x slower                                                     |
| 2to3                       | 259 ms                                                                 | 288 ms: 1.11x slower                                                      |
| logging_silent             | 98.2 ns                                                                | 109 ns: 1.11x slower                                                      |
| sympy_integrate            | 19.7 ms                                                                | 22.0 ms: 1.12x slower                                                     |
| coroutines                 | 23.3 ms                                                                | 26.2 ms: 1.12x slower                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 95.9 ms: 1.12x slower                                                     |
| nqueens                    | 77.7 ms                                                                | 87.3 ms: 1.12x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 809 ms: 1.13x slower                                                      |
| logging_format             | 6.92 us                                                                | 7.90 us: 1.14x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 238 us: 1.14x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.67 sec: 1.14x slower                                                    |
| logging_simple             | 6.14 us                                                                | 7.07 us: 1.15x slower                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 76.5 ms: 1.16x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 319 ms: 1.17x slower                                                      |
| richards                   | 44.4 ms                                                                | 51.9 ms: 1.17x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 532 ms: 1.17x slower                                                      |
| richards_super             | 50.4 ms                                                                | 59.2 ms: 1.17x slower                                                     |
| generators                 | 28.5 ms                                                                | 33.5 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 294 ms: 1.17x slower                                                      |
| django_template            | 34.2 ms                                                                | 40.2 ms: 1.17x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 182 ms: 1.18x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.65 ms: 1.18x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 8.89 ms: 1.20x slower                                                     |
| thrift                     | 772 us                                                                 | 932 us: 1.21x slower                                                      |
| python_startup             | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 72.3 ms: 1.22x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 124 ms: 1.22x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 473 ms: 1.26x slower                                                      |
| regex_compile              | 131 ms                                                                 | 168 ms: 1.28x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 88.6 ms: 1.30x slower                                                     |
| nbody                      | 85.3 ms                                                                | 117 ms: 1.37x slower                                                      |
| mako                       | 11.2 ms                                                                | 15.9 ms: 1.41x slower                                                     |
| coverage                   | 82.5 ms                                                                | 118 ms: 1.43x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.40 ms: 1.51x slower                                                     |
| telco                      | 7.77 ms                                                                | 170 ms: 21.85x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.05x slower                                                              |

Benchmark hidden because not significant (3): async_tree_memoization_tg, xml_etree_iterparse, async_tree_none_tg
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261127-3.16.0a2+dev-d88a6b9-NOGIL/bm-20261127-vultr-x86_64-python-d88a6b9c3eba75cdd9be-3.16.0a2+dev-d88a6b9.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.052x slower

# HPT report

- Reliability score: 84.58% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x