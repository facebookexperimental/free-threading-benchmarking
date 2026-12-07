# Results vs. 3.12.6

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.223x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.13x faster
- Memory change: 1.20x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| docutils       | 2.64 sec                                               | 2.36 sec: 1.12x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.1 ms: 1.11x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_none            | 464 ms                                                 | 251 ms: 1.85x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 307 ms: 1.81x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 612 ms: 1.77x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 317 ms: 1.77x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 646 ms: 1.72x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 261 ms: 1.71x faster                                                      |
| async_generators           | 384 ms                                                 | 242 ms: 1.59x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 483 ms: 1.48x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 492 ms: 1.47x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 448 ms: 1.16x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.47 sec: 1.03x faster                                                    |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.45x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 53.5 ms: 1.51x faster                                                     |
| nbody          | 89.3 ms                                                | 61.6 ms: 1.45x faster                                                     |
| pidigits       | 184 ms                                                 | 161 ms: 1.15x faster                                                      |
| Geometric mean | (ref)                                                  | 1.36x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.43 ms: 1.30x faster                                                     |
| regex_dna      | 168 ms                                                 | 161 ms: 1.04x faster                                                      |
| regex_compile  | 142 ms                                                 | 140 ms: 1.02x faster                                                      |
| Geometric mean | (ref)                                                  | 1.08x faster                                                              |

Benchmark hidden because not significant (1): regex_v8

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| tomli_loads          | 2.11 sec                                               | 1.44 sec: 1.46x faster                                                    |
| unpickle_pure_python | 221 us                                                 | 169 us: 1.30x faster                                                      |
| json_dumps           | 10.4 ms                                                | 7.99 ms: 1.30x faster                                                     |
| pickle_pure_python   | 308 us                                                 | 270 us: 1.14x faster                                                      |
| xml_etree_iterparse  | 96.7 ms                                                | 87.7 ms: 1.10x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 54.0 ms: 1.09x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 79.8 ms: 1.07x faster                                                     |
| json_loads           | 26.5 us                                                | 26.8 us: 1.01x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| unpickle             | 14.1 us                                                | 14.7 us: 1.05x slower                                                     |
| pickle_dict          | 31.8 us                                                | 33.4 us: 1.05x slower                                                     |
| unpickle_list        | 4.67 us                                                | 5.22 us: 1.12x slower                                                     |
| pickle               | 10.9 us                                                | 12.4 us: 1.14x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.64 us: 1.18x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.06x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.52 ms: 1.05x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.3 ms: 1.13x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.09x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 9.77 ms: 1.13x faster                                                     |
| django_template | 34.7 ms                                                | 31.0 ms: 1.12x faster                                                     |
| Geometric mean  | (ref)                                                  | 1.12x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 106 ms: 3.01x faster                                                      |
| richards_super             | 51.9 ms                                                | 20.4 ms: 2.55x faster                                                     |
| richards                   | 45.9 ms                                                | 18.3 ms: 2.52x faster                                                     |
| mdp                        | 2.42 sec                                               | 1.16 sec: 2.09x faster                                                    |
| async_tree_none            | 464 ms                                                 | 251 ms: 1.85x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 307 ms: 1.81x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 612 ms: 1.77x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 317 ms: 1.77x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 93.1 us: 1.75x faster                                                     |
| deepcopy_memo              | 40.3 us                                                | 23.2 us: 1.74x faster                                                     |
| async_tree_io_tg           | 1.11 sec                                               | 646 ms: 1.72x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 261 ms: 1.71x faster                                                      |
| scimark_sor                | 130 ms                                                 | 76.9 ms: 1.69x faster                                                     |
| spectral_norm              | 110 ms                                                 | 66.8 ms: 1.65x faster                                                     |
| deepcopy                   | 352 us                                                 | 214 us: 1.64x faster                                                      |
| async_generators           | 384 ms                                                 | 242 ms: 1.59x faster                                                      |
| float                      | 80.8 ms                                                | 53.5 ms: 1.51x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 75.9 ms: 1.50x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 483 ms: 1.48x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 492 ms: 1.47x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.44 sec: 1.46x faster                                                    |
| nbody                      | 89.3 ms                                                | 61.6 ms: 1.45x faster                                                     |
| comprehensions             | 19.8 us                                                | 13.7 us: 1.45x faster                                                     |
| scimark_fft                | 342 ms                                                 | 236 ms: 1.44x faster                                                      |
| logging_silent             | 109 ns                                                 | 76.3 ns: 1.43x faster                                                     |
| go                         | 139 ms                                                 | 99.0 ms: 1.41x faster                                                     |
| scimark_monte_carlo        | 68.4 ms                                                | 50.8 ms: 1.35x faster                                                     |
| chaos                      | 62.8 ms                                                | 47.7 ms: 1.32x faster                                                     |
| deltablue                  | 3.45 ms                                                | 2.63 ms: 1.31x faster                                                     |
| unpickle_pure_python       | 221 us                                                 | 169 us: 1.30x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.43 ms: 1.30x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 7.99 ms: 1.30x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.38 us: 1.29x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 3.75 sec: 1.26x faster                                                    |
| pyflate                    | 448 ms                                                 | 355 ms: 1.26x faster                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.21 sec: 1.25x faster                                                    |
| logging_format             | 7.35 us                                                | 5.90 us: 1.24x faster                                                     |
| pprint_safe_repr           | 743 ms                                                 | 599 ms: 1.24x faster                                                      |
| pathlib                    | 21.5 ms                                                | 17.4 ms: 1.24x faster                                                     |
| logging_simple             | 6.63 us                                                | 5.37 us: 1.24x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 62.7 ms: 1.22x faster                                                     |
| nqueens                    | 80.1 ms                                                | 65.9 ms: 1.22x faster                                                     |
| raytrace                   | 299 ms                                                 | 247 ms: 1.21x faster                                                      |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 3.67 ms: 1.20x faster                                                     |
| dulwich_log                | 78.9 ms                                                | 67.1 ms: 1.17x faster                                                     |
| asyncio_tcp                | 519 ms                                                 | 448 ms: 1.16x faster                                                      |
| pidigits                   | 184 ms                                                 | 161 ms: 1.15x faster                                                      |
| pickle_pure_python         | 308 us                                                 | 270 us: 1.14x faster                                                      |
| mako                       | 11.0 ms                                                | 9.77 ms: 1.13x faster                                                     |
| fannkuch                   | 372 ms                                                 | 331 ms: 1.13x faster                                                      |
| django_template            | 34.7 ms                                                | 31.0 ms: 1.12x faster                                                     |
| docutils                   | 2.64 sec                                               | 2.36 sec: 1.12x faster                                                    |
| html5lib                   | 63.6 ms                                                | 57.1 ms: 1.11x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 87.7 ms: 1.10x faster                                                     |
| xml_etree_process          | 59.0 ms                                                | 54.0 ms: 1.09x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.68 ms: 1.09x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 19.2 ms: 1.07x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.06 us: 1.07x faster                                                     |
| meteor_contest             | 104 ms                                                 | 96.9 ms: 1.07x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 79.8 ms: 1.07x faster                                                     |
| 2to3                       | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| generators                 | 32.2 ms                                                | 30.6 ms: 1.06x faster                                                     |
| sympy_expand               | 468 ms                                                 | 445 ms: 1.05x faster                                                      |
| json                       | 5.02 ms                                                | 4.80 ms: 1.05x faster                                                     |
| sympy_str                  | 292 ms                                                 | 280 ms: 1.04x faster                                                      |
| regex_dna                  | 168 ms                                                 | 161 ms: 1.04x faster                                                      |
| coroutines                 | 23.9 ms                                                | 23.0 ms: 1.04x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.13 sec: 1.03x faster                                                    |
| thrift                     | 791 us                                                 | 768 us: 1.03x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.47 sec: 1.03x faster                                                    |
| regex_compile              | 142 ms                                                 | 140 ms: 1.02x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 163 ms: 1.02x faster                                                      |
| json_loads                 | 26.5 us                                                | 26.8 us: 1.01x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 141 ms: 1.02x slower                                                      |
| unpickle                   | 14.1 us                                                | 14.7 us: 1.05x slower                                                     |
| pickle_dict                | 31.8 us                                                | 33.4 us: 1.05x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 7.52 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| unpickle_list              | 4.67 us                                                | 5.22 us: 1.12x slower                                                     |
| python_startup             | 9.93 ms                                                | 11.3 ms: 1.13x slower                                                     |
| pickle                     | 10.9 us                                                | 12.4 us: 1.14x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.64 us: 1.18x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 4.10 ms: 1.19x slower                                                     |
| coverage                   | 71.4 ms                                                | 85.3 ms: 1.19x slower                                                     |
| unpack_sequence            | 52.1 ns                                                | 65.0 ns: 1.25x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.31 ms: 1.40x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.64 ms: 1.50x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 193 ms: 17.90x slower                                                     |
| telco                      | 6.53 ms                                                | 129 ms: 19.83x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.15x faster                                                              |

Benchmark hidden because not significant (1): regex_v8
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-JIT/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.223x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.19x
- 95% likely to have a speedup of 1.16x
- 99% likely to have a speedup of 1.13x

# Memory
- memory change: 1.20x