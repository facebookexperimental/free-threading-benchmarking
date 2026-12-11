# Results vs. 3.12.6

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.054x faster
- HPT reliability: 99.50%
- HPT 99th percentile: 1.01x faster
- Memory change: 1.20x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 264 ms: 1.00x slower                                                       |
| docutils       | 2.64 sec                                               | 2.30 sec: 1.15x faster                                                     |
| html5lib       | 63.6 ms                                                | 59.0 ms: 1.08x faster                                                      |
| Geometric mean | (ref)                                                  | 1.07x faster                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_tree_memoization     | 555 ms                                                 | 348 ms: 1.59x faster                                                       |
| async_tree_none            | 464 ms                                                 | 293 ms: 1.59x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 356 ms: 1.57x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 695 ms: 1.56x faster                                                       |
| async_tree_io_tg           | 1.11 sec                                               | 726 ms: 1.53x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 293 ms: 1.52x faster                                                       |
| async_generators           | 384 ms                                                 | 260 ms: 1.48x faster                                                       |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                       |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 520 ms: 1.38x faster                                                       |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                       |
| coroutines                 | 23.9 ms                                                | 27.6 ms: 1.15x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.38x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 169 ms: 1.09x faster                                                       |
| float          | 80.8 ms                                                | 75.1 ms: 1.08x faster                                                      |
| nbody          | 89.3 ms                                                | 107 ms: 1.20x slower                                                       |
| Geometric mean | (ref)                                                  | 1.01x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 3.19 ms: 1.01x slower                                                      |
| regex_v8       | 20.6 ms                                                | 21.9 ms: 1.06x slower                                                      |
| regex_compile  | 142 ms                                                 | 152 ms: 1.07x slower                                                       |
| regex_dna      | 168 ms                                                 | 185 ms: 1.10x slower                                                       |
| Geometric mean | (ref)                                                  | 1.06x slower                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.44 ms: 1.23x faster                                                      |
| tomli_loads          | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 212 us: 1.04x faster                                                       |
| pickle_pure_python   | 308 us                                                 | 317 us: 1.03x slower                                                       |
| xml_etree_generate   | 85.2 ms                                                | 88.1 ms: 1.03x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 61.1 ms: 1.04x slower                                                      |
| xml_etree_iterparse  | 96.7 ms                                                | 102 ms: 1.05x slower                                                       |
| json_loads           | 26.5 us                                                | 28.4 us: 1.07x slower                                                      |
| xml_etree_parse      | 139 ms                                                 | 165 ms: 1.19x slower                                                       |
| Geometric mean       | (ref)                                                  | 1.01x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.82 ms: 1.09x slower                                                      |
| python_startup         | 9.93 ms                                                | 11.6 ms: 1.17x slower                                                      |
| Geometric mean         | (ref)                                                  | 1.13x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 11.1 ms: 1.01x slower                                                      |
| django_template | 34.7 ms                                                | 36.6 ms: 1.05x slower                                                      |
| Geometric mean  | (ref)                                                  | 1.03x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 109 ms: 2.92x faster                                                       |
| mdp                        | 2.42 sec                                               | 1.20 sec: 2.01x faster                                                     |
| async_tree_memoization     | 555 ms                                                 | 348 ms: 1.59x faster                                                       |
| async_tree_none            | 464 ms                                                 | 293 ms: 1.59x faster                                                       |
| async_tree_memoization_tg  | 560 ms                                                 | 356 ms: 1.57x faster                                                       |
| async_tree_io              | 1.08 sec                                               | 695 ms: 1.56x faster                                                       |
| async_tree_io_tg           | 1.11 sec                                               | 726 ms: 1.53x faster                                                       |
| async_tree_none_tg         | 446 ms                                                 | 293 ms: 1.52x faster                                                       |
| typing_runtime_protocols   | 163 us                                                 | 108 us: 1.51x faster                                                       |
| async_generators           | 384 ms                                                 | 260 ms: 1.48x faster                                                       |
| deepcopy                   | 352 us                                                 | 238 us: 1.48x faster                                                       |
| deepcopy_memo              | 40.3 us                                                | 27.6 us: 1.46x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 524 ms: 1.38x faster                                                       |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 520 ms: 1.38x faster                                                       |
| go                         | 139 ms                                                 | 105 ms: 1.33x faster                                                       |
| comprehensions             | 19.8 us                                                | 15.7 us: 1.27x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 8.44 ms: 1.23x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 65.3 ms: 1.21x faster                                                      |
| pathlib                    | 21.5 ms                                                | 18.5 ms: 1.16x faster                                                      |
| logging_silent             | 109 ns                                                 | 93.6 ns: 1.16x faster                                                      |
| deepcopy_reduce            | 3.08 us                                                | 2.65 us: 1.16x faster                                                      |
| richards                   | 45.9 ms                                                | 39.8 ms: 1.16x faster                                                      |
| deltablue                  | 3.45 ms                                                | 2.99 ms: 1.15x faster                                                      |
| docutils                   | 2.64 sec                                               | 2.30 sec: 1.15x faster                                                     |
| richards_super             | 51.9 ms                                                | 46.0 ms: 1.13x faster                                                      |
| pyflate                    | 448 ms                                                 | 400 ms: 1.12x faster                                                       |
| raytrace                   | 299 ms                                                 | 268 ms: 1.12x faster                                                       |
| spectral_norm              | 110 ms                                                 | 99.8 ms: 1.10x faster                                                      |
| scimark_sor                | 130 ms                                                 | 118 ms: 1.10x faster                                                       |
| logging_format             | 7.35 us                                                | 6.71 us: 1.10x faster                                                      |
| chaos                      | 62.8 ms                                                | 57.5 ms: 1.09x faster                                                      |
| logging_simple             | 6.63 us                                                | 6.07 us: 1.09x faster                                                      |
| pidigits                   | 184 ms                                                 | 169 ms: 1.09x faster                                                       |
| scimark_monte_carlo        | 68.4 ms                                                | 62.7 ms: 1.09x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.93 sec: 1.09x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.66 ms: 1.09x faster                                                      |
| sympy_integrate            | 20.5 ms                                                | 18.9 ms: 1.09x faster                                                      |
| scimark_fft                | 342 ms                                                 | 314 ms: 1.09x faster                                                       |
| html5lib                   | 63.6 ms                                                | 59.0 ms: 1.08x faster                                                      |
| scimark_lu                 | 114 ms                                                 | 106 ms: 1.08x faster                                                       |
| float                      | 80.8 ms                                                | 75.1 ms: 1.08x faster                                                      |
| crypto_pyaes               | 76.6 ms                                                | 72.2 ms: 1.06x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 157 ms: 1.06x faster                                                       |
| bpe_tokeniser              | 4.74 sec                                               | 4.48 sec: 1.06x faster                                                     |
| unpickle_pure_python       | 221 us                                                 | 212 us: 1.04x faster                                                       |
| sympy_str                  | 292 ms                                                 | 283 ms: 1.03x faster                                                       |
| generators                 | 32.2 ms                                                | 31.4 ms: 1.03x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.15 sec: 1.01x faster                                                     |
| 2to3                       | 264 ms                                                 | 264 ms: 1.00x slower                                                       |
| regex_effbot               | 3.17 ms                                                | 3.19 ms: 1.01x slower                                                      |
| mako                       | 11.0 ms                                                | 11.1 ms: 1.01x slower                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.55 sec: 1.02x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 317 us: 1.03x slower                                                       |
| xml_etree_generate         | 85.2 ms                                                | 88.1 ms: 1.03x slower                                                      |
| sqlite_synth               | 2.20 us                                                | 2.28 us: 1.04x slower                                                      |
| pprint_safe_repr           | 743 ms                                                 | 770 ms: 1.04x slower                                                       |
| xml_etree_process          | 59.0 ms                                                | 61.1 ms: 1.04x slower                                                      |
| nqueens                    | 80.1 ms                                                | 83.1 ms: 1.04x slower                                                      |
| thrift                     | 791 us                                                 | 822 us: 1.04x slower                                                       |
| meteor_contest             | 104 ms                                                 | 108 ms: 1.04x slower                                                       |
| sympy_expand               | 468 ms                                                 | 490 ms: 1.05x slower                                                       |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                       |
| xml_etree_iterparse        | 96.7 ms                                                | 102 ms: 1.05x slower                                                       |
| django_template            | 34.7 ms                                                | 36.6 ms: 1.05x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 21.9 ms: 1.06x slower                                                      |
| json                       | 5.02 ms                                                | 5.37 ms: 1.07x slower                                                      |
| regex_compile              | 142 ms                                                 | 152 ms: 1.07x slower                                                       |
| json_loads                 | 26.5 us                                                | 28.4 us: 1.07x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.76 ms: 1.08x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.82 ms: 1.09x slower                                                      |
| regex_dna                  | 168 ms                                                 | 185 ms: 1.10x slower                                                       |
| gc_traversal               | 3.46 ms                                                | 3.85 ms: 1.11x slower                                                      |
| fannkuch                   | 372 ms                                                 | 416 ms: 1.12x slower                                                       |
| coroutines                 | 23.9 ms                                                | 27.6 ms: 1.15x slower                                                      |
| python_startup             | 9.93 ms                                                | 11.6 ms: 1.17x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 165 ms: 1.19x slower                                                       |
| nbody                      | 89.3 ms                                                | 107 ms: 1.20x slower                                                       |
| coverage                   | 71.4 ms                                                | 91.6 ms: 1.28x slower                                                      |
| bench_thread_pool          | 941 us                                                 | 1.32 ms: 1.41x slower                                                      |
| create_gc_cycles           | 1.09 ms                                                | 1.77 ms: 1.62x slower                                                      |
| bench_mp_pool              | 10.8 ms                                                | 261 ms: 24.22x slower                                                      |
| telco                      | 6.53 ms                                                | 161 ms: 24.67x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.01x faster                                                               |
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b-CLANG/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.054x faster

# HPT report

- Reliability score: 99.50% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.02x
- 99% likely to have a speedup of 1.01x

# Memory
- memory change: 1.20x