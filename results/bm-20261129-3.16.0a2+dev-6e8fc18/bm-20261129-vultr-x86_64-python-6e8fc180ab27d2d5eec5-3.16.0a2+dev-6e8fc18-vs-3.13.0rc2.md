# Results vs. 3.13.0rc2

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.070x faster
- HPT reliability: 99.99%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.25 sec: 1.17x faster                                                    |
| html5lib       | 68.6 ms                                                                | 56.5 ms: 1.21x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.14x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 227 ms: 1.65x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 331 ms: 1.39x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 654 ms: 1.35x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 505 ms: 1.32x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 688 ms: 1.31x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 276 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 520 ms: 1.22x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 339 ms: 1.21x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 444 ms: 1.13x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.46 sec: 1.04x faster                                                    |
| coroutines                 | 23.3 ms                                                                | 22.6 ms: 1.03x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.23x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 177 ms: 1.22x faster                                                      |
| float          | 76.7 ms                                                                | 70.1 ms: 1.09x faster                                                     |
| nbody          | 85.3 ms                                                                | 91.5 ms: 1.07x slower                                                     |
| Geometric mean | (ref)                                                                  | 1.08x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.55 ms: 1.26x faster                                                     |
| regex_v8       | 23.2 ms                                                                | 21.2 ms: 1.10x faster                                                     |
| regex_dna      | 189 ms                                                                 | 173 ms: 1.09x faster                                                      |
| regex_compile  | 131 ms                                                                 | 147 ms: 1.12x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.08x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.35 ms: 1.27x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.79 sec: 1.13x faster                                                    |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.6 ms: 1.05x faster                                                     |
| unpickle             | 14.6 us                                                                | 14.5 us: 1.01x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 210 us: 1.01x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 59.7 ms: 1.01x slower                                                     |
| pickle_dict          | 32.7 us                                                                | 33.6 us: 1.03x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 142 ms: 1.05x slower                                                      |
| pickle_pure_python   | 292 us                                                                 | 309 us: 1.06x slower                                                      |
| pickle               | 11.4 us                                                                | 12.1 us: 1.07x slower                                                     |
| pickle_list          | 4.81 us                                                                | 5.14 us: 1.07x slower                                                     |
| unpickle_list        | 4.60 us                                                                | 4.96 us: 1.08x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.01x faster                                                              |

Benchmark hidden because not significant (2): json_loads, xml_etree_generate

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.31 ms: 1.01x faster                                                     |
| python_startup         | 11.0 ms                                                                | 10.9 ms: 1.01x faster                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x faster                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.6 ms: 1.03x slower                                                     |
| django_template | 34.2 ms                                                                | 35.4 ms: 1.03x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.03x slower                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 106 ms: 2.98x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.12 sec: 2.08x faster                                                    |
| async_generators           | 375 ms                                                                 | 227 ms: 1.65x faster                                                      |
| deepcopy                   | 357 us                                                                 | 230 us: 1.56x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 105 us: 1.48x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 331 ms: 1.39x faster                                                      |
| go                         | 141 ms                                                                 | 102 ms: 1.38x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 27.7 us: 1.38x faster                                                     |
| async_tree_io              | 881 ms                                                                 | 654 ms: 1.35x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 505 ms: 1.32x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 688 ms: 1.31x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 276 ms: 1.28x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.35 ms: 1.27x faster                                                     |
| scimark_sor                | 134 ms                                                                 | 105 ms: 1.27x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.55 ms: 1.26x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.51 us: 1.24x faster                                                     |
| pidigits                   | 216 ms                                                                 | 177 ms: 1.22x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 520 ms: 1.22x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 56.5 ms: 1.21x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 339 ms: 1.21x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 277 ms: 1.20x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 91.1 ms: 1.18x faster                                                     |
| docutils                   | 2.63 sec                                                               | 2.25 sec: 1.17x faster                                                    |
| pyflate                    | 449 ms                                                                 | 385 ms: 1.17x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 64.2 ms: 1.16x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 304 ms: 1.14x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 444 ms: 1.13x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.79 sec: 1.13x faster                                                    |
| regex_v8                   | 23.2 ms                                                                | 21.2 ms: 1.10x faster                                                     |
| float                      | 76.7 ms                                                                | 70.1 ms: 1.09x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.09x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 173 ms: 1.09x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.37 ms: 1.09x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 4.11 sec: 1.09x faster                                                    |
| scimark_monte_carlo        | 65.8 ms                                                                | 61.6 ms: 1.07x faster                                                     |
| comprehensions             | 16.6 us                                                                | 15.7 us: 1.05x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.6 ms: 1.05x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.66 ms: 1.05x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.9 ms: 1.04x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.46 sec: 1.04x faster                                                    |
| sqlite_synth               | 2.25 us                                                                | 2.16 us: 1.04x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 108 ms: 1.04x faster                                                      |
| 2to3                       | 259 ms                                                                 | 251 ms: 1.03x faster                                                      |
| chaos                      | 56.3 ms                                                                | 54.4 ms: 1.03x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.71 us: 1.03x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 22.6 ms: 1.03x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 75.5 ms: 1.03x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 95.7 ns: 1.03x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 66.5 ms: 1.03x faster                                                     |
| richards                   | 44.4 ms                                                                | 43.7 ms: 1.02x faster                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.31 ms: 1.01x faster                                                     |
| logging_simple             | 6.14 us                                                                | 6.08 us: 1.01x faster                                                     |
| python_startup             | 11.0 ms                                                                | 10.9 ms: 1.01x faster                                                     |
| unpickle                   | 14.6 us                                                                | 14.5 us: 1.01x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 373 ms: 1.01x faster                                                      |
| meteor_contest             | 101 ms                                                                 | 101 ms: 1.01x faster                                                      |
| richards_super             | 50.4 ms                                                                | 50.2 ms: 1.00x faster                                                     |
| generators                 | 28.5 ms                                                                | 28.7 ms: 1.01x slower                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 723 ms: 1.01x slower                                                      |
| unpickle_pure_python       | 208 us                                                                 | 210 us: 1.01x slower                                                      |
| xml_etree_process          | 59.2 ms                                                                | 59.7 ms: 1.01x slower                                                     |
| json                       | 4.98 ms                                                                | 5.03 ms: 1.01x slower                                                     |
| raytrace                   | 250 ms                                                                 | 254 ms: 1.01x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.48 sec: 1.02x slower                                                    |
| unpack_sequence            | 39.3 ns                                                                | 40.0 ns: 1.02x slower                                                     |
| sympy_expand               | 454 ms                                                                 | 463 ms: 1.02x slower                                                      |
| coverage                   | 82.5 ms                                                                | 84.2 ms: 1.02x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.15 sec: 1.02x slower                                                    |
| pickle_dict                | 32.7 us                                                                | 33.6 us: 1.03x slower                                                     |
| thrift                     | 772 us                                                                 | 791 us: 1.03x slower                                                      |
| mako                       | 11.2 ms                                                                | 11.6 ms: 1.03x slower                                                     |
| django_template            | 34.2 ms                                                                | 35.4 ms: 1.03x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 3.45 ms: 1.04x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 142 ms: 1.05x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.25 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| pickle_pure_python         | 292 us                                                                 | 309 us: 1.06x slower                                                      |
| pickle                     | 11.4 us                                                                | 12.1 us: 1.07x slower                                                     |
| pickle_list                | 4.81 us                                                                | 5.14 us: 1.07x slower                                                     |
| nbody                      | 85.3 ms                                                                | 91.5 ms: 1.07x slower                                                     |
| unpickle_list              | 4.60 us                                                                | 4.96 us: 1.08x slower                                                     |
| regex_compile              | 131 ms                                                                 | 147 ms: 1.12x slower                                                      |
| bench_thread_pool          | 924 us                                                                 | 1.32 ms: 1.43x slower                                                     |
| telco                      | 7.77 ms                                                                | 155 ms: 19.96x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 225 ms: 20.47x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                              |

Benchmark hidden because not significant (5): json_loads, create_gc_cycles, xml_etree_generate, sympy_sum, sympy_str
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.070x faster

# HPT report

- Reliability score: 99.99% likely to be faster
- 90% likely to have a speedup of 1.03x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x