# Results vs. 3.12.6

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.133x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.09x faster
- Memory change: 1.19x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 248 ms: 1.06x faster                                                      |
| docutils       | 2.64 sec                                               | 2.21 sec: 1.19x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| Geometric mean | (ref)                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 221 ms: 1.74x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 322 ms: 1.72x faster                                                      |
| async_tree_none            | 464 ms                                                 | 270 ms: 1.72x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 642 ms: 1.69x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 332 ms: 1.68x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 272 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 678 ms: 1.64x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 485 ms: 1.47x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 493 ms: 1.47x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 438 ms: 1.18x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| coroutines                 | 23.9 ms                                                | 24.4 ms: 1.02x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.42x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 68.5 ms: 1.18x faster                                                     |
| nbody          | 89.3 ms                                                | 80.6 ms: 1.11x faster                                                     |
| pidigits       | 184 ms                                                 | 168 ms: 1.10x faster                                                      |
| Geometric mean | (ref)                                                  | 1.13x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 3.15 ms: 1.00x faster                                                     |
| regex_v8       | 20.6 ms                                                | 21.5 ms: 1.04x slower                                                     |
| regex_dna      | 168 ms                                                 | 187 ms: 1.12x slower                                                      |
| Geometric mean | (ref)                                                  | 1.04x slower                                                              |

Benchmark hidden because not significant (1): regex_compile

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.07 ms: 1.28x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.78 sec: 1.19x faster                                                    |
| unpickle_list        | 4.67 us                                                | 4.18 us: 1.12x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 203 us: 1.09x faster                                                      |
| xml_etree_process    | 59.0 ms                                                | 55.4 ms: 1.06x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 81.0 ms: 1.05x faster                                                     |
| xml_etree_iterparse  | 96.7 ms                                                | 92.5 ms: 1.05x faster                                                     |
| pickle_pure_python   | 308 us                                                 | 299 us: 1.03x faster                                                      |
| json_loads           | 26.5 us                                                | 26.8 us: 1.01x slower                                                     |
| pickle_dict          | 31.8 us                                                | 32.3 us: 1.02x slower                                                     |
| unpickle             | 14.1 us                                                | 14.4 us: 1.02x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.20 us: 1.09x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 158 ms: 1.14x slower                                                      |
| pickle               | 10.9 us                                                | 12.6 us: 1.15x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.03x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.58 ms: 1.06x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.3 ms: 1.14x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.10x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 32.5 ms: 1.07x faster                                                     |
| mako            | 11.0 ms                                                | 11.8 ms: 1.07x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.00x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 104 ms: 3.07x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.09 sec: 2.22x faster                                                    |
| async_generators           | 384 ms                                                 | 221 ms: 1.74x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 322 ms: 1.72x faster                                                      |
| async_tree_none            | 464 ms                                                 | 270 ms: 1.72x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 642 ms: 1.69x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 96.9 us: 1.68x faster                                                     |
| async_tree_memoization_tg  | 560 ms                                                 | 332 ms: 1.68x faster                                                      |
| deepcopy                   | 352 us                                                 | 211 us: 1.67x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 272 ms: 1.64x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 678 ms: 1.64x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 26.1 us: 1.55x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 485 ms: 1.47x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 493 ms: 1.47x faster                                                      |
| go                         | 139 ms                                                 | 101 ms: 1.37x faster                                                      |
| comprehensions             | 19.8 us                                                | 14.4 us: 1.37x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.32 us: 1.33x faster                                                     |
| spectral_norm              | 110 ms                                                 | 84.7 ms: 1.30x faster                                                     |
| scimark_fft                | 342 ms                                                 | 265 ms: 1.29x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 8.07 ms: 1.28x faster                                                     |
| logging_silent             | 109 ns                                                 | 85.5 ns: 1.27x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.1 ms: 1.26x faster                                                     |
| scimark_sor                | 130 ms                                                 | 103 ms: 1.26x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 3.86 sec: 1.23x faster                                                    |
| chaos                      | 62.8 ms                                                | 51.5 ms: 1.22x faster                                                     |
| unpack_sequence            | 52.1 ns                                                | 42.9 ns: 1.21x faster                                                     |
| raytrace                   | 299 ms                                                 | 247 ms: 1.21x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 65.1 ms: 1.21x faster                                                     |
| pyflate                    | 448 ms                                                 | 371 ms: 1.21x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 57.1 ms: 1.20x faster                                                     |
| richards                   | 45.9 ms                                                | 38.4 ms: 1.20x faster                                                     |
| docutils                   | 2.64 sec                                               | 2.21 sec: 1.19x faster                                                    |
| deltablue                  | 3.45 ms                                                | 2.91 ms: 1.19x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.78 sec: 1.19x faster                                                    |
| logging_simple             | 6.63 us                                                | 5.59 us: 1.19x faster                                                     |
| asyncio_tcp                | 519 ms                                                 | 438 ms: 1.18x faster                                                      |
| float                      | 80.8 ms                                                | 68.5 ms: 1.18x faster                                                     |
| logging_format             | 7.35 us                                                | 6.24 us: 1.18x faster                                                     |
| richards_super             | 51.9 ms                                                | 44.8 ms: 1.16x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 66.3 ms: 1.16x faster                                                     |
| nqueens                    | 80.1 ms                                                | 69.5 ms: 1.15x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 99.1 ms: 1.15x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.41 ms: 1.14x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 3.86 ms: 1.14x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.2 ms: 1.13x faster                                                     |
| unpickle_list              | 4.67 us                                                | 4.18 us: 1.12x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.05 sec: 1.11x faster                                                    |
| html5lib                   | 63.6 ms                                                | 57.4 ms: 1.11x faster                                                     |
| nbody                      | 89.3 ms                                                | 80.6 ms: 1.11x faster                                                     |
| sympy_sum                  | 166 ms                                                 | 150 ms: 1.11x faster                                                      |
| sympy_str                  | 292 ms                                                 | 264 ms: 1.11x faster                                                      |
| pidigits                   | 184 ms                                                 | 168 ms: 1.10x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 203 us: 1.09x faster                                                      |
| django_template            | 34.7 ms                                                | 32.5 ms: 1.07x faster                                                     |
| xml_etree_process          | 59.0 ms                                                | 55.4 ms: 1.06x faster                                                     |
| 2to3                       | 264 ms                                                 | 248 ms: 1.06x faster                                                      |
| thrift                     | 791 us                                                 | 746 us: 1.06x faster                                                      |
| fannkuch                   | 372 ms                                                 | 353 ms: 1.06x faster                                                      |
| generators                 | 32.2 ms                                                | 30.6 ms: 1.05x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 81.0 ms: 1.05x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 92.5 ms: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| sympy_expand               | 468 ms                                                 | 450 ms: 1.04x faster                                                      |
| pickle_pure_python         | 308 us                                                 | 299 us: 1.03x faster                                                      |
| sqlite_synth               | 2.20 us                                                | 2.14 us: 1.03x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.48 sec: 1.03x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 728 ms: 1.02x faster                                                      |
| meteor_contest             | 104 ms                                                 | 102 ms: 1.01x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 3.15 ms: 1.00x faster                                                     |
| json_loads                 | 26.5 us                                                | 26.8 us: 1.01x slower                                                     |
| json                       | 5.02 ms                                                | 5.07 ms: 1.01x slower                                                     |
| pickle_dict                | 31.8 us                                                | 32.3 us: 1.02x slower                                                     |
| coroutines                 | 23.9 ms                                                | 24.4 ms: 1.02x slower                                                     |
| unpickle                   | 14.1 us                                                | 14.4 us: 1.02x slower                                                     |
| regex_v8                   | 20.6 ms                                                | 21.5 ms: 1.04x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.58 ms: 1.06x slower                                                     |
| mako                       | 11.0 ms                                                | 11.8 ms: 1.07x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.20 us: 1.09x slower                                                     |
| regex_dna                  | 168 ms                                                 | 187 ms: 1.12x slower                                                      |
| python_startup             | 9.93 ms                                                | 11.3 ms: 1.14x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 158 ms: 1.14x slower                                                      |
| coverage                   | 71.4 ms                                                | 81.7 ms: 1.14x slower                                                     |
| pickle                     | 10.9 us                                                | 12.6 us: 1.15x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 4.09 ms: 1.18x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.28 ms: 1.36x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.76 ms: 1.61x slower                                                     |
| telco                      | 6.53 ms                                                | 153 ms: 23.38x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 282 ms: 26.13x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.08x faster                                                              |

Benchmark hidden because not significant (1): regex_compile
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-CLANG/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.133x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.11x
- 95% likely to have a speedup of 1.10x
- 99% likely to have a speedup of 1.09x

# Memory
- memory change: 1.19x