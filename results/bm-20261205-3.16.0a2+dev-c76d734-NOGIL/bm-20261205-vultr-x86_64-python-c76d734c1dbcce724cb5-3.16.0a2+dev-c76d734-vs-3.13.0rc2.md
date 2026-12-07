# Results vs. 3.13.0rc2

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.041x slower
- HPT reliability: 76.57%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.29x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 288 ms: 1.11x slower                                                      |
| docutils       | 2.63 sec                                                               | 2.77 sec: 1.06x slower                                                    |
| html5lib       | 68.6 ms                                                                | 65.8 ms: 1.04x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.04x slower                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 699 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 293 ms: 1.28x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 722 ms: 1.22x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 570 ms: 1.17x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 406 ms: 1.13x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 571 ms: 1.11x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 459 ms: 1.09x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 336 ms: 1.05x faster                                                      |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 400 ms: 1.03x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.58 sec: 1.05x slower                                                    |
| coroutines                 | 23.3 ms                                                                | 25.3 ms: 1.08x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.09x faster                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 161 ms: 1.35x faster                                                      |
| float          | 76.7 ms                                                                | 83.5 ms: 1.09x slower                                                     |
| nbody          | 85.3 ms                                                                | 116 ms: 1.36x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.03x slower                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 20.8 ms: 1.12x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 2.92 ms: 1.10x faster                                                     |
| regex_dna      | 189 ms                                                                 | 184 ms: 1.03x faster                                                      |
| regex_compile  | 131 ms                                                                 | 166 ms: 1.27x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.00x slower                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.37 ms: 1.13x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.89 sec: 1.06x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 93.8 ms: 1.01x faster                                                     |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| unpickle_pure_python | 208 us                                                                 | 230 us: 1.10x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 95.5 ms: 1.12x slower                                                     |
| pickle               | 11.4 us                                                                | 12.8 us: 1.12x slower                                                     |
| json_loads           | 27.3 us                                                                | 30.8 us: 1.13x slower                                                     |
| pickle_dict          | 32.7 us                                                                | 37.7 us: 1.15x slower                                                     |
| unpickle             | 14.6 us                                                                | 16.9 us: 1.16x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 348 us: 1.19x slower                                                      |
| pickle_list          | 4.81 us                                                                | 5.74 us: 1.19x slower                                                     |
| xml_etree_process    | 59.2 ms                                                                | 71.6 ms: 1.21x slower                                                     |
| unpickle_list        | 4.60 us                                                                | 5.61 us: 1.22x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.10x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 8.90 ms: 1.20x slower                                                     |
| python_startup         | 11.0 ms                                                                | 13.3 ms: 1.21x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.21x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 39.6 ms: 1.16x slower                                                     |
| mako            | 11.2 ms                                                                | 15.5 ms: 1.38x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.27x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.78x faster                                                      |
| gc_traversal               | 3.32 ms                                                                | 1.80 ms: 1.84x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.29 sec: 1.82x faster                                                    |
| bench_mp_pool              | 11.0 ms                                                                | 6.54 ms: 1.68x faster                                                     |
| deepcopy                   | 357 us                                                                 | 263 us: 1.36x faster                                                      |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.35x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 699 ms: 1.29x faster                                                      |
| async_generators           | 375 ms                                                                 | 293 ms: 1.28x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 122 us: 1.27x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 722 ms: 1.22x faster                                                      |
| go                         | 141 ms                                                                 | 118 ms: 1.19x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 32.2 us: 1.18x faster                                                     |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 570 ms: 1.17x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 117 ms: 1.14x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 9.37 ms: 1.13x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 406 ms: 1.13x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 310 ms: 1.12x faster                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.01 us: 1.12x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 20.8 ms: 1.12x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 571 ms: 1.11x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.92 ms: 1.10x faster                                                     |
| asyncio_tcp                | 502 ms                                                                 | 459 ms: 1.09x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 98.5 ms: 1.09x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.09 sec: 1.09x faster                                                    |
| pathlib                    | 19.3 ms                                                                | 17.9 ms: 1.08x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.91 us: 1.07x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.89 sec: 1.06x faster                                                    |
| async_tree_none            | 353 ms                                                                 | 336 ms: 1.05x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.53 ms: 1.05x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 71.1 ms: 1.05x faster                                                     |
| pyflate                    | 449 ms                                                                 | 430 ms: 1.04x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 65.8 ms: 1.04x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 184 ms: 1.03x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 400 ms: 1.03x faster                                                      |
| xml_etree_iterparse        | 94.4 ms                                                                | 93.8 ms: 1.01x faster                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.36 ms: 1.02x slower                                                     |
| scimark_lu                 | 112 ms                                                                 | 115 ms: 1.03x slower                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.58 sec: 1.05x slower                                                    |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| docutils                   | 2.63 sec                                                               | 2.77 sec: 1.06x slower                                                    |
| pycparser                  | 1.12 sec                                                               | 1.18 sec: 1.06x slower                                                    |
| comprehensions             | 16.6 us                                                                | 17.7 us: 1.07x slower                                                     |
| chaos                      | 56.3 ms                                                                | 60.2 ms: 1.07x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 105 ns: 1.07x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 25.3 ms: 1.08x slower                                                     |
| hexiom                     | 5.95 ms                                                                | 6.46 ms: 1.09x slower                                                     |
| float                      | 76.7 ms                                                                | 83.5 ms: 1.09x slower                                                     |
| sympy_integrate            | 19.7 ms                                                                | 21.6 ms: 1.09x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 791 ms: 1.10x slower                                                      |
| json                       | 4.98 ms                                                                | 5.48 ms: 1.10x slower                                                     |
| logging_format             | 6.92 us                                                                | 7.62 us: 1.10x slower                                                     |
| unpickle_pure_python       | 208 us                                                                 | 230 us: 1.10x slower                                                      |
| 2to3                       | 259 ms                                                                 | 288 ms: 1.11x slower                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 95.5 ms: 1.12x slower                                                     |
| logging_simple             | 6.14 us                                                                | 6.88 us: 1.12x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.63 sec: 1.12x slower                                                    |
| pickle                     | 11.4 us                                                                | 12.8 us: 1.12x slower                                                     |
| json_loads                 | 27.3 us                                                                | 30.8 us: 1.13x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 309 ms: 1.13x slower                                                      |
| nqueens                    | 77.7 ms                                                                | 88.6 ms: 1.14x slower                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 75.1 ms: 1.14x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 518 ms: 1.14x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 177 ms: 1.15x slower                                                      |
| pickle_dict                | 32.7 us                                                                | 37.7 us: 1.15x slower                                                     |
| unpickle                   | 14.6 us                                                                | 16.9 us: 1.16x slower                                                     |
| django_template            | 34.2 ms                                                                | 39.6 ms: 1.16x slower                                                     |
| thrift                     | 772 us                                                                 | 896 us: 1.16x slower                                                      |
| richards                   | 44.4 ms                                                                | 51.9 ms: 1.17x slower                                                     |
| raytrace                   | 250 ms                                                                 | 293 ms: 1.17x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.65 ms: 1.18x slower                                                     |
| richards_super             | 50.4 ms                                                                | 59.5 ms: 1.18x slower                                                     |
| generators                 | 28.5 ms                                                                | 33.7 ms: 1.18x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 348 us: 1.19x slower                                                      |
| pickle_list                | 4.81 us                                                                | 5.74 us: 1.19x slower                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 8.90 ms: 1.20x slower                                                     |
| xml_etree_process          | 59.2 ms                                                                | 71.6 ms: 1.21x slower                                                     |
| python_startup             | 11.0 ms                                                                | 13.3 ms: 1.21x slower                                                     |
| unpickle_list              | 4.60 us                                                                | 5.61 us: 1.22x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 124 ms: 1.23x slower                                                      |
| fannkuch                   | 376 ms                                                                 | 466 ms: 1.24x slower                                                      |
| regex_compile              | 131 ms                                                                 | 166 ms: 1.27x slower                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 87.8 ms: 1.29x slower                                                     |
| unpack_sequence            | 39.3 ns                                                                | 51.4 ns: 1.31x slower                                                     |
| nbody                      | 85.3 ms                                                                | 116 ms: 1.36x slower                                                      |
| mako                       | 11.2 ms                                                                | 15.5 ms: 1.38x slower                                                     |
| coverage                   | 82.5 ms                                                                | 118 ms: 1.44x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.41 ms: 1.52x slower                                                     |
| telco                      | 7.77 ms                                                                | 168 ms: 21.65x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.05x slower                                                              |

Benchmark hidden because not significant (1): async_tree_none_tg
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-NOGIL/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.041x slower

# HPT report

- Reliability score: 76.57% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.29x