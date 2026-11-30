# Results vs. 3.12.6

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.132x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.08x faster
- Memory change: 1.19x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| docutils       | 2.64 sec                                               | 2.23 sec: 1.18x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.9 ms: 1.10x faster                                                     |
| Geometric mean | (ref)                                                  | 1.11x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_none            | 464 ms                                                 | 270 ms: 1.72x faster                                                      |
| async_generators           | 384 ms                                                 | 223 ms: 1.72x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 323 ms: 1.72x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 642 ms: 1.69x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 334 ms: 1.67x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 675 ms: 1.64x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 273 ms: 1.63x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 479 ms: 1.49x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 495 ms: 1.46x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 441 ms: 1.18x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.42x faster                                                              |

Benchmark hidden because not significant (1): coroutines

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 67.9 ms: 1.19x faster                                                     |
| nbody          | 89.3 ms                                                | 79.8 ms: 1.12x faster                                                     |
| pidigits       | 184 ms                                                 | 182 ms: 1.01x faster                                                      |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 3.01 ms: 1.05x faster                                                     |
| regex_compile  | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| regex_v8       | 20.6 ms                                                | 21.7 ms: 1.05x slower                                                     |
| regex_dna      | 168 ms                                                 | 183 ms: 1.09x slower                                                      |
| Geometric mean | (ref)                                                  | 1.02x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 7.95 ms: 1.30x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.81 sec: 1.16x faster                                                    |
| unpickle_list        | 4.67 us                                                | 4.14 us: 1.13x faster                                                     |
| xml_etree_iterparse  | 96.7 ms                                                | 90.2 ms: 1.07x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 209 us: 1.05x faster                                                      |
| xml_etree_process    | 59.0 ms                                                | 56.4 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 81.5 ms: 1.05x faster                                                     |
| pickle_dict          | 31.8 us                                                | 32.3 us: 1.02x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.08 us: 1.07x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 151 ms: 1.09x slower                                                      |
| pickle               | 10.9 us                                                | 12.5 us: 1.14x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.03x faster                                                              |

Benchmark hidden because not significant (3): unpickle, pickle_pure_python, json_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.46 ms: 1.04x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 32.6 ms: 1.06x faster                                                     |
| mako            | 11.0 ms                                                | 11.5 ms: 1.04x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.01x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 103 ms: 3.09x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.08 sec: 2.23x faster                                                    |
| async_tree_none            | 464 ms                                                 | 270 ms: 1.72x faster                                                      |
| async_generators           | 384 ms                                                 | 223 ms: 1.72x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 323 ms: 1.72x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 642 ms: 1.69x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 334 ms: 1.67x faster                                                      |
| deepcopy                   | 352 us                                                 | 211 us: 1.67x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 675 ms: 1.64x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 99.5 us: 1.64x faster                                                     |
| async_tree_none_tg         | 446 ms                                                 | 273 ms: 1.63x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 26.4 us: 1.53x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 479 ms: 1.49x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 495 ms: 1.46x faster                                                      |
| go                         | 139 ms                                                 | 101 ms: 1.37x faster                                                      |
| comprehensions             | 19.8 us                                                | 14.7 us: 1.35x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.34 us: 1.32x faster                                                     |
| spectral_norm              | 110 ms                                                 | 83.7 ms: 1.32x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 7.95 ms: 1.30x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.3 ms: 1.25x faster                                                     |
| logging_silent             | 109 ns                                                 | 87.6 ns: 1.24x faster                                                     |
| raytrace                   | 299 ms                                                 | 241 ms: 1.24x faster                                                      |
| chaos                      | 62.8 ms                                                | 50.7 ms: 1.24x faster                                                     |
| scimark_fft                | 342 ms                                                 | 278 ms: 1.23x faster                                                      |
| unpack_sequence            | 52.1 ns                                                | 42.6 ns: 1.22x faster                                                     |
| scimark_sor                | 130 ms                                                 | 107 ms: 1.21x faster                                                      |
| deltablue                  | 3.45 ms                                                | 2.86 ms: 1.21x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 65.5 ms: 1.20x faster                                                     |
| float                      | 80.8 ms                                                | 67.9 ms: 1.19x faster                                                     |
| docutils                   | 2.64 sec                                               | 2.23 sec: 1.18x faster                                                    |
| pyflate                    | 448 ms                                                 | 379 ms: 1.18x faster                                                      |
| bpe_tokeniser              | 4.74 sec                                               | 4.02 sec: 1.18x faster                                                    |
| scimark_monte_carlo        | 68.4 ms                                                | 58.1 ms: 1.18x faster                                                     |
| asyncio_tcp                | 519 ms                                                 | 441 ms: 1.18x faster                                                      |
| richards                   | 45.9 ms                                                | 39.3 ms: 1.17x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 97.8 ms: 1.17x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.81 sec: 1.16x faster                                                    |
| crypto_pyaes               | 76.6 ms                                                | 66.6 ms: 1.15x faster                                                     |
| nqueens                    | 80.1 ms                                                | 69.9 ms: 1.15x faster                                                     |
| richards_super             | 51.9 ms                                                | 45.3 ms: 1.14x faster                                                     |
| logging_simple             | 6.63 us                                                | 5.83 us: 1.14x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.2 ms: 1.13x faster                                                     |
| unpickle_list              | 4.67 us                                                | 4.14 us: 1.13x faster                                                     |
| logging_format             | 7.35 us                                                | 6.53 us: 1.12x faster                                                     |
| nbody                      | 89.3 ms                                                | 79.8 ms: 1.12x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.53 ms: 1.11x faster                                                     |
| sympy_sum                  | 166 ms                                                 | 149 ms: 1.11x faster                                                      |
| html5lib                   | 63.6 ms                                                | 57.9 ms: 1.10x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.07 sec: 1.09x faster                                                    |
| sympy_str                  | 292 ms                                                 | 267 ms: 1.09x faster                                                      |
| generators                 | 32.2 ms                                                | 29.6 ms: 1.09x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 90.2 ms: 1.07x faster                                                     |
| django_template            | 34.7 ms                                                | 32.6 ms: 1.06x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.14 ms: 1.06x faster                                                     |
| 2to3                       | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 209 us: 1.05x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 3.01 ms: 1.05x faster                                                     |
| xml_etree_process          | 59.0 ms                                                | 56.4 ms: 1.05x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 81.5 ms: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| pprint_pformat             | 1.52 sec                                               | 1.46 sec: 1.04x faster                                                    |
| thrift                     | 791 us                                                 | 765 us: 1.04x faster                                                      |
| pprint_safe_repr           | 743 ms                                                 | 720 ms: 1.03x faster                                                      |
| sympy_expand               | 468 ms                                                 | 454 ms: 1.03x faster                                                      |
| fannkuch                   | 372 ms                                                 | 363 ms: 1.03x faster                                                      |
| sqlite_synth               | 2.20 us                                                | 2.15 us: 1.02x faster                                                     |
| meteor_contest             | 104 ms                                                 | 101 ms: 1.02x faster                                                      |
| pidigits                   | 184 ms                                                 | 182 ms: 1.01x faster                                                      |
| regex_compile              | 142 ms                                                 | 144 ms: 1.01x slower                                                      |
| json                       | 5.02 ms                                                | 5.10 ms: 1.02x slower                                                     |
| pickle_dict                | 31.8 us                                                | 32.3 us: 1.02x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 7.46 ms: 1.04x slower                                                     |
| mako                       | 11.0 ms                                                | 11.5 ms: 1.04x slower                                                     |
| regex_v8                   | 20.6 ms                                                | 21.7 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 544 ms: 1.05x slower                                                      |
| gc_traversal               | 3.46 ms                                                | 3.66 ms: 1.06x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.08 us: 1.07x slower                                                     |
| regex_dna                  | 168 ms                                                 | 183 ms: 1.09x slower                                                      |
| xml_etree_parse            | 139 ms                                                 | 151 ms: 1.09x slower                                                      |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| pickle                     | 10.9 us                                                | 12.5 us: 1.14x slower                                                     |
| coverage                   | 71.4 ms                                                | 82.6 ms: 1.16x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.28 ms: 1.36x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.49 ms: 1.36x slower                                                     |
| telco                      | 6.53 ms                                                | 154 ms: 23.54x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 263 ms: 24.31x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.08x faster                                                              |

Benchmark hidden because not significant (4): unpickle, pickle_pure_python, json_loads, coroutines
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-CLANG/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.132x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.11x
- 95% likely to have a speedup of 1.09x
- 99% likely to have a speedup of 1.08x

# Memory
- memory change: 1.19x