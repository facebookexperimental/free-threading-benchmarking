# Results vs. 3.12.6

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.108x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.05x faster
- Memory change: 1.15x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| docutils       | 2.64 sec                                               | 2.25 sec: 1.17x faster                                                    |
| html5lib       | 63.6 ms                                                | 56.5 ms: 1.13x faster                                                     |
| Geometric mean | (ref)                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 384 ms                                                 | 227 ms: 1.69x faster                                                      |
| async_tree_none            | 464 ms                                                 | 276 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 331 ms: 1.68x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 654 ms: 1.66x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 339 ms: 1.65x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 688 ms: 1.61x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 505 ms: 1.42x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 520 ms: 1.39x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 444 ms: 1.17x faster                                                      |
| coroutines                 | 23.9 ms                                                | 22.6 ms: 1.06x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.46 sec: 1.04x faster                                                    |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.40x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 70.1 ms: 1.15x faster                                                     |
| pidigits       | 184 ms                                                 | 177 ms: 1.04x faster                                                      |
| nbody          | 89.3 ms                                                | 91.5 ms: 1.03x slower                                                     |
| Geometric mean | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.55 ms: 1.24x faster                                                     |
| regex_v8       | 20.6 ms                                                | 21.2 ms: 1.03x slower                                                     |
| regex_dna      | 168 ms                                                 | 173 ms: 1.03x slower                                                      |
| regex_compile  | 142 ms                                                 | 147 ms: 1.03x slower                                                      |
| Geometric mean | (ref)                                                  | 1.03x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.4 ms                                                | 8.35 ms: 1.24x faster                                                     |
| tomli_loads          | 2.11 sec                                               | 1.79 sec: 1.18x faster                                                    |
| xml_etree_iterparse  | 96.7 ms                                                | 89.6 ms: 1.08x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 210 us: 1.05x faster                                                      |
| pickle_pure_python   | 308 us                                                 | 309 us: 1.01x slower                                                      |
| xml_etree_process    | 59.0 ms                                                | 59.7 ms: 1.01x slower                                                     |
| json_loads           | 26.5 us                                                | 27.2 us: 1.03x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 142 ms: 1.03x slower                                                      |
| unpickle             | 14.1 us                                                | 14.5 us: 1.03x slower                                                     |
| pickle_dict          | 31.8 us                                                | 33.6 us: 1.06x slower                                                     |
| unpickle_list        | 4.67 us                                                | 4.96 us: 1.06x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.14 us: 1.08x slower                                                     |
| pickle               | 10.9 us                                                | 12.1 us: 1.11x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.01x faster                                                              |

Benchmark hidden because not significant (1): xml_etree_generate

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.31 ms: 1.02x slower                                                     |
| python_startup         | 9.93 ms                                                | 10.9 ms: 1.10x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.06x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.7 ms                                                | 35.4 ms: 1.02x slower                                                     |
| mako            | 11.0 ms                                                | 11.6 ms: 1.05x slower                                                     |
| Geometric mean  | (ref)                                                  | 1.04x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 106 ms: 3.00x faster                                                      |
| mdp                        | 2.42 sec                                               | 1.12 sec: 2.15x faster                                                    |
| async_generators           | 384 ms                                                 | 227 ms: 1.69x faster                                                      |
| async_tree_none            | 464 ms                                                 | 276 ms: 1.68x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 331 ms: 1.68x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 654 ms: 1.66x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 339 ms: 1.65x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 688 ms: 1.61x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 277 ms: 1.61x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 105 us: 1.56x faster                                                      |
| deepcopy                   | 352 us                                                 | 230 us: 1.53x faster                                                      |
| deepcopy_memo              | 40.3 us                                                | 27.7 us: 1.46x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 505 ms: 1.42x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 520 ms: 1.39x faster                                                      |
| go                         | 139 ms                                                 | 102 ms: 1.36x faster                                                      |
| unpack_sequence            | 52.1 ns                                                | 40.0 ns: 1.30x faster                                                     |
| comprehensions             | 19.8 us                                                | 15.7 us: 1.26x faster                                                     |
| regex_effbot               | 3.17 ms                                                | 2.55 ms: 1.24x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 8.35 ms: 1.24x faster                                                     |
| scimark_sor                | 130 ms                                                 | 105 ms: 1.23x faster                                                      |
| dulwich_log                | 78.9 ms                                                | 64.2 ms: 1.23x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.51 us: 1.23x faster                                                     |
| pathlib                    | 21.5 ms                                                | 17.6 ms: 1.22x faster                                                     |
| spectral_norm              | 110 ms                                                 | 91.1 ms: 1.21x faster                                                     |
| raytrace                   | 299 ms                                                 | 254 ms: 1.18x faster                                                      |
| tomli_loads                | 2.11 sec                                               | 1.79 sec: 1.18x faster                                                    |
| docutils                   | 2.64 sec                                               | 2.25 sec: 1.17x faster                                                    |
| asyncio_tcp                | 519 ms                                                 | 444 ms: 1.17x faster                                                      |
| pyflate                    | 448 ms                                                 | 385 ms: 1.16x faster                                                      |
| chaos                      | 62.8 ms                                                | 54.4 ms: 1.15x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 4.11 sec: 1.15x faster                                                    |
| float                      | 80.8 ms                                                | 70.1 ms: 1.15x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 66.5 ms: 1.15x faster                                                     |
| logging_silent             | 109 ns                                                 | 95.7 ns: 1.14x faster                                                     |
| html5lib                   | 63.6 ms                                                | 56.5 ms: 1.13x faster                                                     |
| generators                 | 32.2 ms                                                | 28.7 ms: 1.12x faster                                                     |
| scimark_fft                | 342 ms                                                 | 304 ms: 1.12x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 61.6 ms: 1.11x faster                                                     |
| logging_format             | 7.35 us                                                | 6.71 us: 1.09x faster                                                     |
| hexiom                     | 6.17 ms                                                | 5.66 ms: 1.09x faster                                                     |
| logging_simple             | 6.63 us                                                | 6.08 us: 1.09x faster                                                     |
| sympy_integrate            | 20.5 ms                                                | 18.9 ms: 1.09x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 89.6 ms: 1.08x faster                                                     |
| sympy_sum                  | 166 ms                                                 | 154 ms: 1.08x faster                                                      |
| sympy_str                  | 292 ms                                                 | 274 ms: 1.06x faster                                                      |
| deltablue                  | 3.45 ms                                                | 3.25 ms: 1.06x faster                                                     |
| nqueens                    | 80.1 ms                                                | 75.5 ms: 1.06x faster                                                     |
| coroutines                 | 23.9 ms                                                | 22.6 ms: 1.06x faster                                                     |
| scimark_lu                 | 114 ms                                                 | 108 ms: 1.05x faster                                                      |
| unpickle_pure_python       | 221 us                                                 | 210 us: 1.05x faster                                                      |
| richards                   | 45.9 ms                                                | 43.7 ms: 1.05x faster                                                     |
| 2to3                       | 264 ms                                                 | 251 ms: 1.05x faster                                                      |
| pidigits                   | 184 ms                                                 | 177 ms: 1.04x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.46 sec: 1.04x faster                                                    |
| richards_super             | 51.9 ms                                                | 50.2 ms: 1.03x faster                                                     |
| pprint_pformat             | 1.52 sec                                               | 1.48 sec: 1.03x faster                                                    |
| pprint_safe_repr           | 743 ms                                                 | 723 ms: 1.03x faster                                                      |
| meteor_contest             | 104 ms                                                 | 101 ms: 1.03x faster                                                      |
| pycparser                  | 1.17 sec                                               | 1.15 sec: 1.02x faster                                                    |
| sqlite_synth               | 2.20 us                                                | 2.16 us: 1.02x faster                                                     |
| sympy_expand               | 468 ms                                                 | 463 ms: 1.01x faster                                                      |
| gc_traversal               | 3.46 ms                                                | 3.45 ms: 1.00x faster                                                     |
| fannkuch                   | 372 ms                                                 | 373 ms: 1.00x slower                                                      |
| pickle_pure_python         | 308 us                                                 | 309 us: 1.01x slower                                                      |
| xml_etree_process          | 59.0 ms                                                | 59.7 ms: 1.01x slower                                                     |
| django_template            | 34.7 ms                                                | 35.4 ms: 1.02x slower                                                     |
| python_startup_no_site     | 7.16 ms                                                | 7.31 ms: 1.02x slower                                                     |
| nbody                      | 89.3 ms                                                | 91.5 ms: 1.03x slower                                                     |
| json_loads                 | 26.5 us                                                | 27.2 us: 1.03x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 142 ms: 1.03x slower                                                      |
| regex_v8                   | 20.6 ms                                                | 21.2 ms: 1.03x slower                                                     |
| regex_dna                  | 168 ms                                                 | 173 ms: 1.03x slower                                                      |
| unpickle                   | 14.1 us                                                | 14.5 us: 1.03x slower                                                     |
| regex_compile              | 142 ms                                                 | 147 ms: 1.03x slower                                                      |
| mako                       | 11.0 ms                                                | 11.6 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| pickle_dict                | 31.8 us                                                | 33.6 us: 1.06x slower                                                     |
| unpickle_list              | 4.67 us                                                | 4.96 us: 1.06x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.14 us: 1.08x slower                                                     |
| python_startup             | 9.93 ms                                                | 10.9 ms: 1.10x slower                                                     |
| pickle                     | 10.9 us                                                | 12.1 us: 1.11x slower                                                     |
| coverage                   | 71.4 ms                                                | 84.2 ms: 1.18x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.33 ms: 1.22x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.32 ms: 1.40x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 225 ms: 20.85x slower                                                     |
| telco                      | 6.53 ms                                                | 155 ms: 23.78x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.06x faster                                                              |

Benchmark hidden because not significant (4): scimark_sparse_mat_mult, thrift, json, xml_etree_generate
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.108x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.06x
- 95% likely to have a speedup of 1.06x
- 99% likely to have a speedup of 1.05x

# Memory
- memory change: 1.15x