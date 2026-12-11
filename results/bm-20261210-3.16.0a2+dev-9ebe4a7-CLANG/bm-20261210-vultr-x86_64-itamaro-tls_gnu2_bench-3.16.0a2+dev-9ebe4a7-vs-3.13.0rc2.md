# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.046x faster
- HPT reliability: 99.56%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.18x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 258 ms: 1.01x faster                                                 |
| docutils       | 2.63 sec                                                               | 2.26 sec: 1.16x faster                                               |
| html5lib       | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 249 ms: 1.51x faster                                                 |
| async_tree_memoization     | 459 ms                                                                 | 343 ms: 1.34x faster                                                 |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 515 ms: 1.29x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 682 ms: 1.29x faster                                                 |
| async_tree_io_tg           | 901 ms                                                                 | 709 ms: 1.27x faster                                                 |
| async_tree_none            | 353 ms                                                                 | 287 ms: 1.23x faster                                                 |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 521 ms: 1.22x faster                                                 |
| async_tree_memoization_tg  | 410 ms                                                                 | 351 ms: 1.17x faster                                                 |
| async_tree_none_tg         | 333 ms                                                                 | 287 ms: 1.16x faster                                                 |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                 |
| coroutines                 | 23.3 ms                                                                | 25.3 ms: 1.08x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.20x faster                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 170 ms: 1.27x faster                                                 |
| float          | 76.7 ms                                                                | 72.1 ms: 1.06x faster                                                |
| nbody          | 85.3 ms                                                                | 97.7 ms: 1.14x slower                                                |
| Geometric mean | (ref)                                                                  | 1.06x faster                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 22.4 ms: 1.03x faster                                                |
| regex_effbot   | 3.21 ms                                                                | 3.23 ms: 1.01x slower                                                |
| regex_dna      | 189 ms                                                                 | 193 ms: 1.03x slower                                                 |
| regex_compile  | 131 ms                                                                 | 149 ms: 1.13x slower                                                 |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.58 ms: 1.24x faster                                                |
| tomli_loads          | 2.01 sec                                                               | 1.79 sec: 1.13x faster                                               |
| unpickle_pure_python | 208 us                                                                 | 208 us: 1.00x faster                                                 |
| xml_etree_iterparse  | 94.4 ms                                                                | 95.7 ms: 1.01x slower                                                |
| pickle_pure_python   | 292 us                                                                 | 316 us: 1.08x slower                                                 |
| xml_etree_parse      | 136 ms                                                                 | 157 ms: 1.16x slower                                                 |
| Geometric mean       | (ref)                                                                  | 1.01x faster                                                         |

Benchmark hidden because not significant (3): xml_etree_process, xml_etree_generate, json_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.83 ms: 1.06x slower                                                |
| python_startup         | 11.0 ms                                                                | 11.7 ms: 1.06x slower                                                |
| Geometric mean         | (ref)                                                                  | 1.06x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                |
| django_template | 34.2 ms                                                                | 34.8 ms: 1.02x slower                                                |
| Geometric mean  | (ref)                                                                  | 1.00x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 108 ms: 2.95x faster                                                 |
| mdp                        | 2.34 sec                                                               | 1.17 sec: 2.00x faster                                               |
| deepcopy                   | 357 us                                                                 | 232 us: 1.54x faster                                                 |
| async_generators           | 375 ms                                                                 | 249 ms: 1.51x faster                                                 |
| typing_runtime_protocols   | 156 us                                                                 | 107 us: 1.45x faster                                                 |
| deepcopy_memo              | 38.1 us                                                                | 27.6 us: 1.38x faster                                                |
| go                         | 141 ms                                                                 | 102 ms: 1.38x faster                                                 |
| async_tree_memoization     | 459 ms                                                                 | 343 ms: 1.34x faster                                                 |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 515 ms: 1.29x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 682 ms: 1.29x faster                                                 |
| async_tree_io_tg           | 901 ms                                                                 | 709 ms: 1.27x faster                                                 |
| pidigits                   | 216 ms                                                                 | 170 ms: 1.27x faster                                                 |
| json_dumps                 | 10.6 ms                                                                | 8.58 ms: 1.24x faster                                                |
| async_tree_none            | 353 ms                                                                 | 287 ms: 1.23x faster                                                 |
| deepcopy_reduce            | 3.12 us                                                                | 2.55 us: 1.22x faster                                                |
| scimark_sor                | 134 ms                                                                 | 110 ms: 1.22x faster                                                 |
| spectral_norm              | 108 ms                                                                 | 88.4 ms: 1.22x faster                                                |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 521 ms: 1.22x faster                                                 |
| html5lib                   | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                |
| scimark_fft                | 348 ms                                                                 | 294 ms: 1.18x faster                                                 |
| pyflate                    | 449 ms                                                                 | 382 ms: 1.18x faster                                                 |
| async_tree_memoization_tg  | 410 ms                                                                 | 351 ms: 1.17x faster                                                 |
| docutils                   | 2.63 sec                                                               | 2.26 sec: 1.16x faster                                               |
| async_tree_none_tg         | 333 ms                                                                 | 287 ms: 1.16x faster                                                 |
| tomli_loads                | 2.01 sec                                                               | 1.79 sec: 1.13x faster                                               |
| dulwich_log                | 74.5 ms                                                                | 66.4 ms: 1.12x faster                                                |
| richards                   | 44.4 ms                                                                | 39.8 ms: 1.12x faster                                                |
| scimark_monte_carlo        | 65.8 ms                                                                | 59.6 ms: 1.10x faster                                                |
| scimark_lu                 | 112 ms                                                                 | 102 ms: 1.10x faster                                                 |
| richards_super             | 50.4 ms                                                                | 45.9 ms: 1.10x faster                                                |
| comprehensions             | 16.6 us                                                                | 15.2 us: 1.09x faster                                                |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.36 ms: 1.09x faster                                                |
| pathlib                    | 19.3 ms                                                                | 17.7 ms: 1.09x faster                                                |
| float                      | 76.7 ms                                                                | 72.1 ms: 1.06x faster                                                |
| bpe_tokeniser              | 4.46 sec                                                               | 4.19 sec: 1.06x faster                                               |
| hexiom                     | 5.95 ms                                                                | 5.61 ms: 1.06x faster                                                |
| logging_simple             | 6.14 us                                                                | 5.79 us: 1.06x faster                                                |
| sympy_integrate            | 19.7 ms                                                                | 18.7 ms: 1.06x faster                                                |
| chaos                      | 56.3 ms                                                                | 53.3 ms: 1.06x faster                                                |
| logging_silent             | 98.2 ns                                                                | 93.5 ns: 1.05x faster                                                |
| deltablue                  | 3.10 ms                                                                | 2.95 ms: 1.05x faster                                                |
| logging_format             | 6.92 us                                                                | 6.60 us: 1.05x faster                                                |
| pycparser                  | 1.12 sec                                                               | 1.08 sec: 1.04x faster                                               |
| regex_v8                   | 23.2 ms                                                                | 22.4 ms: 1.03x faster                                                |
| nqueens                    | 77.7 ms                                                                | 76.4 ms: 1.02x faster                                                |
| mako                       | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                |
| 2to3                       | 259 ms                                                                 | 258 ms: 1.01x faster                                                 |
| unpickle_pure_python       | 208 us                                                                 | 208 us: 1.00x faster                                                 |
| regex_effbot               | 3.21 ms                                                                | 3.23 ms: 1.01x slower                                                |
| sympy_sum                  | 154 ms                                                                 | 155 ms: 1.01x slower                                                 |
| sympy_str                  | 274 ms                                                                 | 276 ms: 1.01x slower                                                 |
| xml_etree_iterparse        | 94.4 ms                                                                | 95.7 ms: 1.01x slower                                                |
| django_template            | 34.2 ms                                                                | 34.8 ms: 1.02x slower                                                |
| raytrace                   | 250 ms                                                                 | 255 ms: 1.02x slower                                                 |
| regex_dna                  | 189 ms                                                                 | 193 ms: 1.03x slower                                                 |
| json                       | 4.98 ms                                                                | 5.16 ms: 1.04x slower                                                |
| crypto_pyaes               | 68.2 ms                                                                | 70.8 ms: 1.04x slower                                                |
| fannkuch                   | 376 ms                                                                 | 391 ms: 1.04x slower                                                 |
| pprint_safe_repr           | 719 ms                                                                 | 750 ms: 1.04x slower                                                 |
| generators                 | 28.5 ms                                                                | 29.8 ms: 1.04x slower                                                |
| pprint_pformat             | 1.46 sec                                                               | 1.53 sec: 1.05x slower                                               |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                 |
| python_startup_no_site     | 7.41 ms                                                                | 7.83 ms: 1.06x slower                                                |
| python_startup             | 11.0 ms                                                                | 11.7 ms: 1.06x slower                                                |
| meteor_contest             | 101 ms                                                                 | 107 ms: 1.06x slower                                                 |
| coverage                   | 82.5 ms                                                                | 87.4 ms: 1.06x slower                                                |
| sympy_expand               | 454 ms                                                                 | 482 ms: 1.06x slower                                                 |
| thrift                     | 772 us                                                                 | 826 us: 1.07x slower                                                 |
| pickle_pure_python         | 292 us                                                                 | 316 us: 1.08x slower                                                 |
| coroutines                 | 23.3 ms                                                                | 25.3 ms: 1.08x slower                                                |
| regex_compile              | 131 ms                                                                 | 149 ms: 1.13x slower                                                 |
| nbody                      | 85.3 ms                                                                | 97.7 ms: 1.14x slower                                                |
| xml_etree_parse            | 136 ms                                                                 | 157 ms: 1.16x slower                                                 |
| gc_traversal               | 3.32 ms                                                                | 4.02 ms: 1.21x slower                                                |
| create_gc_cycles           | 1.33 ms                                                                | 1.76 ms: 1.32x slower                                                |
| bench_thread_pool          | 924 us                                                                 | 1.32 ms: 1.43x slower                                                |
| telco                      | 7.77 ms                                                                | 158 ms: 20.28x slower                                                |
| bench_mp_pool              | 11.0 ms                                                                | 254 ms: 23.11x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.00x faster                                                         |

Benchmark hidden because not significant (4): sqlite_synth, xml_etree_process, xml_etree_generate, json_loads
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9ebe4a7-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.046x faster

# HPT report

- Reliability score: 99.56% likely to be faster
- 90% likely to have a speedup of 1.03x
- 95% likely to have a speedup of 1.02x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.18x