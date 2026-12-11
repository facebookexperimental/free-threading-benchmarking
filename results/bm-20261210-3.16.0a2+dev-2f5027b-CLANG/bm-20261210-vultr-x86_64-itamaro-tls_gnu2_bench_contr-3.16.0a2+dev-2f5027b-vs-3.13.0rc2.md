# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.018x faster
- HPT reliability: 84.70%
- HPT 99th percentile: 1.00x faster
- Memory change: 1.18x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 264 ms: 1.02x slower                                                       |
| docutils       | 2.63 sec                                                               | 2.30 sec: 1.14x faster                                                     |
| html5lib       | 68.6 ms                                                                | 59.0 ms: 1.16x faster                                                      |
| Geometric mean | (ref)                                                                  | 1.09x faster                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 260 ms: 1.44x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 348 ms: 1.32x faster                                                       |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 520 ms: 1.28x faster                                                       |
| async_tree_io              | 881 ms                                                                 | 695 ms: 1.27x faster                                                       |
| async_tree_io_tg           | 901 ms                                                                 | 726 ms: 1.24x faster                                                       |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                       |
| async_tree_none            | 353 ms                                                                 | 293 ms: 1.21x faster                                                       |
| async_tree_memoization_tg  | 410 ms                                                                 | 356 ms: 1.15x faster                                                       |
| async_tree_none_tg         | 333 ms                                                                 | 293 ms: 1.14x faster                                                       |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                       |
| coroutines                 | 23.3 ms                                                                | 27.6 ms: 1.18x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.18x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 169 ms: 1.28x faster                                                       |
| float          | 76.7 ms                                                                | 75.1 ms: 1.02x faster                                                      |
| nbody          | 85.3 ms                                                                | 107 ms: 1.25x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.01x faster                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 21.9 ms: 1.06x faster                                                      |
| regex_dna      | 189 ms                                                                 | 185 ms: 1.02x faster                                                       |
| regex_effbot   | 3.21 ms                                                                | 3.19 ms: 1.01x faster                                                      |
| regex_compile  | 131 ms                                                                 | 152 ms: 1.16x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.02x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.44 ms: 1.26x faster                                                      |
| tomli_loads          | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 212 us: 1.02x slower                                                       |
| xml_etree_process    | 59.2 ms                                                                | 61.1 ms: 1.03x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 88.1 ms: 1.03x slower                                                      |
| json_loads           | 27.3 us                                                                | 28.4 us: 1.04x slower                                                      |
| xml_etree_iterparse  | 94.4 ms                                                                | 102 ms: 1.08x slower                                                       |
| pickle_pure_python   | 292 us                                                                 | 317 us: 1.09x slower                                                       |
| xml_etree_parse      | 136 ms                                                                 | 165 ms: 1.22x slower                                                       |
| Geometric mean       | (ref)                                                                  | 1.02x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup         | 11.0 ms                                                                | 11.6 ms: 1.05x slower                                                      |
| python_startup_no_site | 7.41 ms                                                                | 7.82 ms: 1.06x slower                                                      |
| Geometric mean         | (ref)                                                                  | 1.05x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                      |
| django_template | 34.2 ms                                                                | 36.6 ms: 1.07x slower                                                      |
| Geometric mean  | (ref)                                                                  | 1.03x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 109 ms: 2.91x faster                                                       |
| mdp                        | 2.34 sec                                                               | 1.20 sec: 1.95x faster                                                     |
| deepcopy                   | 357 us                                                                 | 238 us: 1.50x faster                                                       |
| typing_runtime_protocols   | 156 us                                                                 | 108 us: 1.44x faster                                                       |
| async_generators           | 375 ms                                                                 | 260 ms: 1.44x faster                                                       |
| deepcopy_memo              | 38.1 us                                                                | 27.6 us: 1.38x faster                                                      |
| go                         | 141 ms                                                                 | 105 ms: 1.34x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 348 ms: 1.32x faster                                                       |
| pidigits                   | 216 ms                                                                 | 169 ms: 1.28x faster                                                       |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 520 ms: 1.28x faster                                                       |
| async_tree_io              | 881 ms                                                                 | 695 ms: 1.27x faster                                                       |
| json_dumps                 | 10.6 ms                                                                | 8.44 ms: 1.26x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 726 ms: 1.24x faster                                                       |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 524 ms: 1.21x faster                                                       |
| async_tree_none            | 353 ms                                                                 | 293 ms: 1.21x faster                                                       |
| deepcopy_reduce            | 3.12 us                                                                | 2.65 us: 1.18x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 59.0 ms: 1.16x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 356 ms: 1.15x faster                                                       |
| docutils                   | 2.63 sec                                                               | 2.30 sec: 1.14x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 65.3 ms: 1.14x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 293 ms: 1.14x faster                                                       |
| scimark_sor                | 134 ms                                                                 | 118 ms: 1.13x faster                                                       |
| pyflate                    | 449 ms                                                                 | 400 ms: 1.12x faster                                                       |
| richards                   | 44.4 ms                                                                | 39.8 ms: 1.12x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 314 ms: 1.11x faster                                                       |
| richards_super             | 50.4 ms                                                                | 46.0 ms: 1.09x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 99.8 ms: 1.08x faster                                                      |
| scimark_lu                 | 112 ms                                                                 | 106 ms: 1.06x faster                                                       |
| regex_v8                   | 23.2 ms                                                                | 21.9 ms: 1.06x faster                                                      |
| comprehensions             | 16.6 us                                                                | 15.7 us: 1.06x faster                                                      |
| hexiom                     | 5.95 ms                                                                | 5.66 ms: 1.05x faster                                                      |
| logging_silent             | 98.2 ns                                                                | 93.6 ns: 1.05x faster                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 62.7 ms: 1.05x faster                                                      |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.05x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 18.5 ms: 1.04x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.93 sec: 1.04x faster                                                     |
| deltablue                  | 3.10 ms                                                                | 2.99 ms: 1.03x faster                                                      |
| logging_format             | 6.92 us                                                                | 6.71 us: 1.03x faster                                                      |
| float                      | 76.7 ms                                                                | 75.1 ms: 1.02x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 185 ms: 1.02x faster                                                       |
| logging_simple             | 6.14 us                                                                | 6.07 us: 1.01x faster                                                      |
| mako                       | 11.2 ms                                                                | 11.1 ms: 1.01x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 3.19 ms: 1.01x faster                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.48 sec: 1.01x slower                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.28 us: 1.01x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 157 ms: 1.02x slower                                                       |
| 2to3                       | 259 ms                                                                 | 264 ms: 1.02x slower                                                       |
| unpickle_pure_python       | 208 us                                                                 | 212 us: 1.02x slower                                                       |
| chaos                      | 56.3 ms                                                                | 57.5 ms: 1.02x slower                                                      |
| sympy_str                  | 274 ms                                                                 | 283 ms: 1.03x slower                                                       |
| pycparser                  | 1.12 sec                                                               | 1.15 sec: 1.03x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 61.1 ms: 1.03x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 88.1 ms: 1.03x slower                                                      |
| json_loads                 | 27.3 us                                                                | 28.4 us: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                       |
| python_startup             | 11.0 ms                                                                | 11.6 ms: 1.05x slower                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 7.82 ms: 1.06x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 72.2 ms: 1.06x slower                                                      |
| meteor_contest             | 101 ms                                                                 | 108 ms: 1.06x slower                                                       |
| thrift                     | 772 us                                                                 | 822 us: 1.07x slower                                                       |
| pprint_pformat             | 1.46 sec                                                               | 1.55 sec: 1.07x slower                                                     |
| nqueens                    | 77.7 ms                                                                | 83.1 ms: 1.07x slower                                                      |
| django_template            | 34.2 ms                                                                | 36.6 ms: 1.07x slower                                                      |
| pprint_safe_repr           | 719 ms                                                                 | 770 ms: 1.07x slower                                                       |
| raytrace                   | 250 ms                                                                 | 268 ms: 1.07x slower                                                       |
| json                       | 4.98 ms                                                                | 5.37 ms: 1.08x slower                                                      |
| xml_etree_iterparse        | 94.4 ms                                                                | 102 ms: 1.08x slower                                                       |
| sympy_expand               | 454 ms                                                                 | 490 ms: 1.08x slower                                                       |
| pickle_pure_python         | 292 us                                                                 | 317 us: 1.09x slower                                                       |
| generators                 | 28.5 ms                                                                | 31.4 ms: 1.10x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 416 ms: 1.11x slower                                                       |
| coverage                   | 82.5 ms                                                                | 91.6 ms: 1.11x slower                                                      |
| regex_compile              | 131 ms                                                                 | 152 ms: 1.16x slower                                                       |
| gc_traversal               | 3.32 ms                                                                | 3.85 ms: 1.16x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 27.6 ms: 1.18x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 165 ms: 1.22x slower                                                       |
| nbody                      | 85.3 ms                                                                | 107 ms: 1.25x slower                                                       |
| create_gc_cycles           | 1.33 ms                                                                | 1.77 ms: 1.33x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.32 ms: 1.43x slower                                                      |
| telco                      | 7.77 ms                                                                | 161 ms: 20.71x slower                                                      |
| bench_mp_pool              | 11.0 ms                                                                | 261 ms: 23.77x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.02x slower                                                               |

Benchmark hidden because not significant (1): scimark_sparse_mat_mult
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.018x faster

# HPT report

- Reliability score: 84.70% likely to be faster
- 90% likely to have a speedup of 1.00x
- 95% likely to have a speedup of 1.00x
- 99% likely to have a speedup of 1.00x

# Memory
- memory change: 1.18x