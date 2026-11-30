# Results vs. 3.13.0rc2

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.093x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.05x faster
- Memory change: 1.17x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.23 sec: 1.18x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.9 ms: 1.19x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 323 ms: 1.42x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 479 ms: 1.39x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 642 ms: 1.37x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 675 ms: 1.33x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 270 ms: 1.31x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 495 ms: 1.28x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 334 ms: 1.23x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 273 ms: 1.22x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 441 ms: 1.14x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.04x faster                                                    |
| coroutines                 | 23.3 ms                                                                | 24.0 ms: 1.03x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.24x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 182 ms: 1.19x faster                                                      |
| float          | 76.7 ms                                                                | 67.9 ms: 1.13x faster                                                     |
| nbody          | 85.3 ms                                                                | 79.8 ms: 1.07x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 3.01 ms: 1.07x faster                                                     |
| regex_dna      | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.02x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 7.95 ms: 1.34x faster                                                     |
| unpickle_list        | 4.60 us                                                                | 4.14 us: 1.11x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.81 sec: 1.11x faster                                                    |
| xml_etree_process    | 59.2 ms                                                                | 56.4 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 81.5 ms: 1.05x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 90.2 ms: 1.05x faster                                                     |
| unpickle             | 14.6 us                                                                | 14.0 us: 1.05x faster                                                     |
| json_loads           | 27.3 us                                                                | 26.6 us: 1.03x faster                                                     |
| pickle_dict          | 32.7 us                                                                | 32.3 us: 1.01x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 209 us: 1.01x slower                                                      |
| pickle_list          | 4.81 us                                                                | 5.08 us: 1.05x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 308 us: 1.06x slower                                                      |
| pickle               | 11.4 us                                                                | 12.5 us: 1.10x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 151 ms: 1.11x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.03x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.46 ms: 1.01x slower                                                     |
| python_startup         | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 32.6 ms: 1.05x faster                                                     |
| mako            | 11.2 ms                                                                | 11.5 ms: 1.02x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.01x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 103 ms: 3.08x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.08 sec: 2.16x faster                                                    |
| deepcopy                   | 357 us                                                                 | 211 us: 1.70x faster                                                      |
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 99.5 us: 1.56x faster                                                     |
| deepcopy_memo              | 38.1 us                                                                | 26.4 us: 1.44x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 323 ms: 1.42x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 479 ms: 1.39x faster                                                      |
| go                         | 141 ms                                                                 | 101 ms: 1.39x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 642 ms: 1.37x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 7.95 ms: 1.34x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.34 us: 1.34x faster                                                     |
| async_tree_io_tg           | 901 ms                                                                 | 675 ms: 1.33x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 270 ms: 1.31x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 83.7 ms: 1.28x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 495 ms: 1.28x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 278 ms: 1.25x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 107 ms: 1.25x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 334 ms: 1.23x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 273 ms: 1.22x faster                                                      |
| pidigits                   | 216 ms                                                                 | 182 ms: 1.19x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 57.9 ms: 1.19x faster                                                     |
| pyflate                    | 449 ms                                                                 | 379 ms: 1.18x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.23 sec: 1.18x faster                                                    |
| scimark_lu                 | 112 ms                                                                 | 97.8 ms: 1.15x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.14 ms: 1.15x faster                                                     |
| asyncio_tcp                | 502 ms                                                                 | 441 ms: 1.14x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 65.5 ms: 1.14x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 58.1 ms: 1.13x faster                                                     |
| comprehensions             | 16.6 us                                                                | 14.7 us: 1.13x faster                                                     |
| float                      | 76.7 ms                                                                | 67.9 ms: 1.13x faster                                                     |
| richards                   | 44.4 ms                                                                | 39.3 ms: 1.13x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 87.6 ns: 1.12x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.3 ms: 1.11x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 69.9 ms: 1.11x faster                                                     |
| richards_super             | 50.4 ms                                                                | 45.3 ms: 1.11x faster                                                     |
| unpickle_list              | 4.60 us                                                                | 4.14 us: 1.11x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.81 sec: 1.11x faster                                                    |
| bpe_tokeniser              | 4.46 sec                                                               | 4.02 sec: 1.11x faster                                                    |
| chaos                      | 56.3 ms                                                                | 50.7 ms: 1.11x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.2 ms: 1.08x faster                                                     |
| deltablue                  | 3.10 ms                                                                | 2.86 ms: 1.08x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.53 ms: 1.08x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.7 ms: 1.07x faster                                                     |
| nbody                      | 85.3 ms                                                                | 79.8 ms: 1.07x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 3.01 ms: 1.07x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.53 us: 1.06x faster                                                     |
| logging_simple             | 6.14 us                                                                | 5.83 us: 1.05x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 56.4 ms: 1.05x faster                                                     |
| pycparser                  | 1.12 sec                                                               | 1.07 sec: 1.05x faster                                                    |
| xml_etree_generate         | 85.4 ms                                                                | 81.5 ms: 1.05x faster                                                     |
| django_template            | 34.2 ms                                                                | 32.6 ms: 1.05x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 90.2 ms: 1.05x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.15 us: 1.05x faster                                                     |
| unpickle                   | 14.6 us                                                                | 14.0 us: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.04x faster                                                    |
| 2to3                       | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| fannkuch                   | 376 ms                                                                 | 363 ms: 1.04x faster                                                      |
| sympy_sum                  | 154 ms                                                                 | 149 ms: 1.04x faster                                                      |
| raytrace                   | 250 ms                                                                 | 241 ms: 1.04x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| json_loads                 | 27.3 us                                                                | 26.6 us: 1.03x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 267 ms: 1.02x faster                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 66.6 ms: 1.02x faster                                                     |
| pickle_dict                | 32.7 us                                                                | 32.3 us: 1.01x faster                                                     |
| thrift                     | 772 us                                                                 | 765 us: 1.01x faster                                                      |
| unpickle_pure_python       | 208 us                                                                 | 209 us: 1.01x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.46 sec: 1.01x slower                                                    |
| python_startup_no_site     | 7.41 ms                                                                | 7.46 ms: 1.01x slower                                                     |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| mako                       | 11.2 ms                                                                | 11.5 ms: 1.02x slower                                                     |
| json                       | 4.98 ms                                                                | 5.10 ms: 1.02x slower                                                     |
| coroutines                 | 23.3 ms                                                                | 24.0 ms: 1.03x slower                                                     |
| generators                 | 28.5 ms                                                                | 29.6 ms: 1.04x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| pickle_list                | 4.81 us                                                                | 5.08 us: 1.05x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 308 us: 1.06x slower                                                      |
| unpack_sequence            | 39.3 ns                                                                | 42.6 ns: 1.08x slower                                                     |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| pickle                     | 11.4 us                                                                | 12.5 us: 1.10x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 3.66 ms: 1.10x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 151 ms: 1.11x slower                                                      |
| create_gc_cycles           | 1.33 ms                                                                | 1.49 ms: 1.12x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.28 ms: 1.39x slower                                                     |
| telco                      | 7.77 ms                                                                | 154 ms: 19.77x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 263 ms: 23.87x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.04x faster                                                              |

Benchmark hidden because not significant (4): sympy_expand, meteor_contest, coverage, pprint_safe_repr
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-CLANG/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.093x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.07x
- 95% likely to have a speedup of 1.06x
- 99% likely to have a speedup of 1.05x

# Memory
- memory change: 1.17x