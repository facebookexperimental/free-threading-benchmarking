# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.026x faster
- HPT reliability: 91.19%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 261 ms: 1.01x slower                                                 |
| docutils       | 2.63 sec                                                               | 2.32 sec: 1.13x faster                                               |
| html5lib       | 68.6 ms                                                                | 59.5 ms: 1.15x faster                                                |
| Geometric mean | (ref)                                                                  | 1.09x faster                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 252 ms: 1.49x faster                                                 |
| async_tree_memoization     | 459 ms                                                                 | 349 ms: 1.32x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 689 ms: 1.28x faster                                                 |
| async_tree_io_tg           | 901 ms                                                                 | 712 ms: 1.27x faster                                                 |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 528 ms: 1.26x faster                                                 |
| async_tree_none            | 353 ms                                                                 | 293 ms: 1.21x faster                                                 |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 529 ms: 1.20x faster                                                 |
| async_tree_memoization_tg  | 410 ms                                                                 | 354 ms: 1.16x faster                                                 |
| async_tree_none_tg         | 333 ms                                                                 | 290 ms: 1.15x faster                                                 |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                 |
| coroutines                 | 23.3 ms                                                                | 25.0 ms: 1.07x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.19x faster                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 162 ms: 1.34x faster                                                 |
| float          | 76.7 ms                                                                | 74.6 ms: 1.03x faster                                                |
| nbody          | 85.3 ms                                                                | 98.9 ms: 1.16x slower                                                |
| Geometric mean | (ref)                                                                  | 1.06x faster                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.68 ms: 1.20x faster                                                |
| regex_v8       | 23.2 ms                                                                | 21.1 ms: 1.10x faster                                                |
| regex_dna      | 189 ms                                                                 | 176 ms: 1.07x faster                                                 |
| regex_compile  | 131 ms                                                                 | 151 ms: 1.15x slower                                                 |
| Geometric mean | (ref)                                                                  | 1.05x faster                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.55 ms: 1.24x faster                                                |
| tomli_loads          | 2.01 sec                                                               | 1.88 sec: 1.07x faster                                               |
| xml_etree_iterparse  | 94.4 ms                                                                | 93.2 ms: 1.01x faster                                                |
| unpickle_pure_python | 208 us                                                                 | 214 us: 1.03x slower                                                 |
| xml_etree_generate   | 85.4 ms                                                                | 87.9 ms: 1.03x slower                                                |
| json_loads           | 27.3 us                                                                | 28.3 us: 1.03x slower                                                |
| xml_etree_process    | 59.2 ms                                                                | 62.8 ms: 1.06x slower                                                |
| xml_etree_parse      | 136 ms                                                                 | 146 ms: 1.08x slower                                                 |
| pickle_pure_python   | 292 us                                                                 | 328 us: 1.13x slower                                                 |
| Geometric mean       | (ref)                                                                  | 1.00x slower                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.60 ms: 1.03x slower                                                |
| python_startup         | 11.0 ms                                                                | 11.4 ms: 1.03x slower                                                |
| Geometric mean         | (ref)                                                                  | 1.03x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.3 ms: 1.01x slower                                                |
| django_template | 34.2 ms                                                                | 37.2 ms: 1.09x slower                                                |
| Geometric mean  | (ref)                                                                  | 1.05x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 110 ms: 2.88x faster                                                 |
| mdp                        | 2.34 sec                                                               | 1.20 sec: 1.95x faster                                               |
| async_generators           | 375 ms                                                                 | 252 ms: 1.49x faster                                                 |
| deepcopy                   | 357 us                                                                 | 246 us: 1.45x faster                                                 |
| typing_runtime_protocols   | 156 us                                                                 | 111 us: 1.40x faster                                                 |
| deepcopy_memo              | 38.1 us                                                                | 28.3 us: 1.34x faster                                                |
| pidigits                   | 216 ms                                                                 | 162 ms: 1.34x faster                                                 |
| async_tree_memoization     | 459 ms                                                                 | 349 ms: 1.32x faster                                                 |
| go                         | 141 ms                                                                 | 108 ms: 1.30x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 689 ms: 1.28x faster                                                 |
| async_tree_io_tg           | 901 ms                                                                 | 712 ms: 1.27x faster                                                 |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 528 ms: 1.26x faster                                                 |
| json_dumps                 | 10.6 ms                                                                | 8.55 ms: 1.24x faster                                                |
| async_tree_none            | 353 ms                                                                 | 293 ms: 1.21x faster                                                 |
| regex_effbot               | 3.21 ms                                                                | 2.68 ms: 1.20x faster                                                |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 529 ms: 1.20x faster                                                 |
| scimark_sor                | 134 ms                                                                 | 113 ms: 1.18x faster                                                 |
| async_tree_memoization_tg  | 410 ms                                                                 | 354 ms: 1.16x faster                                                 |
| html5lib                   | 68.6 ms                                                                | 59.5 ms: 1.15x faster                                                |
| async_tree_none_tg         | 333 ms                                                                 | 290 ms: 1.15x faster                                                 |
| docutils                   | 2.63 sec                                                               | 2.32 sec: 1.13x faster                                               |
| deepcopy_reduce            | 3.12 us                                                                | 2.82 us: 1.11x faster                                                |
| dulwich_log                | 74.5 ms                                                                | 67.3 ms: 1.11x faster                                                |
| regex_v8                   | 23.2 ms                                                                | 21.1 ms: 1.10x faster                                                |
| scimark_fft                | 348 ms                                                                 | 319 ms: 1.09x faster                                                 |
| pyflate                    | 449 ms                                                                 | 417 ms: 1.08x faster                                                 |
| regex_dna                  | 189 ms                                                                 | 176 ms: 1.07x faster                                                 |
| tomli_loads                | 2.01 sec                                                               | 1.88 sec: 1.07x faster                                               |
| spectral_norm              | 108 ms                                                                 | 101 ms: 1.07x faster                                                 |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.45 ms: 1.07x faster                                                |
| pathlib                    | 19.3 ms                                                                | 18.3 ms: 1.05x faster                                                |
| scimark_monte_carlo        | 65.8 ms                                                                | 63.9 ms: 1.03x faster                                                |
| float                      | 76.7 ms                                                                | 74.6 ms: 1.03x faster                                                |
| bpe_tokeniser              | 4.46 sec                                                               | 4.33 sec: 1.03x faster                                               |
| sympy_integrate            | 19.7 ms                                                                | 19.2 ms: 1.03x faster                                                |
| xml_etree_iterparse        | 94.4 ms                                                                | 93.2 ms: 1.01x faster                                                |
| hexiom                     | 5.95 ms                                                                | 5.90 ms: 1.01x faster                                                |
| logging_format             | 6.92 us                                                                | 6.86 us: 1.01x faster                                                |
| generators                 | 28.5 ms                                                                | 28.4 ms: 1.01x faster                                                |
| richards                   | 44.4 ms                                                                | 44.6 ms: 1.01x slower                                                |
| 2to3                       | 259 ms                                                                 | 261 ms: 1.01x slower                                                 |
| comprehensions             | 16.6 us                                                                | 16.7 us: 1.01x slower                                                |
| mako                       | 11.2 ms                                                                | 11.3 ms: 1.01x slower                                                |
| richards_super             | 50.4 ms                                                                | 51.0 ms: 1.01x slower                                                |
| json                       | 4.98 ms                                                                | 5.07 ms: 1.02x slower                                                |
| pprint_safe_repr           | 719 ms                                                                 | 732 ms: 1.02x slower                                                 |
| pprint_pformat             | 1.46 sec                                                               | 1.48 sec: 1.02x slower                                               |
| logging_simple             | 6.14 us                                                                | 6.26 us: 1.02x slower                                                |
| sympy_sum                  | 154 ms                                                                 | 158 ms: 1.02x slower                                                 |
| python_startup_no_site     | 7.41 ms                                                                | 7.60 ms: 1.03x slower                                                |
| unpickle_pure_python       | 208 us                                                                 | 214 us: 1.03x slower                                                 |
| xml_etree_generate         | 85.4 ms                                                                | 87.9 ms: 1.03x slower                                                |
| sympy_str                  | 274 ms                                                                 | 282 ms: 1.03x slower                                                 |
| nqueens                    | 77.7 ms                                                                | 80.0 ms: 1.03x slower                                                |
| logging_silent             | 98.2 ns                                                                | 101 ns: 1.03x slower                                                 |
| python_startup             | 11.0 ms                                                                | 11.4 ms: 1.03x slower                                                |
| chaos                      | 56.3 ms                                                                | 58.1 ms: 1.03x slower                                                |
| json_loads                 | 27.3 us                                                                | 28.3 us: 1.03x slower                                                |
| meteor_contest             | 101 ms                                                                 | 105 ms: 1.04x slower                                                 |
| crypto_pyaes               | 68.2 ms                                                                | 71.0 ms: 1.04x slower                                                |
| pycparser                  | 1.12 sec                                                               | 1.17 sec: 1.05x slower                                               |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                 |
| raytrace                   | 250 ms                                                                 | 265 ms: 1.06x slower                                                 |
| xml_etree_process          | 59.2 ms                                                                | 62.8 ms: 1.06x slower                                                |
| sympy_expand               | 454 ms                                                                 | 485 ms: 1.07x slower                                                 |
| coroutines                 | 23.3 ms                                                                | 25.0 ms: 1.07x slower                                                |
| xml_etree_parse            | 136 ms                                                                 | 146 ms: 1.08x slower                                                 |
| thrift                     | 772 us                                                                 | 833 us: 1.08x slower                                                 |
| fannkuch                   | 376 ms                                                                 | 407 ms: 1.08x slower                                                 |
| coverage                   | 82.5 ms                                                                | 89.4 ms: 1.08x slower                                                |
| deltablue                  | 3.10 ms                                                                | 3.36 ms: 1.08x slower                                                |
| django_template            | 34.2 ms                                                                | 37.2 ms: 1.09x slower                                                |
| gc_traversal               | 3.32 ms                                                                | 3.63 ms: 1.09x slower                                                |
| pickle_pure_python         | 292 us                                                                 | 328 us: 1.13x slower                                                 |
| regex_compile              | 131 ms                                                                 | 151 ms: 1.15x slower                                                 |
| nbody                      | 85.3 ms                                                                | 98.9 ms: 1.16x slower                                                |
| create_gc_cycles           | 1.33 ms                                                                | 1.61 ms: 1.21x slower                                                |
| bench_thread_pool          | 924 us                                                                 | 1.36 ms: 1.47x slower                                                |
| telco                      | 7.77 ms                                                                | 159 ms: 20.48x slower                                                |
| bench_mp_pool              | 11.0 ms                                                                | 278 ms: 25.32x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.02x slower                                                         |

Benchmark hidden because not significant (2): scimark_lu, sqlite_synth
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.026x faster

# HPT report

- Reliability score: 91.19% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.14x