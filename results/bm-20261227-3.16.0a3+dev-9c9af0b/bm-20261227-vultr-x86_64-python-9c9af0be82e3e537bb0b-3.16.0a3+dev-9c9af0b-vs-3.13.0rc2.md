# Results vs. 3.13.0rc2

- fork: python
- ref: 9c9af0be82e3e537bb0b
- machine: linux-x86_64
- commit hash: 9c9af0b
- commit date: 2026-12-27
- overall geometric mean: 1.083x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.03x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.26 sec: 1.16x faster                                                    |
| html5lib       | 68.6 ms                                                                | 56.6 ms: 1.21x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.14x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 334 ms: 1.37x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 662 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 513 ms: 1.30x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 279 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 519 ms: 1.22x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 343 ms: 1.19x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 281 ms: 1.19x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.4 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.25x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 161 ms: 1.34x faster                                                      |
| float          | 76.7 ms                                                                | 70.7 ms: 1.08x faster                                                     |
| nbody          | 85.3 ms                                                                | 90.1 ms: 1.06x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.11x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.53 ms: 1.27x faster                                                     |
| regex_dna      | 189 ms                                                                 | 171 ms: 1.10x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 21.2 ms: 1.10x faster                                                     |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.09x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.26 ms: 1.29x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| json_loads           | 27.3 us                                                                | 25.7 us: 1.07x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.8 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 84.3 ms: 1.01x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 208 us: 1.00x faster                                                      |
| xml_etree_process    | 59.2 ms                                                                | 59.5 ms: 1.01x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 316 us: 1.08x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.35 ms: 1.01x faster                                                     |
| python_startup         | 11.0 ms                                                                | 11.0 ms: 1.00x faster                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x faster                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 10.9 ms: 1.03x faster                                                     |
| django_template | 34.2 ms                                                                | 34.5 ms: 1.01x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.01x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 122 ms: 2.59x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.10 sec: 2.13x faster                                                    |
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                      |
| deepcopy                   | 357 us                                                                 | 228 us: 1.57x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 102 us: 1.52x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 235 ms: 1.48x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.0 us: 1.41x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 334 ms: 1.37x faster                                                      |
| go                         | 141 ms                                                                 | 103 ms: 1.37x faster                                                      |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.34x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 662 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 103 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 513 ms: 1.30x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.26 ms: 1.29x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.53 ms: 1.27x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 279 ms: 1.27x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.54 us: 1.23x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 519 ms: 1.22x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 56.6 ms: 1.21x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 3.94 ms: 1.21x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 55.0 ms: 1.20x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 343 ms: 1.19x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 90.2 ms: 1.19x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 281 ms: 1.19x faster                                                      |
| pyflate                    | 449 ms                                                                 | 386 ms: 1.16x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.26 sec: 1.16x faster                                                    |
| scimark_lu                 | 112 ms                                                                 | 96.8 ms: 1.16x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 65.9 ms: 1.13x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.95 sec: 1.13x faster                                                    |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| regex_dna                  | 189 ms                                                                 | 171 ms: 1.10x faster                                                      |
| regex_v8                   | 23.2 ms                                                                | 21.2 ms: 1.10x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.09x faster                                                     |
| float                      | 76.7 ms                                                                | 70.7 ms: 1.08x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.55 ms: 1.07x faster                                                     |
| json_loads                 | 27.3 us                                                                | 25.7 us: 1.07x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.6 us: 1.06x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.12 us: 1.06x faster                                                     |
| json                       | 4.98 ms                                                                | 4.73 ms: 1.05x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.7 ms: 1.05x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.8 ms: 1.05x faster                                                     |
| 2to3                       | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.4 ms: 1.04x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 692 ms: 1.04x faster                                                      |
| nqueens                    | 77.7 ms                                                                | 75.0 ms: 1.04x faster                                                     |
| chaos                      | 56.3 ms                                                                | 54.3 ms: 1.04x faster                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.41 sec: 1.03x faster                                                    |
| mako                       | 11.2 ms                                                                | 10.9 ms: 1.03x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 66.6 ms: 1.02x faster                                                     |
| richards                   | 44.4 ms                                                                | 43.7 ms: 1.02x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 370 ms: 1.02x faster                                                      |
| logging_format             | 6.92 us                                                                | 6.81 us: 1.02x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 270 ms: 1.01x faster                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 84.3 ms: 1.01x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 97.3 ns: 1.01x faster                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.35 ms: 1.01x faster                                                     |
| python_startup             | 11.0 ms                                                                | 11.0 ms: 1.00x faster                                                     |
| unpickle_pure_python       | 208 us                                                                 | 208 us: 1.00x faster                                                      |
| xml_etree_process          | 59.2 ms                                                                | 59.5 ms: 1.01x slower                                                     |
| django_template            | 34.2 ms                                                                | 34.5 ms: 1.01x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 461 ms: 1.02x slower                                                      |
| raytrace                   | 250 ms                                                                 | 254 ms: 1.02x slower                                                      |
| thrift                     | 772 us                                                                 | 787 us: 1.02x slower                                                      |
| pycparser                  | 1.12 sec                                                               | 1.15 sec: 1.02x slower                                                    |
| coverage                   | 82.5 ms                                                                | 85.0 ms: 1.03x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.26 ms: 1.05x slower                                                     |
| nbody                      | 85.3 ms                                                                | 90.1 ms: 1.06x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 3.53 ms: 1.06x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.42 ms: 1.06x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 316 us: 1.08x slower                                                      |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.34 ms: 1.45x slower                                                     |
| telco                      | 7.77 ms                                                                | 156 ms: 20.07x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 267 ms: 24.25x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.04x faster                                                              |

Benchmark hidden because not significant (5): sympy_sum, richards_super, meteor_contest, logging_simple, generators
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261227-3.16.0a3+dev-9c9af0b/bm-20261227-vultr-x86_64-python-9c9af0be82e3e537bb0b-3.16.0a3+dev-9c9af0b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.083x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.04x
- 99% likely to have a speedup of 1.03x

# Memory
- memory change: 1.14x