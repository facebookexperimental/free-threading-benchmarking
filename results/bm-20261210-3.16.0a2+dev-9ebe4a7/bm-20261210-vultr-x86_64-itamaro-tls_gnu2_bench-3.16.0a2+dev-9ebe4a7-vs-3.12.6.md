# Results vs. 3.12.6

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.062x faster
- HPT reliability: 99.98%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.16x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 261 ms: 1.01x faster                                                 |
| docutils       | 2.64 sec                                               | 2.32 sec: 1.14x faster                                               |
| html5lib       | 63.6 ms                                                | 59.5 ms: 1.07x faster                                                |
| Geometric mean | (ref)                                                  | 1.07x faster                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_tree_memoization     | 555 ms                                                 | 349 ms: 1.59x faster                                                 |
| async_tree_none            | 464 ms                                                 | 293 ms: 1.59x faster                                                 |
| async_tree_memoization_tg  | 560 ms                                                 | 354 ms: 1.58x faster                                                 |
| async_tree_io              | 1.08 sec                                               | 689 ms: 1.57x faster                                                 |
| async_tree_io_tg           | 1.11 sec                                               | 712 ms: 1.56x faster                                                 |
| async_tree_none_tg         | 446 ms                                                 | 290 ms: 1.54x faster                                                 |
| async_generators           | 384 ms                                                 | 252 ms: 1.53x faster                                                 |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 529 ms: 1.36x faster                                                 |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 528 ms: 1.35x faster                                                 |
| coroutines                 | 23.9 ms                                                | 25.0 ms: 1.04x slower                                                |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                 |
| Geometric mean             | (ref)                                                  | 1.39x faster                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 162 ms: 1.14x faster                                                 |
| float          | 80.8 ms                                                | 74.6 ms: 1.08x faster                                                |
| nbody          | 89.3 ms                                                | 98.9 ms: 1.11x slower                                                |
| Geometric mean | (ref)                                                  | 1.04x faster                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.68 ms: 1.18x faster                                                |
| regex_v8       | 20.6 ms                                                | 21.1 ms: 1.03x slower                                                |
| regex_dna      | 168 ms                                                 | 176 ms: 1.05x slower                                                 |
| regex_compile  | 142 ms                                                 | 151 ms: 1.06x slower                                                 |
| Geometric mean | (ref)                                                  | 1.01x faster                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.55 ms: 1.21x faster                                                |
| tomli_loads          | 2.11 sec                                               | 1.88 sec: 1.12x faster                                               |
| xml_etree_iterparse  | 96.7 ms                                                | 93.2 ms: 1.04x faster                                                |
| unpickle_pure_python | 221 us                                                 | 214 us: 1.03x faster                                                 |
| xml_etree_generate   | 85.2 ms                                                | 87.9 ms: 1.03x slower                                                |
| xml_etree_parse      | 139 ms                                                 | 146 ms: 1.05x slower                                                 |
| xml_etree_process    | 59.0 ms                                                | 62.8 ms: 1.06x slower                                                |
| json_loads           | 26.5 us                                                | 28.3 us: 1.07x slower                                                |
| pickle_pure_python   | 308 us                                                 | 328 us: 1.07x slower                                                 |
| Geometric mean       | (ref)                                                  | 1.01x faster                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.60 ms: 1.06x slower                                                |
| python_startup         | 9.93 ms                                                | 11.4 ms: 1.14x slower                                                |
| Geometric mean         | (ref)                                                  | 1.10x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 11.3 ms: 1.03x slower                                                |
| django_template | 34.7 ms                                                | 37.2 ms: 1.07x slower                                                |
| Geometric mean  | (ref)                                                  | 1.05x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 110 ms: 2.89x faster                                                 |
| mdp                        | 2.42 sec                                               | 1.20 sec: 2.02x faster                                               |
| async_tree_memoization     | 555 ms                                                 | 349 ms: 1.59x faster                                                 |
| async_tree_none            | 464 ms                                                 | 293 ms: 1.59x faster                                                 |
| async_tree_memoization_tg  | 560 ms                                                 | 354 ms: 1.58x faster                                                 |
| async_tree_io              | 1.08 sec                                               | 689 ms: 1.57x faster                                                 |
| async_tree_io_tg           | 1.11 sec                                               | 712 ms: 1.56x faster                                                 |
| async_tree_none_tg         | 446 ms                                                 | 290 ms: 1.54x faster                                                 |
| async_generators           | 384 ms                                                 | 252 ms: 1.53x faster                                                 |
| typing_runtime_protocols   | 163 us                                                 | 111 us: 1.47x faster                                                 |
| deepcopy                   | 352 us                                                 | 246 us: 1.43x faster                                                 |
| deepcopy_memo              | 40.3 us                                                | 28.3 us: 1.42x faster                                                |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 529 ms: 1.36x faster                                                 |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 528 ms: 1.35x faster                                                 |
| go                         | 139 ms                                                 | 108 ms: 1.29x faster                                                 |
| json_dumps                 | 10.4 ms                                                | 8.55 ms: 1.21x faster                                                |
| comprehensions             | 19.8 us                                                | 16.7 us: 1.18x faster                                                |
| regex_effbot               | 3.17 ms                                                | 2.68 ms: 1.18x faster                                                |
| pathlib                    | 21.5 ms                                                | 18.3 ms: 1.18x faster                                                |
| dulwich_log                | 78.9 ms                                                | 67.3 ms: 1.17x faster                                                |
| scimark_sor                | 130 ms                                                 | 113 ms: 1.14x faster                                                 |
| pidigits                   | 184 ms                                                 | 162 ms: 1.14x faster                                                 |
| docutils                   | 2.64 sec                                               | 2.32 sec: 1.14x faster                                               |
| generators                 | 32.2 ms                                                | 28.4 ms: 1.14x faster                                                |
| raytrace                   | 299 ms                                                 | 265 ms: 1.13x faster                                                 |
| tomli_loads                | 2.11 sec                                               | 1.88 sec: 1.12x faster                                               |
| spectral_norm              | 110 ms                                                 | 101 ms: 1.09x faster                                                 |
| bpe_tokeniser              | 4.74 sec                                               | 4.33 sec: 1.09x faster                                               |
| deepcopy_reduce            | 3.08 us                                                | 2.82 us: 1.09x faster                                                |
| float                      | 80.8 ms                                                | 74.6 ms: 1.08x faster                                                |
| chaos                      | 62.8 ms                                                | 58.1 ms: 1.08x faster                                                |
| crypto_pyaes               | 76.6 ms                                                | 71.0 ms: 1.08x faster                                                |
| logging_silent             | 109 ns                                                 | 101 ns: 1.08x faster                                                 |
| pyflate                    | 448 ms                                                 | 417 ms: 1.07x faster                                                 |
| scimark_monte_carlo        | 68.4 ms                                                | 63.9 ms: 1.07x faster                                                |
| scimark_fft                | 342 ms                                                 | 319 ms: 1.07x faster                                                 |
| logging_format             | 7.35 us                                                | 6.86 us: 1.07x faster                                                |
| sympy_integrate            | 20.5 ms                                                | 19.2 ms: 1.07x faster                                                |
| html5lib                   | 63.6 ms                                                | 59.5 ms: 1.07x faster                                                |
| logging_simple             | 6.63 us                                                | 6.26 us: 1.06x faster                                                |
| sympy_sum                  | 166 ms                                                 | 158 ms: 1.05x faster                                                 |
| hexiom                     | 6.17 ms                                                | 5.90 ms: 1.05x faster                                                |
| xml_etree_iterparse        | 96.7 ms                                                | 93.2 ms: 1.04x faster                                                |
| sympy_str                  | 292 ms                                                 | 282 ms: 1.03x faster                                                 |
| unpickle_pure_python       | 221 us                                                 | 214 us: 1.03x faster                                                 |
| richards                   | 45.9 ms                                                | 44.6 ms: 1.03x faster                                                |
| deltablue                  | 3.45 ms                                                | 3.36 ms: 1.03x faster                                                |
| pprint_pformat             | 1.52 sec                                               | 1.48 sec: 1.02x faster                                               |
| scimark_lu                 | 114 ms                                                 | 112 ms: 1.02x faster                                                 |
| richards_super             | 51.9 ms                                                | 51.0 ms: 1.02x faster                                                |
| pprint_safe_repr           | 743 ms                                                 | 732 ms: 1.01x faster                                                 |
| 2to3                       | 264 ms                                                 | 261 ms: 1.01x faster                                                 |
| pycparser                  | 1.17 sec                                               | 1.17 sec: 1.00x slower                                               |
| json                       | 5.02 ms                                                | 5.07 ms: 1.01x slower                                                |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.45 ms: 1.01x slower                                                |
| meteor_contest             | 104 ms                                                 | 105 ms: 1.02x slower                                                 |
| regex_v8                   | 20.6 ms                                                | 21.1 ms: 1.03x slower                                                |
| mako                       | 11.0 ms                                                | 11.3 ms: 1.03x slower                                                |
| xml_etree_generate         | 85.2 ms                                                | 87.9 ms: 1.03x slower                                                |
| sqlite_synth               | 2.20 us                                                | 2.27 us: 1.03x slower                                                |
| sympy_expand               | 468 ms                                                 | 485 ms: 1.04x slower                                                 |
| coroutines                 | 23.9 ms                                                | 25.0 ms: 1.04x slower                                                |
| regex_dna                  | 168 ms                                                 | 176 ms: 1.05x slower                                                 |
| gc_traversal               | 3.46 ms                                                | 3.63 ms: 1.05x slower                                                |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                 |
| thrift                     | 791 us                                                 | 833 us: 1.05x slower                                                 |
| xml_etree_parse            | 139 ms                                                 | 146 ms: 1.05x slower                                                 |
| regex_compile              | 142 ms                                                 | 151 ms: 1.06x slower                                                 |
| python_startup_no_site     | 7.16 ms                                                | 7.60 ms: 1.06x slower                                                |
| xml_etree_process          | 59.0 ms                                                | 62.8 ms: 1.06x slower                                                |
| json_loads                 | 26.5 us                                                | 28.3 us: 1.07x slower                                                |
| pickle_pure_python         | 308 us                                                 | 328 us: 1.07x slower                                                 |
| django_template            | 34.7 ms                                                | 37.2 ms: 1.07x slower                                                |
| fannkuch                   | 372 ms                                                 | 407 ms: 1.09x slower                                                 |
| nbody                      | 89.3 ms                                                | 98.9 ms: 1.11x slower                                                |
| python_startup             | 9.93 ms                                                | 11.4 ms: 1.14x slower                                                |
| coverage                   | 71.4 ms                                                | 89.4 ms: 1.25x slower                                                |
| bench_thread_pool          | 941 us                                                 | 1.36 ms: 1.44x slower                                                |
| create_gc_cycles           | 1.09 ms                                                | 1.61 ms: 1.47x slower                                                |
| telco                      | 6.53 ms                                                | 159 ms: 24.39x slower                                                |
| bench_mp_pool              | 10.8 ms                                                | 278 ms: 25.79x slower                                                |
| Geometric mean             | (ref)                                                  | 1.02x faster                                                         |

Benchmark hidden because not significant (1): nqueens
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9ebe4a7/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.062x faster

# HPT report

- Reliability score: 99.98% likely to be faster
- 90% likely to have a speedup of 1.03x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.16x