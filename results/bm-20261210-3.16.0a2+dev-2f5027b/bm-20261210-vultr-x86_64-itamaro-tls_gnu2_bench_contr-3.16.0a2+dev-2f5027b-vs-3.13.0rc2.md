# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench_contr
- machine: linux-x86_64
- commit hash: 2f5027b
- commit date: 2026-12-10
- overall geometric mean: 1.009x slower
- HPT reliability: 60.89%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 267 ms: 1.03x slower                                                       |
| docutils       | 2.63 sec                                                               | 2.42 sec: 1.08x faster                                                     |
| html5lib       | 68.6 ms                                                                | 59.3 ms: 1.16x faster                                                      |
| Geometric mean | (ref)                                                                  | 1.07x faster                                                               |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 273 ms: 1.37x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 364 ms: 1.26x faster                                                       |
| async_tree_io              | 881 ms                                                                 | 712 ms: 1.24x faster                                                       |
| async_tree_io_tg           | 901 ms                                                                 | 735 ms: 1.23x faster                                                       |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 544 ms: 1.23x faster                                                       |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 548 ms: 1.16x faster                                                       |
| async_tree_none            | 353 ms                                                                 | 305 ms: 1.16x faster                                                       |
| async_tree_memoization_tg  | 410 ms                                                                 | 368 ms: 1.12x faster                                                       |
| async_tree_none_tg         | 333 ms                                                                 | 302 ms: 1.10x faster                                                       |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                       |
| coroutines                 | 23.3 ms                                                                | 26.1 ms: 1.12x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.15x faster                                                               |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 176 ms: 1.23x faster                                                       |
| float          | 76.7 ms                                                                | 78.2 ms: 1.02x slower                                                      |
| nbody          | 85.3 ms                                                                | 109 ms: 1.27x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.02x slower                                                               |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.71 ms: 1.18x faster                                                      |
| regex_dna      | 189 ms                                                                 | 180 ms: 1.05x faster                                                       |
| regex_v8       | 23.2 ms                                                                | 22.4 ms: 1.04x faster                                                      |
| regex_compile  | 131 ms                                                                 | 156 ms: 1.18x slower                                                       |
| Geometric mean | (ref)                                                                  | 1.02x faster                                                               |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.72 ms: 1.22x faster                                                      |
| tomli_loads          | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 215 us: 1.03x slower                                                       |
| xml_etree_iterparse  | 94.4 ms                                                                | 98.4 ms: 1.04x slower                                                      |
| json_loads           | 27.3 us                                                                | 29.3 us: 1.07x slower                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 92.3 ms: 1.08x slower                                                      |
| xml_etree_process    | 59.2 ms                                                                | 65.6 ms: 1.11x slower                                                      |
| xml_etree_parse      | 136 ms                                                                 | 152 ms: 1.12x slower                                                       |
| pickle_pure_python   | 292 us                                                                 | 328 us: 1.13x slower                                                       |
| Geometric mean       | (ref)                                                                  | 1.04x slower                                                               |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.71 ms: 1.04x slower                                                      |
| python_startup         | 11.0 ms                                                                | 11.6 ms: 1.05x slower                                                      |
| Geometric mean         | (ref)                                                                  | 1.04x slower                                                               |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.4 ms: 1.01x slower                                                      |
| django_template | 34.2 ms                                                                | 38.8 ms: 1.13x slower                                                      |
| Geometric mean  | (ref)                                                                  | 1.07x slower                                                               |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 114 ms: 2.79x faster                                                       |
| mdp                        | 2.34 sec                                                               | 1.27 sec: 1.84x faster                                                     |
| async_generators           | 375 ms                                                                 | 273 ms: 1.37x faster                                                       |
| deepcopy                   | 357 us                                                                 | 261 us: 1.37x faster                                                       |
| deepcopy_memo              | 38.1 us                                                                | 28.6 us: 1.33x faster                                                      |
| go                         | 141 ms                                                                 | 107 ms: 1.31x faster                                                       |
| typing_runtime_protocols   | 156 us                                                                 | 119 us: 1.30x faster                                                       |
| async_tree_memoization     | 459 ms                                                                 | 364 ms: 1.26x faster                                                       |
| async_tree_io              | 881 ms                                                                 | 712 ms: 1.24x faster                                                       |
| pidigits                   | 216 ms                                                                 | 176 ms: 1.23x faster                                                       |
| async_tree_io_tg           | 901 ms                                                                 | 735 ms: 1.23x faster                                                       |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 544 ms: 1.23x faster                                                       |
| json_dumps                 | 10.6 ms                                                                | 8.72 ms: 1.22x faster                                                      |
| regex_effbot               | 3.21 ms                                                                | 2.71 ms: 1.18x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 548 ms: 1.16x faster                                                       |
| async_tree_none            | 353 ms                                                                 | 305 ms: 1.16x faster                                                       |
| html5lib                   | 68.6 ms                                                                | 59.3 ms: 1.16x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 119 ms: 1.12x faster                                                       |
| async_tree_memoization_tg  | 410 ms                                                                 | 368 ms: 1.12x faster                                                       |
| dulwich_log                | 74.5 ms                                                                | 67.4 ms: 1.10x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 302 ms: 1.10x faster                                                       |
| pyflate                    | 449 ms                                                                 | 409 ms: 1.10x faster                                                       |
| docutils                   | 2.63 sec                                                               | 2.42 sec: 1.08x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.91 us: 1.07x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 180 ms: 1.05x faster                                                       |
| scimark_fft                | 348 ms                                                                 | 334 ms: 1.04x faster                                                       |
| tomli_loads                | 2.01 sec                                                               | 1.94 sec: 1.04x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 22.4 ms: 1.04x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 105 ms: 1.03x faster                                                       |
| pathlib                    | 19.3 ms                                                                | 18.8 ms: 1.02x faster                                                      |
| richards                   | 44.4 ms                                                                | 44.1 ms: 1.01x faster                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 66.1 ms: 1.00x slower                                                      |
| hexiom                     | 5.95 ms                                                                | 5.99 ms: 1.01x slower                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.80 ms: 1.01x slower                                                      |
| mako                       | 11.2 ms                                                                | 11.4 ms: 1.01x slower                                                      |
| generators                 | 28.5 ms                                                                | 28.9 ms: 1.01x slower                                                      |
| float                      | 76.7 ms                                                                | 78.2 ms: 1.02x slower                                                      |
| sympy_integrate            | 19.7 ms                                                                | 20.1 ms: 1.02x slower                                                      |
| logging_simple             | 6.14 us                                                                | 6.30 us: 1.02x slower                                                      |
| scimark_lu                 | 112 ms                                                                 | 116 ms: 1.03x slower                                                       |
| 2to3                       | 259 ms                                                                 | 267 ms: 1.03x slower                                                       |
| unpickle_pure_python       | 208 us                                                                 | 215 us: 1.03x slower                                                       |
| python_startup_no_site     | 7.41 ms                                                                | 7.71 ms: 1.04x slower                                                      |
| bpe_tokeniser              | 4.46 sec                                                               | 4.64 sec: 1.04x slower                                                     |
| logging_silent             | 98.2 ns                                                                | 102 ns: 1.04x slower                                                       |
| xml_etree_iterparse        | 94.4 ms                                                                | 98.4 ms: 1.04x slower                                                      |
| comprehensions             | 16.6 us                                                                | 17.3 us: 1.05x slower                                                      |
| python_startup             | 11.0 ms                                                                | 11.6 ms: 1.05x slower                                                      |
| pprint_safe_repr           | 719 ms                                                                 | 755 ms: 1.05x slower                                                       |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                       |
| pprint_pformat             | 1.46 sec                                                               | 1.53 sec: 1.05x slower                                                     |
| meteor_contest             | 101 ms                                                                 | 107 ms: 1.06x slower                                                       |
| json                       | 4.98 ms                                                                | 5.27 ms: 1.06x slower                                                      |
| json_loads                 | 27.3 us                                                                | 29.3 us: 1.07x slower                                                      |
| pycparser                  | 1.12 sec                                                               | 1.20 sec: 1.07x slower                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 92.3 ms: 1.08x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 167 ms: 1.08x slower                                                       |
| crypto_pyaes               | 68.2 ms                                                                | 73.9 ms: 1.08x slower                                                      |
| sympy_str                  | 274 ms                                                                 | 297 ms: 1.09x slower                                                       |
| chaos                      | 56.3 ms                                                                | 61.7 ms: 1.10x slower                                                      |
| sqlite_synth               | 2.25 us                                                                | 2.48 us: 1.10x slower                                                      |
| nqueens                    | 77.7 ms                                                                | 85.7 ms: 1.10x slower                                                      |
| xml_etree_process          | 59.2 ms                                                                | 65.6 ms: 1.11x slower                                                      |
| deltablue                  | 3.10 ms                                                                | 3.44 ms: 1.11x slower                                                      |
| xml_etree_parse            | 136 ms                                                                 | 152 ms: 1.12x slower                                                       |
| coroutines                 | 23.3 ms                                                                | 26.1 ms: 1.12x slower                                                      |
| raytrace                   | 250 ms                                                                 | 281 ms: 1.13x slower                                                       |
| pickle_pure_python         | 292 us                                                                 | 328 us: 1.13x slower                                                       |
| thrift                     | 772 us                                                                 | 869 us: 1.13x slower                                                       |
| sympy_expand               | 454 ms                                                                 | 511 ms: 1.13x slower                                                       |
| fannkuch                   | 376 ms                                                                 | 426 ms: 1.13x slower                                                       |
| django_template            | 34.2 ms                                                                | 38.8 ms: 1.13x slower                                                      |
| coverage                   | 82.5 ms                                                                | 93.7 ms: 1.14x slower                                                      |
| gc_traversal               | 3.32 ms                                                                | 3.83 ms: 1.16x slower                                                      |
| regex_compile              | 131 ms                                                                 | 156 ms: 1.18x slower                                                       |
| create_gc_cycles           | 1.33 ms                                                                | 1.62 ms: 1.22x slower                                                      |
| nbody                      | 85.3 ms                                                                | 109 ms: 1.27x slower                                                       |
| bench_thread_pool          | 924 us                                                                 | 1.39 ms: 1.50x slower                                                      |
| telco                      | 7.77 ms                                                                | 164 ms: 21.10x slower                                                      |
| bench_mp_pool              | 11.0 ms                                                                | 267 ms: 24.23x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.05x slower                                                               |

Benchmark hidden because not significant (2): richards_super, logging_format
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-2f5027b/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench_contr-3.16.0a2+dev-2f5027b.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.009x slower

# HPT report

- Reliability score: 60.89% likely to be slow
- 90% likely to have a slowdown of 1.00x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.14x