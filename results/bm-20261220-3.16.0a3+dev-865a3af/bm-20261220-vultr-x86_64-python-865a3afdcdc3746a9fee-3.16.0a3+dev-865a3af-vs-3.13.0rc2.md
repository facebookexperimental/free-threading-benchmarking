# Results vs. 3.13.0rc2

- fork: python
- ref: 865a3afdcdc3746a9fee
- machine: linux-x86_64
- commit hash: 865a3af
- commit date: 2026-12-20
- overall geometric mean: 1.064x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.24 sec: 1.18x faster                                                    |
| html5lib       | 68.6 ms                                                                | 58.7 ms: 1.17x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 230 ms: 1.63x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 333 ms: 1.38x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 662 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 690 ms: 1.31x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 518 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 523 ms: 1.21x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.01x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.24x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 167 ms: 1.30x faster                                                      |
| float          | 76.7 ms                                                                | 70.9 ms: 1.08x faster                                                     |
| nbody          | 85.3 ms                                                                | 88.1 ms: 1.03x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.11x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.68 ms: 1.20x faster                                                     |
| regex_dna      | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 22.7 ms: 1.02x faster                                                     |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.40 ms: 1.27x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.80 sec: 1.12x faster                                                    |
| json_loads           | 27.3 us                                                                | 25.7 us: 1.06x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.4 ms: 1.06x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 209 us: 1.00x slower                                                      |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 318 us: 1.09x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.04x faster                                                              |

Benchmark hidden because not significant (1): xml_etree_process

Benchmarks with tag 'startup':
==============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.01x slower                                                              |

Benchmark hidden because not significant (1): python_startup_no_site

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 10.8 ms: 1.04x faster                                                     |
| django_template | 34.2 ms                                                                | 34.7 ms: 1.02x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.01x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 124 ms: 2.56x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.13 sec: 2.07x faster                                                    |
| async_generators           | 375 ms                                                                 | 230 ms: 1.63x faster                                                      |
| deepcopy                   | 357 us                                                                 | 230 us: 1.56x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 105 us: 1.48x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.4 us: 1.39x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 333 ms: 1.38x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 662 ms: 1.33x faster                                                      |
| go                         | 141 ms                                                                 | 106 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 690 ms: 1.31x faster                                                      |
| pidigits                   | 216 ms                                                                 | 167 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 518 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.40 ms: 1.27x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 108 ms: 1.24x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.57 us: 1.21x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 523 ms: 1.21x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 289 ms: 1.20x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 342 ms: 1.20x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.68 ms: 1.20x faster                                                     |
| spectral_norm              | 108 ms                                                                 | 91.1 ms: 1.18x faster                                                     |
| docutils                   | 2.63 sec                                                               | 2.24 sec: 1.18x faster                                                    |
| pyflate                    | 449 ms                                                                 | 383 ms: 1.17x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 58.7 ms: 1.17x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.10 ms: 1.16x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.94 sec: 1.13x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 66.2 ms: 1.13x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.80 sec: 1.12x faster                                                    |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.09x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 60.7 ms: 1.08x faster                                                     |
| float                      | 76.7 ms                                                                | 70.9 ms: 1.08x faster                                                     |
| json_loads                 | 27.3 us                                                                | 25.7 us: 1.06x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.4 ms: 1.06x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 107 ms: 1.05x faster                                                      |
| json                       | 4.98 ms                                                                | 4.77 ms: 1.04x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.70 ms: 1.04x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.04x faster                                                     |
| mako                       | 11.2 ms                                                                | 10.8 ms: 1.04x faster                                                     |
| comprehensions             | 16.6 us                                                                | 16.0 us: 1.04x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 693 ms: 1.04x faster                                                      |
| nqueens                    | 77.7 ms                                                                | 75.1 ms: 1.04x faster                                                     |
| 2to3                       | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.18 us: 1.03x faster                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.41 sec: 1.03x faster                                                    |
| regex_dna                  | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| logging_format             | 6.92 us                                                                | 6.73 us: 1.03x faster                                                     |
| chaos                      | 56.3 ms                                                                | 55.0 ms: 1.02x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 66.6 ms: 1.02x faster                                                     |
| pycparser                  | 1.12 sec                                                               | 1.09 sec: 1.02x faster                                                    |
| regex_v8                   | 23.2 ms                                                                | 22.7 ms: 1.02x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 83.9 ms: 1.02x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 371 ms: 1.01x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.01x faster                                                     |
| richards                   | 44.4 ms                                                                | 44.1 ms: 1.01x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 273 ms: 1.01x faster                                                      |
| unpickle_pure_python       | 208 us                                                                 | 209 us: 1.00x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 155 ms: 1.01x slower                                                      |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 99.6 ns: 1.01x slower                                                     |
| thrift                     | 772 us                                                                 | 784 us: 1.02x slower                                                      |
| django_template            | 34.2 ms                                                                | 34.7 ms: 1.02x slower                                                     |
| generators                 | 28.5 ms                                                                | 29.1 ms: 1.02x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 464 ms: 1.02x slower                                                      |
| raytrace                   | 250 ms                                                                 | 256 ms: 1.03x slower                                                      |
| nbody                      | 85.3 ms                                                                | 88.1 ms: 1.03x slower                                                     |
| coverage                   | 82.5 ms                                                                | 85.7 ms: 1.04x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.30 ms: 1.07x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 318 us: 1.09x slower                                                      |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.10x slower                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.62 ms: 1.21x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 4.08 ms: 1.23x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.33 ms: 1.44x slower                                                     |
| telco                      | 7.77 ms                                                                | 156 ms: 20.07x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 262 ms: 23.83x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (5): logging_simple, meteor_contest, python_startup_no_site, richards_super, xml_etree_process
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261220-3.16.0a3+dev-865a3af/bm-20261220-vultr-x86_64-python-865a3afdcdc3746a9fee-3.16.0a3+dev-865a3af.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.064x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.03x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x