# Results vs. 3.13.0rc2

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.068x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 253 ms: 1.02x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.27 sec: 1.16x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.2 ms: 1.20x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 338 ms: 1.36x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 661 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 515 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 276 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 522 ms: 1.21x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 279 ms: 1.19x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 344 ms: 1.19x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 450 ms: 1.12x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.48 sec: 1.03x faster                                                    |
| coroutines                 | 23.3 ms                                                                | 23.1 ms: 1.01x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.21x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 161 ms: 1.34x faster                                                      |
| float          | 76.7 ms                                                                | 70.6 ms: 1.09x faster                                                     |
| nbody          | 85.3 ms                                                                | 90.2 ms: 1.06x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.11x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.69 ms: 1.19x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 21.9 ms: 1.06x faster                                                     |
| regex_dna      | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.04x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.41 ms: 1.26x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.5 ms: 1.05x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 83.8 ms: 1.02x faster                                                     |
| xml_etree_process    | 59.2 ms                                                                | 58.6 ms: 1.01x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 206 us: 1.01x faster                                                      |
| unpickle             | 14.6 us                                                                | 14.5 us: 1.01x faster                                                     |
| json_loads           | 27.3 us                                                                | 27.9 us: 1.02x slower                                                     |
| pickle_dict          | 32.7 us                                                                | 34.4 us: 1.05x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| pickle               | 11.4 us                                                                | 12.1 us: 1.06x slower                                                     |
| unpickle_list        | 4.60 us                                                                | 4.91 us: 1.07x slower                                                     |
| pickle_pure_python   | 292 us                                                                 | 317 us: 1.09x slower                                                      |
| pickle_list          | 4.81 us                                                                | 5.45 us: 1.13x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.00x slower                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.43 ms: 1.00x slower                                                     |
| python_startup         | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako           | 11.2 ms                                                                | 11.3 ms: 1.01x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.01x slower                                                              |

Benchmark hidden because not significant (1): django_template

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 106 ms: 2.98x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.14 sec: 2.05x faster                                                    |
| async_generators           | 375 ms                                                                 | 223 ms: 1.68x faster                                                      |
| deepcopy                   | 357 us                                                                 | 231 us: 1.55x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 102 us: 1.53x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.2 us: 1.40x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 338 ms: 1.36x faster                                                      |
| go                         | 141 ms                                                                 | 104 ms: 1.35x faster                                                      |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.34x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 661 ms: 1.33x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 515 ms: 1.29x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 104 ms: 1.29x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 276 ms: 1.28x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.41 ms: 1.26x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.56 us: 1.22x faster                                                     |
| spectral_norm              | 108 ms                                                                 | 88.6 ms: 1.21x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 522 ms: 1.21x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 57.2 ms: 1.20x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 279 ms: 1.19x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.69 ms: 1.19x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 344 ms: 1.19x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 293 ms: 1.19x faster                                                      |
| pyflate                    | 449 ms                                                                 | 387 ms: 1.16x faster                                                      |
| docutils                   | 2.63 sec                                                               | 2.27 sec: 1.16x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 65.3 ms: 1.14x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| asyncio_tcp                | 502 ms                                                                 | 450 ms: 1.12x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.26 ms: 1.12x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.00 sec: 1.11x faster                                                    |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.10x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 103 ms: 1.09x faster                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 60.5 ms: 1.09x faster                                                     |
| float                      | 76.7 ms                                                                | 70.6 ms: 1.09x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.5 us: 1.07x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.58 ms: 1.07x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.9 ms: 1.06x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.5 ms: 1.05x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.57 us: 1.05x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 74.2 ms: 1.05x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.05x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.16 us: 1.04x faster                                                     |
| generators                 | 28.5 ms                                                                | 27.4 ms: 1.04x faster                                                     |
| logging_simple             | 6.14 us                                                                | 5.94 us: 1.03x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 183 ms: 1.03x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.48 sec: 1.03x faster                                                    |
| chaos                      | 56.3 ms                                                                | 54.9 ms: 1.02x faster                                                     |
| 2to3                       | 259 ms                                                                 | 253 ms: 1.02x faster                                                      |
| fannkuch                   | 376 ms                                                                 | 369 ms: 1.02x faster                                                      |
| xml_etree_generate         | 85.4 ms                                                                | 83.8 ms: 1.02x faster                                                     |
| richards                   | 44.4 ms                                                                | 43.8 ms: 1.01x faster                                                     |
| sympy_str                  | 274 ms                                                                 | 270 ms: 1.01x faster                                                      |
| logging_silent             | 98.2 ns                                                                | 97.0 ns: 1.01x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 58.6 ms: 1.01x faster                                                     |
| richards_super             | 50.4 ms                                                                | 49.9 ms: 1.01x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 67.5 ms: 1.01x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 23.1 ms: 1.01x faster                                                     |
| unpickle_pure_python       | 208 us                                                                 | 206 us: 1.01x faster                                                      |
| unpickle                   | 14.6 us                                                                | 14.5 us: 1.01x faster                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.43 ms: 1.00x slower                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.46 sec: 1.01x slower                                                    |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| mako                       | 11.2 ms                                                                | 11.3 ms: 1.01x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 459 ms: 1.01x slower                                                      |
| pycparser                  | 1.12 sec                                                               | 1.14 sec: 1.02x slower                                                    |
| raytrace                   | 250 ms                                                                 | 254 ms: 1.02x slower                                                      |
| json                       | 4.98 ms                                                                | 5.08 ms: 1.02x slower                                                     |
| json_loads                 | 27.3 us                                                                | 27.9 us: 1.02x slower                                                     |
| coverage                   | 82.5 ms                                                                | 84.7 ms: 1.03x slower                                                     |
| thrift                     | 772 us                                                                 | 793 us: 1.03x slower                                                      |
| pickle_dict                | 32.7 us                                                                | 34.4 us: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 143 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.27 ms: 1.06x slower                                                     |
| nbody                      | 85.3 ms                                                                | 90.2 ms: 1.06x slower                                                     |
| pickle                     | 11.4 us                                                                | 12.1 us: 1.06x slower                                                     |
| unpickle_list              | 4.60 us                                                                | 4.91 us: 1.07x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 317 us: 1.09x slower                                                      |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.09x slower                                                      |
| pickle_list                | 4.81 us                                                                | 5.45 us: 1.13x slower                                                     |
| unpack_sequence            | 39.3 ns                                                                | 45.3 ns: 1.15x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 3.89 ms: 1.17x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.65 ms: 1.24x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.33 ms: 1.44x slower                                                     |
| telco                      | 7.77 ms                                                                | 155 ms: 19.91x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 269 ms: 24.46x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (4): meteor_contest, pprint_safe_repr, django_template, sympy_sum
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.068x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x