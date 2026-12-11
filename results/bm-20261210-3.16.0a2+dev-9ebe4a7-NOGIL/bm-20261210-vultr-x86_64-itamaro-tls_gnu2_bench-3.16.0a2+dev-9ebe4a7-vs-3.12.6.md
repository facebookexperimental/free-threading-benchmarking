# Results vs. 3.12.6

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.042x slower
- HPT reliability: 91.03%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 297 ms: 1.13x slower                                                 |
| docutils       | 2.64 sec                                               | 2.85 sec: 1.08x slower                                               |
| html5lib       | 63.6 ms                                                | 65.1 ms: 1.02x slower                                                |
| Geometric mean | (ref)                                                  | 1.08x slower                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 711 ms: 1.56x faster                                                 |
| async_tree_io              | 1.08 sec                                               | 737 ms: 1.47x faster                                                 |
| async_tree_memoization_tg  | 560 ms                                                 | 409 ms: 1.37x faster                                                 |
| async_tree_none            | 464 ms                                                 | 344 ms: 1.35x faster                                                 |
| async_tree_memoization     | 555 ms                                                 | 419 ms: 1.32x faster                                                 |
| async_tree_none_tg         | 446 ms                                                 | 341 ms: 1.31x faster                                                 |
| async_generators           | 384 ms                                                 | 308 ms: 1.25x faster                                                 |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 580 ms: 1.25x faster                                                 |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 585 ms: 1.22x faster                                                 |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                 |
| coroutines                 | 23.9 ms                                                | 27.5 ms: 1.15x slower                                                |
| Geometric mean             | (ref)                                                  | 1.26x faster                                                         |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 161 ms: 1.15x faster                                                 |
| float          | 80.8 ms                                                | 85.9 ms: 1.06x slower                                                |
| nbody          | 89.3 ms                                                | 131 ms: 1.47x slower                                                 |
| Geometric mean | (ref)                                                  | 1.11x slower                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.86 ms: 1.11x faster                                                |
| regex_v8       | 20.6 ms                                                | 20.0 ms: 1.03x faster                                                |
| regex_dna      | 168 ms                                                 | 173 ms: 1.03x slower                                                 |
| regex_compile  | 142 ms                                                 | 172 ms: 1.20x slower                                                 |
| Geometric mean | (ref)                                                  | 1.02x slower                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.49 ms: 1.09x faster                                                |
| tomli_loads          | 2.11 sec                                               | 2.01 sec: 1.05x faster                                               |
| xml_etree_iterparse  | 96.7 ms                                                | 99.5 ms: 1.03x slower                                                |
| xml_etree_parse      | 139 ms                                                 | 146 ms: 1.06x slower                                                 |
| unpickle_pure_python | 221 us                                                 | 235 us: 1.07x slower                                                 |
| pickle_pure_python   | 308 us                                                 | 359 us: 1.17x slower                                                 |
| json_loads           | 26.5 us                                                | 31.3 us: 1.18x slower                                                |
| xml_etree_generate   | 85.2 ms                                                | 101 ms: 1.19x slower                                                 |
| xml_etree_process    | 59.0 ms                                                | 75.0 ms: 1.27x slower                                                |
| Geometric mean       | (ref)                                                  | 1.09x slower                                                         |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 9.10 ms: 1.27x slower                                                |
| python_startup         | 9.93 ms                                                | 13.6 ms: 1.37x slower                                                |
| Geometric mean         | (ref)                                                  | 1.32x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 42.2 ms: 1.22x slower                                                |
| mako            | 11.0 ms                                                | 15.4 ms: 1.40x slower                                                |
| Geometric mean  | (ref)                                                  | 1.31x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:------------------------------------------------------:|:--------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 117 ms: 2.72x faster                                                 |
| gc_traversal               | 3.46 ms                                                | 1.82 ms: 1.90x faster                                                |
| mdp                        | 2.42 sec                                               | 1.35 sec: 1.79x faster                                               |
| bench_mp_pool              | 10.8 ms                                                | 6.63 ms: 1.63x faster                                                |
| async_tree_io_tg           | 1.11 sec                                               | 711 ms: 1.56x faster                                                 |
| async_tree_io              | 1.08 sec                                               | 737 ms: 1.47x faster                                                 |
| async_tree_memoization_tg  | 560 ms                                                 | 409 ms: 1.37x faster                                                 |
| async_tree_none            | 464 ms                                                 | 344 ms: 1.35x faster                                                 |
| async_tree_memoization     | 555 ms                                                 | 419 ms: 1.32x faster                                                 |
| async_tree_none_tg         | 446 ms                                                 | 341 ms: 1.31x faster                                                 |
| deepcopy                   | 352 us                                                 | 279 us: 1.26x faster                                                 |
| typing_runtime_protocols   | 163 us                                                 | 130 us: 1.26x faster                                                 |
| async_generators           | 384 ms                                                 | 308 ms: 1.25x faster                                                 |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 580 ms: 1.25x faster                                                 |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 585 ms: 1.22x faster                                                 |
| deepcopy_memo              | 40.3 us                                                | 33.1 us: 1.22x faster                                                |
| pathlib                    | 21.5 ms                                                | 18.7 ms: 1.15x faster                                                |
| pidigits                   | 184 ms                                                 | 161 ms: 1.15x faster                                                 |
| go                         | 139 ms                                                 | 122 ms: 1.14x faster                                                 |
| regex_effbot               | 3.17 ms                                                | 2.86 ms: 1.11x faster                                                |
| json_dumps                 | 10.4 ms                                                | 9.49 ms: 1.09x faster                                                |
| dulwich_log                | 78.9 ms                                                | 72.9 ms: 1.08x faster                                                |
| bpe_tokeniser              | 4.74 sec                                               | 4.38 sec: 1.08x faster                                               |
| comprehensions             | 19.8 us                                                | 18.4 us: 1.08x faster                                                |
| tomli_loads                | 2.11 sec                                               | 2.01 sec: 1.05x faster                                               |
| scimark_sor                | 130 ms                                                 | 124 ms: 1.05x faster                                                 |
| sqlite_synth               | 2.20 us                                                | 2.12 us: 1.04x faster                                                |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                 |
| regex_v8                   | 20.6 ms                                                | 20.0 ms: 1.03x faster                                                |
| deepcopy_reduce            | 3.08 us                                                | 3.10 us: 1.01x slower                                                |
| logging_silent             | 109 ns                                                 | 111 ns: 1.02x slower                                                 |
| pyflate                    | 448 ms                                                 | 455 ms: 1.02x slower                                                 |
| scimark_fft                | 342 ms                                                 | 348 ms: 1.02x slower                                                 |
| html5lib                   | 63.6 ms                                                | 65.1 ms: 1.02x slower                                                |
| xml_etree_iterparse        | 96.7 ms                                                | 99.5 ms: 1.03x slower                                                |
| pycparser                  | 1.17 sec                                               | 1.21 sec: 1.03x slower                                               |
| regex_dna                  | 168 ms                                                 | 173 ms: 1.03x slower                                                 |
| chaos                      | 62.8 ms                                                | 65.8 ms: 1.05x slower                                                |
| xml_etree_parse            | 139 ms                                                 | 146 ms: 1.06x slower                                                 |
| scimark_lu                 | 114 ms                                                 | 121 ms: 1.06x slower                                                 |
| float                      | 80.8 ms                                                | 85.9 ms: 1.06x slower                                                |
| raytrace                   | 299 ms                                                 | 318 ms: 1.06x slower                                                 |
| pprint_safe_repr           | 743 ms                                                 | 791 ms: 1.06x slower                                                 |
| unpickle_pure_python       | 221 us                                                 | 235 us: 1.07x slower                                                 |
| pprint_pformat             | 1.52 sec                                               | 1.63 sec: 1.07x slower                                               |
| logging_format             | 7.35 us                                                | 7.91 us: 1.08x slower                                                |
| hexiom                     | 6.17 ms                                                | 6.65 ms: 1.08x slower                                                |
| sympy_integrate            | 20.5 ms                                                | 22.2 ms: 1.08x slower                                                |
| docutils                   | 2.64 sec                                               | 2.85 sec: 1.08x slower                                               |
| logging_simple             | 6.63 us                                                | 7.16 us: 1.08x slower                                                |
| generators                 | 32.2 ms                                                | 34.9 ms: 1.08x slower                                                |
| deltablue                  | 3.45 ms                                                | 3.76 ms: 1.09x slower                                                |
| sympy_sum                  | 166 ms                                                 | 183 ms: 1.10x slower                                                 |
| sympy_str                  | 292 ms                                                 | 325 ms: 1.11x slower                                                 |
| json                       | 5.02 ms                                                | 5.59 ms: 1.11x slower                                                |
| 2to3                       | 264 ms                                                 | 297 ms: 1.13x slower                                                 |
| nqueens                    | 80.1 ms                                                | 90.2 ms: 1.13x slower                                                |
| coroutines                 | 23.9 ms                                                | 27.5 ms: 1.15x slower                                                |
| scimark_monte_carlo        | 68.4 ms                                                | 79.4 ms: 1.16x slower                                                |
| richards                   | 45.9 ms                                                | 53.5 ms: 1.16x slower                                                |
| pickle_pure_python         | 308 us                                                 | 359 us: 1.17x slower                                                 |
| sympy_expand               | 468 ms                                                 | 550 ms: 1.18x slower                                                 |
| richards_super             | 51.9 ms                                                | 61.1 ms: 1.18x slower                                                |
| json_loads                 | 26.5 us                                                | 31.3 us: 1.18x slower                                                |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 5.18 ms: 1.18x slower                                                |
| crypto_pyaes               | 76.6 ms                                                | 91.1 ms: 1.19x slower                                                |
| xml_etree_generate         | 85.2 ms                                                | 101 ms: 1.19x slower                                                 |
| regex_compile              | 142 ms                                                 | 172 ms: 1.20x slower                                                 |
| meteor_contest             | 104 ms                                                 | 126 ms: 1.21x slower                                                 |
| django_template            | 34.7 ms                                                | 42.2 ms: 1.22x slower                                                |
| create_gc_cycles           | 1.09 ms                                                | 1.34 ms: 1.23x slower                                                |
| thrift                     | 791 us                                                 | 980 us: 1.24x slower                                                 |
| python_startup_no_site     | 7.16 ms                                                | 9.10 ms: 1.27x slower                                                |
| xml_etree_process          | 59.0 ms                                                | 75.0 ms: 1.27x slower                                                |
| fannkuch                   | 372 ms                                                 | 495 ms: 1.33x slower                                                 |
| python_startup             | 9.93 ms                                                | 13.6 ms: 1.37x slower                                                |
| mako                       | 11.0 ms                                                | 15.4 ms: 1.40x slower                                                |
| nbody                      | 89.3 ms                                                | 131 ms: 1.47x slower                                                 |
| bench_thread_pool          | 941 us                                                 | 1.42 ms: 1.51x slower                                                |
| coverage                   | 71.4 ms                                                | 124 ms: 1.74x slower                                                 |
| telco                      | 6.53 ms                                                | 172 ms: 26.39x slower                                                |
| Geometric mean             | (ref)                                                  | 1.04x slower                                                         |

Benchmark hidden because not significant (1): spectral_norm
Ignored benchmarks (23) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, pickle, pickle_dict, pickle_list, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.042x slower

# HPT report

- Reliability score: 91.03% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.31x