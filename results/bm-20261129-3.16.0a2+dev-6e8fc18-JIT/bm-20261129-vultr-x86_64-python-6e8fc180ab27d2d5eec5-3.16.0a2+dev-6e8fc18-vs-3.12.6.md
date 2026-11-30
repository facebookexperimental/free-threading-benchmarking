# Results vs. 3.12.6

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.217x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.12x faster
- Memory change: 1.20x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| docutils       | 2.64 sec                                               | 2.33 sec: 1.13x faster                                                    |
| html5lib       | 63.6 ms                                                | 57.8 ms: 1.10x faster                                                     |
| Geometric mean | (ref)                                                  | 1.10x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_none            | 464 ms                                                 | 253 ms: 1.84x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 307 ms: 1.81x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 319 ms: 1.76x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 618 ms: 1.75x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 647 ms: 1.72x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 260 ms: 1.72x faster                                                      |
| async_generators           | 384 ms                                                 | 239 ms: 1.61x faster                                                      |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 488 ms: 1.47x faster                                                      |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 505 ms: 1.43x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 436 ms: 1.19x faster                                                      |
| coroutines                 | 23.9 ms                                                | 22.1 ms: 1.08x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                  | 1.45x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 80.8 ms                                                | 54.1 ms: 1.49x faster                                                     |
| nbody          | 89.3 ms                                                | 60.5 ms: 1.47x faster                                                     |
| pidigits       | 184 ms                                                 | 185 ms: 1.01x slower                                                      |
| Geometric mean | (ref)                                                  | 1.30x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.17 ms                                                | 2.39 ms: 1.33x faster                                                     |
| regex_dna      | 168 ms                                                 | 154 ms: 1.09x faster                                                      |
| regex_v8       | 20.6 ms                                                | 19.8 ms: 1.04x faster                                                     |
| regex_compile  | 142 ms                                                 | 141 ms: 1.01x faster                                                      |
| Geometric mean | (ref)                                                  | 1.11x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| tomli_loads          | 2.11 sec                                               | 1.49 sec: 1.42x faster                                                    |
| json_dumps           | 10.4 ms                                                | 7.84 ms: 1.32x faster                                                     |
| unpickle_pure_python | 221 us                                                 | 171 us: 1.29x faster                                                      |
| pickle_pure_python   | 308 us                                                 | 270 us: 1.14x faster                                                      |
| xml_etree_iterparse  | 96.7 ms                                                | 87.0 ms: 1.11x faster                                                     |
| xml_etree_process    | 59.0 ms                                                | 54.6 ms: 1.08x faster                                                     |
| xml_etree_generate   | 85.2 ms                                                | 80.3 ms: 1.06x faster                                                     |
| json_loads           | 26.5 us                                                | 27.0 us: 1.02x slower                                                     |
| xml_etree_parse      | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| unpickle             | 14.1 us                                                | 14.6 us: 1.04x slower                                                     |
| unpickle_list        | 4.67 us                                                | 4.90 us: 1.05x slower                                                     |
| pickle_dict          | 31.8 us                                                | 35.1 us: 1.10x slower                                                     |
| pickle               | 10.9 us                                                | 12.6 us: 1.15x slower                                                     |
| pickle_list          | 4.77 us                                                | 5.79 us: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.16 ms                                                | 7.44 ms: 1.04x slower                                                     |
| python_startup         | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| Geometric mean         | (ref)                                                  | 1.08x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.0 ms                                                | 9.81 ms: 1.12x faster                                                     |
| django_template | 34.7 ms                                                | 31.8 ms: 1.09x faster                                                     |
| Geometric mean  | (ref)                                                  | 1.11x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 319 ms                                                 | 106 ms: 3.01x faster                                                      |
| richards_super             | 51.9 ms                                                | 20.5 ms: 2.53x faster                                                     |
| richards                   | 45.9 ms                                                | 18.5 ms: 2.48x faster                                                     |
| mdp                        | 2.42 sec                                               | 1.16 sec: 2.09x faster                                                    |
| async_tree_none            | 464 ms                                                 | 253 ms: 1.84x faster                                                      |
| async_tree_memoization     | 555 ms                                                 | 307 ms: 1.81x faster                                                      |
| async_tree_memoization_tg  | 560 ms                                                 | 319 ms: 1.76x faster                                                      |
| async_tree_io              | 1.08 sec                                               | 618 ms: 1.75x faster                                                      |
| async_tree_io_tg           | 1.11 sec                                               | 647 ms: 1.72x faster                                                      |
| async_tree_none_tg         | 446 ms                                                 | 260 ms: 1.72x faster                                                      |
| typing_runtime_protocols   | 163 us                                                 | 95.5 us: 1.71x faster                                                     |
| deepcopy_memo              | 40.3 us                                                | 23.6 us: 1.71x faster                                                     |
| scimark_sor                | 130 ms                                                 | 78.3 ms: 1.66x faster                                                     |
| deepcopy                   | 352 us                                                 | 219 us: 1.61x faster                                                      |
| async_generators           | 384 ms                                                 | 239 ms: 1.61x faster                                                      |
| spectral_norm              | 110 ms                                                 | 69.3 ms: 1.59x faster                                                     |
| float                      | 80.8 ms                                                | 54.1 ms: 1.49x faster                                                     |
| nbody                      | 89.3 ms                                                | 60.5 ms: 1.47x faster                                                     |
| async_tree_cpu_io_mixed    | 715 ms                                                 | 488 ms: 1.47x faster                                                      |
| comprehensions             | 19.8 us                                                | 13.7 us: 1.44x faster                                                     |
| async_tree_cpu_io_mixed_tg | 723 ms                                                 | 505 ms: 1.43x faster                                                      |
| scimark_lu                 | 114 ms                                                 | 79.8 ms: 1.43x faster                                                     |
| tomli_loads                | 2.11 sec                                               | 1.49 sec: 1.42x faster                                                    |
| go                         | 139 ms                                                 | 98.9 ms: 1.41x faster                                                     |
| logging_silent             | 109 ns                                                 | 79.3 ns: 1.37x faster                                                     |
| scimark_fft                | 342 ms                                                 | 255 ms: 1.34x faster                                                      |
| regex_effbot               | 3.17 ms                                                | 2.39 ms: 1.33x faster                                                     |
| json_dumps                 | 10.4 ms                                                | 7.84 ms: 1.32x faster                                                     |
| pyflate                    | 448 ms                                                 | 342 ms: 1.31x faster                                                      |
| scimark_monte_carlo        | 68.4 ms                                                | 52.8 ms: 1.30x faster                                                     |
| chaos                      | 62.8 ms                                                | 48.5 ms: 1.29x faster                                                     |
| unpickle_pure_python       | 221 us                                                 | 171 us: 1.29x faster                                                      |
| deltablue                  | 3.45 ms                                                | 2.72 ms: 1.27x faster                                                     |
| logging_format             | 7.35 us                                                | 5.89 us: 1.25x faster                                                     |
| deepcopy_reduce            | 3.08 us                                                | 2.47 us: 1.25x faster                                                     |
| logging_simple             | 6.63 us                                                | 5.34 us: 1.24x faster                                                     |
| nqueens                    | 80.1 ms                                                | 65.0 ms: 1.23x faster                                                     |
| bpe_tokeniser              | 4.74 sec                                               | 3.85 sec: 1.23x faster                                                    |
| pathlib                    | 21.5 ms                                                | 17.6 ms: 1.22x faster                                                     |
| crypto_pyaes               | 76.6 ms                                                | 62.7 ms: 1.22x faster                                                     |
| raytrace                   | 299 ms                                                 | 248 ms: 1.21x faster                                                      |
| pprint_safe_repr           | 743 ms                                                 | 618 ms: 1.20x faster                                                      |
| asyncio_tcp                | 519 ms                                                 | 436 ms: 1.19x faster                                                      |
| pprint_pformat             | 1.52 sec                                               | 1.29 sec: 1.18x faster                                                    |
| dulwich_log                | 78.9 ms                                                | 67.5 ms: 1.17x faster                                                     |
| pickle_pure_python         | 308 us                                                 | 270 us: 1.14x faster                                                      |
| docutils                   | 2.64 sec                                               | 2.33 sec: 1.13x faster                                                    |
| fannkuch                   | 372 ms                                                 | 330 ms: 1.13x faster                                                      |
| mako                       | 11.0 ms                                                | 9.81 ms: 1.12x faster                                                     |
| generators                 | 32.2 ms                                                | 28.8 ms: 1.12x faster                                                     |
| xml_etree_iterparse        | 96.7 ms                                                | 87.0 ms: 1.11x faster                                                     |
| html5lib                   | 63.6 ms                                                | 57.8 ms: 1.10x faster                                                     |
| django_template            | 34.7 ms                                                | 31.8 ms: 1.09x faster                                                     |
| regex_dna                  | 168 ms                                                 | 154 ms: 1.09x faster                                                      |
| hexiom                     | 6.17 ms                                                | 5.66 ms: 1.09x faster                                                     |
| sqlite_synth               | 2.20 us                                                | 2.03 us: 1.08x faster                                                     |
| coroutines                 | 23.9 ms                                                | 22.1 ms: 1.08x faster                                                     |
| scimark_sparse_mat_mult    | 4.39 ms                                                | 4.07 ms: 1.08x faster                                                     |
| xml_etree_process          | 59.0 ms                                                | 54.6 ms: 1.08x faster                                                     |
| meteor_contest             | 104 ms                                                 | 96.4 ms: 1.07x faster                                                     |
| xml_etree_generate         | 85.2 ms                                                | 80.3 ms: 1.06x faster                                                     |
| 2to3                       | 264 ms                                                 | 249 ms: 1.06x faster                                                      |
| sympy_integrate            | 20.5 ms                                                | 19.7 ms: 1.04x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                               | 1.45 sec: 1.04x faster                                                    |
| regex_v8                   | 20.6 ms                                                | 19.8 ms: 1.04x faster                                                     |
| pycparser                  | 1.17 sec                                               | 1.13 sec: 1.04x faster                                                    |
| json                       | 5.02 ms                                                | 4.88 ms: 1.03x faster                                                     |
| sympy_expand               | 468 ms                                                 | 460 ms: 1.02x faster                                                      |
| thrift                     | 791 us                                                 | 780 us: 1.02x faster                                                      |
| regex_compile              | 142 ms                                                 | 141 ms: 1.01x faster                                                      |
| sympy_sum                  | 166 ms                                                 | 165 ms: 1.01x faster                                                      |
| pidigits                   | 184 ms                                                 | 185 ms: 1.01x slower                                                      |
| json_loads                 | 26.5 us                                                | 27.0 us: 1.02x slower                                                     |
| xml_etree_parse            | 139 ms                                                 | 142 ms: 1.02x slower                                                      |
| python_startup_no_site     | 7.16 ms                                                | 7.44 ms: 1.04x slower                                                     |
| unpickle                   | 14.1 us                                                | 14.6 us: 1.04x slower                                                     |
| gc_traversal               | 3.46 ms                                                | 3.61 ms: 1.04x slower                                                     |
| unpickle_list              | 4.67 us                                                | 4.90 us: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                 | 543 ms: 1.05x slower                                                      |
| pickle_dict                | 31.8 us                                                | 35.1 us: 1.10x slower                                                     |
| python_startup             | 9.93 ms                                                | 11.1 ms: 1.12x slower                                                     |
| pickle                     | 10.9 us                                                | 12.6 us: 1.15x slower                                                     |
| coverage                   | 71.4 ms                                                | 84.7 ms: 1.19x slower                                                     |
| pickle_list                | 4.77 us                                                | 5.79 us: 1.22x slower                                                     |
| create_gc_cycles           | 1.09 ms                                                | 1.34 ms: 1.23x slower                                                     |
| unpack_sequence            | 52.1 ns                                                | 63.8 ns: 1.23x slower                                                     |
| bench_thread_pool          | 941 us                                                 | 1.30 ms: 1.38x slower                                                     |
| bench_mp_pool              | 10.8 ms                                                | 181 ms: 16.78x slower                                                     |
| telco                      | 6.53 ms                                                | 132 ms: 20.29x slower                                                     |
| Geometric mean             | (ref)                                                  | 1.14x faster                                                              |

Benchmark hidden because not significant (1): sympy_str
Ignored benchmarks (15) of results/bm-20240906-3.12.6-a4a2d2b/bm-20240906-vultr-x86_64-python-v3.12.6-3.12.6-a4a2d2b.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, mypy2, sqlalchemy_declarative, sqlalchemy_imperative, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-JIT/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.217x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.18x
- 95% likely to have a speedup of 1.15x
- 99% likely to have a speedup of 1.12x

# Memory
- memory change: 1.20x