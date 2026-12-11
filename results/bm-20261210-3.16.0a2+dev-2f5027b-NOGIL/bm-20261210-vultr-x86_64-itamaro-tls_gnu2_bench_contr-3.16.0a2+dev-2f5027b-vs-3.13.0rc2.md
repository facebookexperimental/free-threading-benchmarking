# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.101x slower
- HPT reliability: 99.88%
- HPT 99th percentile: 1.01x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 301 ms: 1.16x slower                                                       |
| docutils       | 2.63 sec                                                               | 2.86 sec: 1.09x slower                                                     |
| html5lib       | 68.6 ms                                                                | 67.6 ms: 1.02x faster                                                      |
| Geometric mean | (ref)                                                                  | 1.08x slower                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 742 ms: 1.21x faster                                                       |
| async_tree_io              | 881 ms                                                                 | 767 ms: 1.15x faster                                                       |
| async_generators           | 375 ms                                                                 | 329 ms: 1.14x faster                                                       |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 603 ms: 1.10x faster                                                       |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 594 ms: 1.07x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 433 ms: 1.06x faster                                                       |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                       |
| async_tree_none            | 353 ms                                                                 | 361 ms: 1.02x slower                                                       |
| async_tree_memoization_tg  | 410 ms                                                                 | 424 ms: 1.03x slower                                                       |
| async_tree_none_tg         | 333 ms                                                                 | 355 ms: 1.06x slower                                                       |
| coroutines                 | 23.3 ms                                                                | 28.1 ms: 1.20x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.04x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 178 ms: 1.22x faster                                                       |
| float          | 76.7 ms                                                                | 91.5 ms: 1.19x slower                                                      |
| nbody          | 85.3 ms                                                                | 143 ms: 1.67x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.18x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.78 ms: 1.16x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 20.8 ms: 1.12x faster                                                      |
| regex_dna      | 189 ms                                                                 | 177 ms: 1.07x faster                                                       |
| regex_compile  | 131 ms                                                                 | 176 ms: 1.34x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.01x faster                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.75 ms: 1.09x faster                                                      |
| xml_etree_iterparse  | 94.4 ms                                                                | 103 ms: 1.09x slower                                                       |
| xml_etree_parse      | 136 ms                                                                 | 150 ms: 1.10x slower                                                       |
| unpickle_pure_python | 208 us                                                                 | 236 us: 1.13x slower                                                       |
| json_loads           | 27.3 us                                                                | 31.9 us: 1.17x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 357 us: 1.22x slower                                                       |
| xml_etree_generate   | 85.4 ms                                                                | 107 ms: 1.26x slower                                                       |
| xml_etree_process    | 59.2 ms                                                                | 78.3 ms: 1.32x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.13x slower                                                               |

Benchmark hidden because not significant (1): tomli_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 9.21 ms: 1.24x slower                                                      |
| python_startup         | 11.0 ms                                                                | 13.8 ms: 1.25x slower                                                      |
| Geometric mean         | (ref)                                                                  | 1.25x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 43.0 ms: 1.26x slower                                                      |
| mako            | 11.2 ms                                                                | 15.2 ms: 1.35x slower                                                      |
| Geometric mean  | (ref)                                                                  | 1.30x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 119 ms: 2.66x faster                                                       |
| gc_traversal               | 3.32 ms                                                                | 1.83 ms: 1.81x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.38 sec: 1.69x faster                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 6.64 ms: 1.66x faster                                                      |
| deepcopy                   | 357 us                                                                 | 287 us: 1.25x faster                                                       |
| pidigits                   | 216 ms                                                                 | 178 ms: 1.22x faster                                                       |
| async_tree_io_tg           | 901 ms                                                                 | 742 ms: 1.21x faster                                                       |
| go                         | 141 ms                                                                 | 121 ms: 1.16x faster                                                       |
| typing_runtime_protocols   | 156 us                                                                 | 134 us: 1.16x faster                                                       |
| regex_effbot               | 3.21 ms                                                                | 2.78 ms: 1.16x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 767 ms: 1.15x faster                                                       |
| async_generators           | 375 ms                                                                 | 329 ms: 1.14x faster                                                       |
| deepcopy_memo              | 38.1 us                                                                | 33.7 us: 1.13x faster                                                      |
| regex_v8                   | 23.2 ms                                                                | 20.8 ms: 1.12x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 603 ms: 1.10x faster                                                       |
| json_dumps                 | 10.6 ms                                                                | 9.75 ms: 1.09x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 594 ms: 1.07x faster                                                       |
| regex_dna                  | 189 ms                                                                 | 177 ms: 1.07x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 433 ms: 1.06x faster                                                       |
| scimark_sor                | 134 ms                                                                 | 127 ms: 1.05x faster                                                       |
| dulwich_log                | 74.5 ms                                                                | 72.0 ms: 1.03x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                       |
| pathlib                    | 19.3 ms                                                                | 19.0 ms: 1.02x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 67.6 ms: 1.02x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 361 ms: 1.02x slower                                                       |
| deepcopy_reduce            | 3.12 us                                                                | 3.21 us: 1.03x slower                                                      |
| scimark_fft                | 348 ms                                                                 | 359 ms: 1.03x slower                                                       |
| create_gc_cycles           | 1.33 ms                                                                | 1.38 ms: 1.03x slower                                                      |
| pyflate                    | 449 ms                                                                 | 464 ms: 1.03x slower                                                       |
| async_tree_memoization_tg  | 410 ms                                                                 | 424 ms: 1.03x slower                                                       |
| bpe_tokeniser              | 4.46 sec                                                               | 4.67 sec: 1.05x slower                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 355 ms: 1.06x slower                                                       |
| spectral_norm              | 108 ms                                                                 | 117 ms: 1.08x slower                                                       |
| xml_etree_iterparse        | 94.4 ms                                                                | 103 ms: 1.09x slower                                                       |
| docutils                   | 2.63 sec                                                               | 2.86 sec: 1.09x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.22 sec: 1.09x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 150 ms: 1.10x slower                                                       |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 5.30 ms: 1.12x slower                                                      |
| scimark_lu                 | 112 ms                                                                 | 127 ms: 1.13x slower                                                       |
| pprint_safe_repr           | 719 ms                                                                 | 814 ms: 1.13x slower                                                       |
| unpickle_pure_python       | 208 us                                                                 | 236 us: 1.13x slower                                                       |
| logging_silent             | 98.2 ns                                                                | 112 ns: 1.14x slower                                                       |
| json                       | 4.98 ms                                                                | 5.72 ms: 1.15x slower                                                      |
| sympy_integrate            | 19.7 ms                                                                | 22.7 ms: 1.15x slower                                                      |
| hexiom                     | 5.95 ms                                                                | 6.85 ms: 1.15x slower                                                      |
| comprehensions             | 16.6 us                                                                | 19.1 us: 1.15x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.69 sec: 1.16x slower                                                     |
| 2to3                       | 259 ms                                                                 | 301 ms: 1.16x slower                                                       |
| json_loads                 | 27.3 us                                                                | 31.9 us: 1.17x slower                                                      |
| logging_format             | 6.92 us                                                                | 8.15 us: 1.18x slower                                                      |
| float                      | 76.7 ms                                                                | 91.5 ms: 1.19x slower                                                      |
| logging_simple             | 6.14 us                                                                | 7.40 us: 1.20x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 28.1 ms: 1.20x slower                                                      |
| richards                   | 44.4 ms                                                                | 53.5 ms: 1.21x slower                                                      |
| chaos                      | 56.3 ms                                                                | 68.1 ms: 1.21x slower                                                      |
| sympy_str                  | 274 ms                                                                 | 333 ms: 1.22x slower                                                       |
| scimark_monte_carlo        | 65.8 ms                                                                | 80.3 ms: 1.22x slower                                                      |
| richards_super             | 50.4 ms                                                                | 61.5 ms: 1.22x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 189 ms: 1.22x slower                                                       |
| pickle_pure_python         | 292 us                                                                 | 357 us: 1.22x slower                                                       |
| deltablue                  | 3.10 ms                                                                | 3.80 ms: 1.23x slower                                                      |
| nqueens                    | 77.7 ms                                                                | 95.5 ms: 1.23x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 9.21 ms: 1.24x slower                                                      |
| python_startup             | 11.0 ms                                                                | 13.8 ms: 1.25x slower                                                      |
| generators                 | 28.5 ms                                                                | 35.8 ms: 1.25x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 569 ms: 1.25x slower                                                       |
| xml_etree_generate         | 85.4 ms                                                                | 107 ms: 1.26x slower                                                       |
| django_template            | 34.2 ms                                                                | 43.0 ms: 1.26x slower                                                      |
| raytrace                   | 250 ms                                                                 | 323 ms: 1.29x slower                                                       |
| meteor_contest             | 101 ms                                                                 | 131 ms: 1.29x slower                                                       |
| thrift                     | 772 us                                                                 | 1.00 ms: 1.30x slower                                                      |
| xml_etree_process          | 59.2 ms                                                                | 78.3 ms: 1.32x slower                                                      |
| regex_compile              | 131 ms                                                                 | 176 ms: 1.34x slower                                                       |
| mako                       | 11.2 ms                                                                | 15.2 ms: 1.35x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 94.2 ms: 1.38x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 527 ms: 1.40x slower                                                       |
| bench_thread_pool          | 924 us                                                                 | 1.43 ms: 1.55x slower                                                      |
| coverage                   | 82.5 ms                                                                | 129 ms: 1.56x slower                                                       |
| nbody                      | 85.3 ms                                                                | 143 ms: 1.67x slower                                                       |
| telco                      | 7.77 ms                                                                | 176 ms: 22.67x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.11x slower                                                               |

Benchmark hidden because not significant (2): tomli_loads, sqlite_synth
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.101x slower

# HPT report

- Reliability score: 99.88% likely to be slow
- 90% likely to have a slowdown of 1.04x
- 95% likely to have a slowdown of 1.04x
- 99% likely to have a slowdown of 1.01x

# Memory
- memory change: 1.30x