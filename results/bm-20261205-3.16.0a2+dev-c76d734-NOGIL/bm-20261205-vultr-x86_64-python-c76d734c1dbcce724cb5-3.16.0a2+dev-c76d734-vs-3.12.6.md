# Results vs. 3.12.6

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.007x slower
- HPT reliability: 53.27%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 288 ms: 1.09x slower                                                      |
| docutils       | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| html5lib       | 63.6 ms                                                | 65.8 ms: 1.03x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 699 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 722 ms: 1.50x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 400 ms: 1.40x faster                                                      |
| async_tree_none            | 464 ms                                                 | 336 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 406 ms: 1.37x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 335 ms: 1.33x faster                                                      |
| async_generators           | 384 ms                                                 | 293 ms: 1.31x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 571 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 570 ms: 1.26x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 459 ms: 1.13x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.58 sec: 1.05x slower                                                    |
| coroutines                 | 23.9 ms                                                | 25.3 ms: 1.06x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.25x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 184 ms                                                 | 161 ms: 1.14x faster                                                      |
| float          | 80.8 ms                                                | 83.5 ms: 1.03x slower                                                     |
| nbody          | 89.3 ms                                                | 116 ms: 1.30x slower                                                      |
| Geometric mean | (ref)                                                  | 1.05x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.92 ms: 1.08x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.8 ms: 1.01x slower                                                     |
| regex_dna      | 168 ms                                                 | 184 ms: 1.09x slower                                                      |
| regex_compile  | 142 ms                                                 | 166 ms: 1.17x slower                                                      |
| Geometric mean | (ref)                                                  | 1.04x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| tomli_loads          | 2.11 sec                                               | 1.89 sec: 1.12x faster                                                    |
| json_dumps           | 10.4 ms                                                | 9.37 ms: 1.11x faster                                                     |
| xml_etree_iterparse  | 96.7 ms                                                | 93.8 ms: 1.03x faster                                                     |
| xml_etree_parse      | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 230 us: 1.04x slower                                                      |
| xml_etree_generate   | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 348 us: 1.13x slower                                                      |
| json_loads           | 26.5 us                                                | 30.8 us: 1.16x slower                                                     |
| pickle               | 10.9 us                                                | 12.8 us: 1.17x slower                                                     |
| pickle_dict          | 31.8 us                                                | 37.7 us: 1.18x slower                                                     |
| unpickle_list        | 4.67 us                                                | 5.61 us: 1.20x slower                                                     |
| unpickle             | 14.1 us                                                | 16.9 us: 1.20x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.74 us: 1.21x slower                                                     |
| xml_etree_process    | 59.0 ms                                                | 71.6 ms: 1.21x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.10x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.90 ms: 1.24x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.3 ms: 1.34x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.29x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 39.6 ms: 1.14x slower                                                     |
| mako            | 11.0 ms                                                | 15.5 ms: 1.41x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.27x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.79x faster                                                      |
| gc_traversal               | 3.46 ms                                                | 1.80 ms: 1.92x faster                                                     |
| mdp                        | 2.42 sec                                               | 1.29 sec: 1.88x faster                                                    |
| bench_mp_pool              | 10.8 ms                                                | 6.54 ms: 1.65x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 699 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 722 ms: 1.50x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 400 ms: 1.40x faster                                                      |
| async_tree_none            | 464 ms                                                 | 336 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 406 ms: 1.37x faster                                                      |
| deepcopy                   | 352 us                                                 | 263 us: 1.34x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 122 us: 1.34x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 335 ms: 1.33x faster                                                      |
| async_generators           | 384 ms                                                 | 293 ms: 1.31x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 571 ms: 1.27x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 570 ms: 1.26x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.2 us: 1.25x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.9 ms: 1.20x faster                                                     |
| go                         | 139 ms                                                 | 118 ms: 1.18x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 4.09 sec: 1.16x faster                                                    |
| pidigits                   | 184 ms                                                 | 161 ms: 1.14x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 459 ms: 1.13x faster                                                      |
| comprehensions             | 19.8 us                                                | 17.7 us: 1.12x faster                                                     |
| spectral_norm              | 110 ms                                                 | 98.5 ms: 1.12x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.89 sec: 1.12x faster                                                    |
| scimark_sor                | 130 ms                                                 | 117 ms: 1.11x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 71.1 ms: 1.11x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 9.37 ms: 1.11x faster                                                     |
| scimark_fft                | 342 ms                                                 | 310 ms: 1.10x faster                                                      |
| sqlite_synth               | 2.20 us                                                | 2.01 us: 1.09x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.92 ms: 1.08x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.91 us: 1.06x faster                                                     |
| chaos                      | 62.8 ms                                                | 60.2 ms: 1.04x faster                                                     |
| pyflate                    | 448 ms                                                 | 430 ms: 1.04x faster                                                      |
| logging_silent             | 109 ns                                                 | 105 ns: 1.03x faster                                                      |
| xml_etree_iterparse        | 96.7 ms                                                | 93.8 ms: 1.03x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| raytrace                   | 299 ms                                                 | 293 ms: 1.02x faster                                                      |
| unpack_sequence            | 52.1 ns                                                | 51.4 ns: 1.01x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 115 ms: 1.01x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 20.8 ms: 1.01x slower                                                     |
| pycparser                  | 1.17 sec                                               | 1.18 sec: 1.01x slower                                                    |
| xml_etree_parse            | 139 ms                                                 | 143 ms: 1.03x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.53 ms: 1.03x slower                                                     |
| float                      | 80.8 ms                                                | 83.5 ms: 1.03x slower                                                     |
| html5lib                   | 63.6 ms                                                | 65.8 ms: 1.03x slower                                                     |
| logging_format             | 7.35 us                                                | 7.62 us: 1.04x slower                                                     |
| logging_simple             | 6.63 us                                                | 6.88 us: 1.04x slower                                                     |
| unpickle_pure_python       | 221 us                                                 | 230 us: 1.04x slower                                                      |
| generators                 | 32.2 ms                                                | 33.7 ms: 1.04x slower                                                     |
| hexiom                     | 6.17 ms                                                | 6.46 ms: 1.05x slower                                                     |
| sympy_integrate            | 20.5 ms                                                | 21.6 ms: 1.05x slower                                                     |
| docutils                   | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.58 sec: 1.05x slower                                                    |
| coroutines                 | 23.9 ms                                                | 25.3 ms: 1.06x slower                                                     |
| sympy_str                  | 292 ms                                                 | 309 ms: 1.06x slower                                                      |
| deltablue                  | 3.45 ms                                                | 3.65 ms: 1.06x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 791 ms: 1.06x slower                                                      |
| sympy_sum                  | 166 ms                                                 | 177 ms: 1.07x slower                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.63 sec: 1.07x slower                                                    |
| json                       | 5.02 ms                                                | 5.48 ms: 1.09x slower                                                     |
| 2to3                       | 264 ms                                                 | 288 ms: 1.09x slower                                                      |
| regex_dna                  | 168 ms                                                 | 184 ms: 1.09x slower                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 75.1 ms: 1.10x slower                                                     |
| nqueens                    | 80.1 ms                                                | 88.6 ms: 1.11x slower                                                     |
| sympy_expand               | 468 ms                                                 | 518 ms: 1.11x slower                                                      |
| xml_etree_generate         | 85.2 ms                                                | 95.5 ms: 1.12x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 348 us: 1.13x slower                                                      |
| richards                   | 45.9 ms                                                | 51.9 ms: 1.13x slower                                                     |
| thrift                     | 791 us                                                 | 896 us: 1.13x slower                                                      |
| django_template            | 34.7 ms                                                | 39.6 ms: 1.14x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 87.8 ms: 1.15x slower                                                     |
| richards_super             | 51.9 ms                                                | 59.5 ms: 1.15x slower                                                     |
| json_loads                 | 26.5 us                                                | 30.8 us: 1.16x slower                                                     |
| pickle                     | 10.9 us                                                | 12.8 us: 1.17x slower                                                     |
| regex_compile              | 142 ms                                                 | 166 ms: 1.17x slower                                                      |
| pickle_dict                | 31.8 us                                                | 37.7 us: 1.18x slower                                                     |
| unpickle_list              | 4.67 us                                                | 5.61 us: 1.20x slower                                                     |
| meteor_contest             | 104 ms                                                 | 124 ms: 1.20x slower                                                      |
| unpickle                   | 14.1 us                                                | 16.9 us: 1.20x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.74 us: 1.21x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 71.6 ms: 1.21x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 8.90 ms: 1.24x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.36 ms: 1.25x slower                                                     |
| fannkuch                   | 372 ms                                                 | 466 ms: 1.25x slower                                                      |
| nbody                      | 89.3 ms                                                | 116 ms: 1.30x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.3 ms: 1.34x slower                                                     |
| mako                       | 11.0 ms                                                | 15.5 ms: 1.41x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.41 ms: 1.49x slower                                                     |
| coverage                   | 71.4 ms                                                | 118 ms: 1.66x slower                                                      |
| telco                      | 6.53 ms                                                | 168 ms: 25.79x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.01x slower                                                              |
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-NOGIL/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.007x slower

# HPT report

- Reliability score: 53.27% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.31x