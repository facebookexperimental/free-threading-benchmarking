# Results vs. 3.13.0rc2

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.055x slower
- HPT reliability: 87.35%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 290 ms: 1.12x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.77 sec: 1.05x slower                                                    |
| html5lib       | 68.6 ms                                                                | 65.2 ms: 1.05x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 289 ms: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 699 ms: 1.29x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 709 ms: 1.24x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 406 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 592 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 573 ms: 1.11x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 462 ms: 1.09x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 336 ms: 1.05x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 400 ms: 1.02x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.58 sec: 1.04x slower                                                    |
| coroutines                 | 23.3 ms                                                                | 26.9 ms: 1.15x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.09x faster                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 203 ms: 1.07x faster                                                      |
| float          | 76.7 ms                                                                | 81.6 ms: 1.06x slower                                                     |
| nbody          | 85.3 ms                                                                | 118 ms: 1.38x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.11x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 20.0 ms: 1.16x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 2.85 ms: 1.12x faster                                                     |
| regex_dna      | 189 ms                                                                 | 177 ms: 1.06x faster                                                      |
| regex_compile  | 131 ms                                                                 | 169 ms: 1.28x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.02x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.29 ms: 1.14x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.98 sec: 1.02x faster                                                    |
| pickle_dict          | 32.7 us                                                                | 33.1 us: 1.01x slower                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 95.7 ms: 1.01x slower                                                     |
| pickle               | 11.4 us                                                                | 11.9 us: 1.05x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 144 ms: 1.06x slower                                                      |
| json_loads           | 27.3 us                                                                | 30.6 us: 1.12x slower                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 96.0 ms: 1.12x slower                                                     |
| unpickle             | 14.6 us                                                                | 16.6 us: 1.14x slower                                                     |
| unpickle_pure_python | 208 us                                                                 | 239 us: 1.15x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| pickle_list          | 4.81 us                                                                | 5.74 us: 1.19x slower                                                     |
| xml_etree_process    | 59.2 ms                                                                | 72.7 ms: 1.23x slower                                                     |
| unpickle_list        | 4.60 us                                                                | 5.77 us: 1.25x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.09x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.90 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 40.5 ms: 1.19x slower                                                     |
| mako            | 11.2 ms                                                                | 15.6 ms: 1.39x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.28x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.78x faster                                                      |
| gc_traversal               | 3.32 ms                                                                | 1.80 ms: 1.84x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.29 sec: 1.82x faster                                                    |
| bench_mp_pool              | 11.0 ms                                                                | 6.58 ms: 1.67x faster                                                     |
| deepcopy                   | 357 us                                                                 | 263 us: 1.36x faster                                                      |
| async_generators           | 375 ms                                                                 | 289 ms: 1.29x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 699 ms: 1.29x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 121 us: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 709 ms: 1.24x faster                                                      |
| go                         | 141 ms                                                                 | 120 ms: 1.17x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 32.6 us: 1.17x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 20.0 ms: 1.16x faster                                                     |
| json_dumps                 | 10.6 ms                                                                | 9.29 ms: 1.14x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 1.98 us: 1.13x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 406 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 592 ms: 1.13x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.85 ms: 1.12x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 119 ms: 1.12x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 573 ms: 1.11x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 462 ms: 1.09x faster                                                      |
| pathlib                    | 19.3 ms                                                                | 18.0 ms: 1.07x faster                                                     |
| pidigits                   | 216 ms                                                                 | 203 ms: 1.07x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 177 ms: 1.06x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 329 ms: 1.06x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 65.2 ms: 1.05x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 336 ms: 1.05x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.97 us: 1.05x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.26 sec: 1.05x faster                                                    |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 400 ms: 1.02x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 73.0 ms: 1.02x faster                                                     |
| pyflate                    | 449 ms                                                                 | 441 ms: 1.02x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.98 sec: 1.02x faster                                                    |
| spectral_norm              | 108 ms                                                                 | 106 ms: 1.02x faster                                                      |
| pickle_dict                | 32.7 us                                                                | 33.1 us: 1.01x slower                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 95.7 ms: 1.01x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.35 ms: 1.01x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.16 sec: 1.04x slower                                                    |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.58 sec: 1.04x slower                                                    |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.96 ms: 1.04x slower                                                     |
| pickle                     | 11.4 us                                                                | 11.9 us: 1.05x slower                                                     |
| docutils                   | 2.63 sec                                                               | 2.77 sec: 1.05x slower                                                    |
| xml_etree_parse            | 136 ms                                                                 | 144 ms: 1.06x slower                                                      |
| float                      | 76.7 ms                                                                | 81.6 ms: 1.06x slower                                                     |
| chaos                      | 56.3 ms                                                                | 60.6 ms: 1.08x slower                                                     |
| scimark_lu                 | 112 ms                                                                 | 121 ms: 1.08x slower                                                      |
| comprehensions             | 16.6 us                                                                | 18.0 us: 1.09x slower                                                     |
| json                       | 4.98 ms                                                                | 5.46 ms: 1.10x slower                                                     |
| logging_format             | 6.92 us                                                                | 7.61 us: 1.10x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 109 ns: 1.11x slower                                                      |
| pprint_safe_repr           | 719 ms                                                                 | 796 ms: 1.11x slower                                                      |
| sympy_integrate            | 19.7 ms                                                                | 21.9 ms: 1.11x slower                                                     |
| hexiom                     | 5.95 ms                                                                | 6.64 ms: 1.12x slower                                                     |
| 2to3                       | 259 ms                                                                 | 290 ms: 1.12x slower                                                      |
| json_loads                 | 27.3 us                                                                | 30.6 us: 1.12x slower                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 96.0 ms: 1.12x slower                                                     |
| nqueens                    | 77.7 ms                                                                | 87.6 ms: 1.13x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.64 sec: 1.13x slower                                                    |
| unpickle                   | 14.6 us                                                                | 16.6 us: 1.14x slower                                                     |
| logging_simple             | 6.14 us                                                                | 7.01 us: 1.14x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 239 us: 1.15x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 26.9 ms: 1.15x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 316 ms: 1.15x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 179 ms: 1.16x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 527 ms: 1.16x slower                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 77.1 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 293 ms: 1.17x slower                                                      |
| richards                   | 44.4 ms                                                                | 52.6 ms: 1.18x slower                                                     |
| django_template            | 34.2 ms                                                                | 40.5 ms: 1.19x slower                                                     |
| richards_super             | 50.4 ms                                                                | 59.8 ms: 1.19x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 347 us: 1.19x slower                                                      |
| pickle_list                | 4.81 us                                                                | 5.74 us: 1.19x slower                                                     |
| deltablue                  | 3.10 ms                                                                | 3.70 ms: 1.20x slower                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 8.90 ms: 1.20x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 123 ms: 1.21x slower                                                      |
| python_startup             | 11.0 ms                                                                | 13.4 ms: 1.21x slower                                                     |
| unpack_sequence            | 39.3 ns                                                                | 47.8 ns: 1.22x slower                                                     |
| thrift                     | 772 us                                                                 | 941 us: 1.22x slower                                                      |
| xml_etree_process          | 59.2 ms                                                                | 72.7 ms: 1.23x slower                                                     |
| generators                 | 28.5 ms                                                                | 35.3 ms: 1.24x slower                                                     |
| unpickle_list              | 4.60 us                                                                | 5.77 us: 1.25x slower                                                     |
| fannkuch                   | 376 ms                                                                 | 480 ms: 1.28x slower                                                      |
| regex_compile              | 131 ms                                                                 | 169 ms: 1.28x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 89.6 ms: 1.31x slower                                                     |
| nbody                      | 85.3 ms                                                                | 118 ms: 1.38x slower                                                      |
| mako                       | 11.2 ms                                                                | 15.6 ms: 1.39x slower                                                     |
| coverage                   | 82.5 ms                                                                | 117 ms: 1.42x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.41 ms: 1.53x slower                                                     |
| telco                      | 7.77 ms                                                                | 172 ms: 22.12x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.06x slower                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-NOGIL/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.055x slower

# HPT report

- Reliability score: 87.35% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x