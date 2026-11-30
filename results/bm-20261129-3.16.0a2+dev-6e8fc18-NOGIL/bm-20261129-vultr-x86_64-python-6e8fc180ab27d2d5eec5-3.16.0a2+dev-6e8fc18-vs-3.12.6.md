# Results vs. 3.12.6

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.021x slower
- HPT reliability: 62.98%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.31x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 290 ms: 1.10x slower                                                      |
| docutils       | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| html5lib       | 63.6 ms                                                | 65.2 ms: 1.02x slower                                                     |
| Geometric mean | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 1.11 sec                                               | 699 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 709 ms: 1.53x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 400 ms: 1.40x faster                                                      |
| async_tree_none            | 464 ms                                                 | 336 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 406 ms: 1.37x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 332 ms: 1.34x faster                                                      |
| async_generators           | 384 ms                                                 | 289 ms: 1.33x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 573 ms: 1.26x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 592 ms: 1.21x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 462 ms: 1.12x faster                                                      |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.58 sec: 1.05x slower                                                    |
| coroutines                 | 23.9 ms                                                | 26.9 ms: 1.12x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.24x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 81.6 ms: 1.01x slower                                                     |
| pidigits       | 184 ms                                                 | 203 ms: 1.10x slower                                                      |
| nbody          | 89.3 ms                                                | 118 ms: 1.32x slower                                                      |
| Geometric mean | (ref)                                                  | 1.14x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.85 ms: 1.11x faster                                                     |
| regex_v8       | 20.6 ms                                                | 20.0 ms: 1.03x faster                                                     |
| regex_dna      | 168 ms                                                 | 177 ms: 1.06x slower                                                      |
| regex_compile  | 142 ms                                                 | 169 ms: 1.18x slower                                                      |
| Geometric mean | (ref)                                                  | 1.02x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 9.29 ms: 1.11x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.98 sec: 1.06x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 95.7 ms: 1.01x faster                                                     |
| pickle_dict          | 31.8 us                                                | 33.1 us: 1.04x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 144 ms: 1.04x slower                                                      |
| unpickle_pure_python | 221 us                                                 | 239 us: 1.09x slower                                                      |
| pickle               | 10.9 us                                                | 11.9 us: 1.09x slower                                                     |
| xml_etree_generate   | 85.2 ms                                                | 96.0 ms: 1.13x slower                                                     |
| pickle_pure_python   | 308 us                                                 | 347 us: 1.13x slower                                                      |
| json_loads           | 26.5 us                                                | 30.6 us: 1.15x slower                                                     |
| unpickle             | 14.1 us                                                | 16.6 us: 1.18x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.74 us: 1.20x slower                                                     |
| xml_etree_process    | 59.0 ms                                                | 72.7 ms: 1.23x slower                                                     |
| unpickle_list        | 4.67 us                                                | 5.77 us: 1.24x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.09x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 8.90 ms: 1.24x slower                                                     |
| python_startup         | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.29x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 40.5 ms: 1.17x slower                                                     |
| mako            | 11.0 ms                                                | 15.6 ms: 1.41x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.29x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 114 ms: 2.79x faster                                                      |
| gc_traversal               | 3.46 ms                                                | 1.80 ms: 1.92x faster                                                     |
| mdp                        | 2.42 sec                                               | 1.29 sec: 1.88x faster                                                    |
| bench_mp_pool              | 10.8 ms                                                | 6.58 ms: 1.64x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 699 ms: 1.59x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 709 ms: 1.53x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 400 ms: 1.40x faster                                                      |
| async_tree_none            | 464 ms                                                 | 336 ms: 1.38x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 406 ms: 1.37x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 121 us: 1.35x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 332 ms: 1.34x faster                                                      |
| deepcopy                   | 352 us                                                 | 263 us: 1.34x faster                                                      |
| async_generators           | 384 ms                                                 | 289 ms: 1.33x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 573 ms: 1.26x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 32.6 us: 1.24x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 592 ms: 1.21x faster                                                      |
| pathlib                    | 21.5 ms                                                | 18.0 ms: 1.20x faster                                                     |
| go                         | 139 ms                                                 | 120 ms: 1.16x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 462 ms: 1.12x faster                                                      |
| json_dumps                 | 10.4 ms                                                | 9.29 ms: 1.11x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.26 sec: 1.11x faster                                                    |
| sqlite_synth               | 2.20 us                                                | 1.98 us: 1.11x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.85 ms: 1.11x faster                                                     |
| comprehensions             | 19.8 us                                                | 18.0 us: 1.10x faster                                                     |
| scimark_sor                | 130 ms                                                 | 119 ms: 1.09x faster                                                      |
| unpack_sequence            | 52.1 ns                                                | 47.8 ns: 1.09x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 73.0 ms: 1.08x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.98 sec: 1.06x faster                                                    |
| spectral_norm              | 110 ms                                                 | 106 ms: 1.04x faster                                                      |
| chaos                      | 62.8 ms                                                | 60.6 ms: 1.04x faster                                                     |
| scimark_fft                | 342 ms                                                 | 329 ms: 1.04x faster                                                      |
| deepcopy_reduce            | 3.08 us                                                | 2.97 us: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                 | 502 ms: 1.03x faster                                                      |
| regex_v8                   | 20.6 ms                                                | 20.0 ms: 1.03x faster                                                     |
| raytrace                   | 299 ms                                                 | 293 ms: 1.02x faster                                                      |
| pyflate                    | 448 ms                                                 | 441 ms: 1.01x faster                                                      |
| xml_etree_iterparse        | 96.7 ms                                                | 95.7 ms: 1.01x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.16 sec: 1.00x faster                                                    |
| float                      | 80.8 ms                                                | 81.6 ms: 1.01x slower                                                     |
| html5lib                   | 63.6 ms                                                | 65.2 ms: 1.02x slower                                                     |
| logging_format             | 7.35 us                                                | 7.61 us: 1.04x slower                                                     |
| pickle_dict                | 31.8 us                                                | 33.1 us: 1.04x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 144 ms: 1.04x slower                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.58 sec: 1.05x slower                                                    |
| docutils                   | 2.64 sec                                               | 2.77 sec: 1.05x slower                                                    |
| logging_simple             | 6.63 us                                                | 7.01 us: 1.06x slower                                                     |
| regex_dna                  | 168 ms                                                 | 177 ms: 1.06x slower                                                      |
| scimark_lu                 | 114 ms                                                 | 121 ms: 1.06x slower                                                      |
| sympy_integrate            | 20.5 ms                                                | 21.9 ms: 1.06x slower                                                     |
| pprint_safe_repr           | 743 ms                                                 | 796 ms: 1.07x slower                                                      |
| deltablue                  | 3.45 ms                                                | 3.70 ms: 1.07x slower                                                     |
| hexiom                     | 6.17 ms                                                | 6.64 ms: 1.08x slower                                                     |
| sympy_sum                  | 166 ms                                                 | 179 ms: 1.08x slower                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.64 sec: 1.08x slower                                                    |
| sympy_str                  | 292 ms                                                 | 316 ms: 1.09x slower                                                      |
| unpickle_pure_python       | 221 us                                                 | 239 us: 1.09x slower                                                      |
| json                       | 5.02 ms                                                | 5.46 ms: 1.09x slower                                                     |
| pickle                     | 10.9 us                                                | 11.9 us: 1.09x slower                                                     |
| generators                 | 32.2 ms                                                | 35.3 ms: 1.09x slower                                                     |
| nqueens                    | 80.1 ms                                                | 87.6 ms: 1.09x slower                                                     |
| 2to3                       | 264 ms                                                 | 290 ms: 1.10x slower                                                      |
| pidigits                   | 184 ms                                                 | 203 ms: 1.10x slower                                                      |
| coroutines                 | 23.9 ms                                                | 26.9 ms: 1.12x slower                                                     |
| xml_etree_generate         | 85.2 ms                                                | 96.0 ms: 1.13x slower                                                     |
| sympy_expand               | 468 ms                                                 | 527 ms: 1.13x slower                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 77.1 ms: 1.13x slower                                                     |
| pickle_pure_python         | 308 us                                                 | 347 us: 1.13x slower                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.96 ms: 1.13x slower                                                     |
| richards                   | 45.9 ms                                                | 52.6 ms: 1.14x slower                                                     |
| richards_super             | 51.9 ms                                                | 59.8 ms: 1.15x slower                                                     |
| json_loads                 | 26.5 us                                                | 30.6 us: 1.15x slower                                                     |
| django_template            | 34.7 ms                                                | 40.5 ms: 1.17x slower                                                     |
| crypto_pyaes               | 76.6 ms                                                | 89.6 ms: 1.17x slower                                                     |
| unpickle                   | 14.1 us                                                | 16.6 us: 1.18x slower                                                     |
| regex_compile              | 142 ms                                                 | 169 ms: 1.18x slower                                                      |
| meteor_contest             | 104 ms                                                 | 123 ms: 1.18x slower                                                      |
| thrift                     | 791 us                                                 | 941 us: 1.19x slower                                                      |
| pickle_list                | 4.77 us                                                | 5.74 us: 1.20x slower                                                     |
| xml_etree_process          | 59.0 ms                                                | 72.7 ms: 1.23x slower                                                     |
| unpickle_list              | 4.67 us                                                | 5.77 us: 1.24x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.35 ms: 1.24x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 8.90 ms: 1.24x slower                                                     |
| fannkuch                   | 372 ms                                                 | 480 ms: 1.29x slower                                                      |
| nbody                      | 89.3 ms                                                | 118 ms: 1.32x slower                                                      |
| python_startup             | 9.93 ms                                                | 13.4 ms: 1.35x slower                                                     |
| mako                       | 11.0 ms                                                | 15.6 ms: 1.41x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.41 ms: 1.50x slower                                                     |
| coverage                   | 71.4 ms                                                | 117 ms: 1.64x slower                                                      |
| telco                      | 6.53 ms                                                | 172 ms: 26.34x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.02x slower                                                              |

Benchmark hidden because not significant (1): logging_silent
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-NOGIL/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.021x slower

# HPT report

- Reliability score: 62.98% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.31x