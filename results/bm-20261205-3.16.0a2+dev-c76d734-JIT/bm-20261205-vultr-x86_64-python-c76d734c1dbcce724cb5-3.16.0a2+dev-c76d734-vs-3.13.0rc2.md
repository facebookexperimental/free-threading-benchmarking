# Results vs. 3.13.0rc2

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.181x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.11x faster
- Memory change: 1.19x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.36 sec: 1.11x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.1 ms: 1.20x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 242 ms: 1.55x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 307 ms: 1.50x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 612 ms: 1.44x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 251 ms: 1.41x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 646 ms: 1.39x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 483 ms: 1.38x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 317 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 492 ms: 1.29x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 261 ms: 1.28x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 448 ms: 1.12x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.47 sec: 1.03x faster                                                    |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.02x faster                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.27x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 76.7 ms                                                                | 53.5 ms: 1.44x faster                                                     |
| nbody          | 85.3 ms                                                                | 61.6 ms: 1.39x faster                                                     |
| pidigits       | 216 ms                                                                 | 161 ms: 1.35x faster                                                      |
| Geometric mean | (ref)                                                                  | 1.39x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.43 ms: 1.32x faster                                                     |
| regex_dna      | 189 ms                                                                 | 161 ms: 1.17x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 20.7 ms: 1.12x faster                                                     |
| regex_compile  | 131 ms                                                                 | 140 ms: 1.06x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| tomli_loads          | 2.01 sec                                                               | 1.44 sec: 1.40x faster                                                    |
| json_dumps           | 10.6 ms                                                                | 7.99 ms: 1.33x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 169 us: 1.23x faster                                                      |
| xml_etree_process    | 59.2 ms                                                                | 54.0 ms: 1.10x faster                                                     |
| pickle_pure_python   | 292 us                                                                 | 270 us: 1.08x faster                                                      |
| xml_etree_iterparse  | 94.4 ms                                                                | 87.7 ms: 1.08x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 79.8 ms: 1.07x faster                                                     |
| json_loads           | 27.3 us                                                                | 26.8 us: 1.02x faster                                                     |
| unpickle             | 14.6 us                                                                | 14.7 us: 1.01x slower                                                     |
| pickle_dict          | 32.7 us                                                                | 33.4 us: 1.02x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| pickle               | 11.4 us                                                                | 12.4 us: 1.09x slower                                                     |
| unpickle_list        | 4.60 us                                                                | 5.22 us: 1.13x slower                                                     |
| pickle_list          | 4.81 us                                                                | 5.64 us: 1.17x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.05x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.52 ms: 1.01x slower                                                     |
| python_startup         | 11.0 ms                                                                | 11.3 ms: 1.02x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.02x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 9.77 ms: 1.15x faster                                                     |
| django_template | 34.2 ms                                                                | 31.0 ms: 1.10x faster                                                     |
| Geometric mean  | (ref)                                                                  | 1.13x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 106 ms: 3.00x faster                                                      |
| richards_super             | 50.4 ms                                                                | 20.4 ms: 2.47x faster                                                     |
| richards                   | 44.4 ms                                                                | 18.3 ms: 2.43x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.16 sec: 2.02x faster                                                    |
| scimark_sor                | 134 ms                                                                 | 76.9 ms: 1.74x faster                                                     |
| typing_runtime_protocols   | 156 us                                                                 | 93.1 us: 1.67x faster                                                     |
| deepcopy                   | 357 us                                                                 | 214 us: 1.67x faster                                                      |
| deepcopy_memo              | 38.1 us                                                                | 23.2 us: 1.64x faster                                                     |
| spectral_norm              | 108 ms                                                                 | 66.8 ms: 1.61x faster                                                     |
| async_generators           | 375 ms                                                                 | 242 ms: 1.55x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 307 ms: 1.50x faster                                                      |
| scimark_lu                 | 112 ms                                                                 | 75.9 ms: 1.48x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 236 ms: 1.47x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 612 ms: 1.44x faster                                                      |
| float                      | 76.7 ms                                                                | 53.5 ms: 1.44x faster                                                     |
| go                         | 141 ms                                                                 | 99.0 ms: 1.42x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 251 ms: 1.41x faster                                                      |
| tomli_loads                | 2.01 sec                                                               | 1.44 sec: 1.40x faster                                                    |
| async_tree_io_tg           | 901 ms                                                                 | 646 ms: 1.39x faster                                                      |
| nbody                      | 85.3 ms                                                                | 61.6 ms: 1.39x faster                                                     |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 483 ms: 1.38x faster                                                      |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.35x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 7.99 ms: 1.33x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 2.43 ms: 1.32x faster                                                     |
| deepcopy_reduce            | 3.12 us                                                                | 2.38 us: 1.31x faster                                                     |
| scimark_monte_carlo        | 65.8 ms                                                                | 50.8 ms: 1.30x faster                                                     |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 3.67 ms: 1.30x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 317 ms: 1.30x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 492 ms: 1.29x faster                                                      |
| logging_silent             | 98.2 ns                                                                | 76.3 ns: 1.29x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 261 ms: 1.28x faster                                                      |
| pyflate                    | 449 ms                                                                 | 355 ms: 1.26x faster                                                      |
| unpickle_pure_python       | 208 us                                                                 | 169 us: 1.23x faster                                                      |
| comprehensions             | 16.6 us                                                                | 13.7 us: 1.21x faster                                                     |
| html5lib                   | 68.6 ms                                                                | 57.1 ms: 1.20x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 599 ms: 1.20x faster                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.21 sec: 1.20x faster                                                    |
| bpe_tokeniser              | 4.46 sec                                                               | 3.75 sec: 1.19x faster                                                    |
| nqueens                    | 77.7 ms                                                                | 65.9 ms: 1.18x faster                                                     |
| chaos                      | 56.3 ms                                                                | 47.7 ms: 1.18x faster                                                     |
| deltablue                  | 3.10 ms                                                                | 2.63 ms: 1.18x faster                                                     |
| logging_format             | 6.92 us                                                                | 5.90 us: 1.17x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 161 ms: 1.17x faster                                                      |
| mako                       | 11.2 ms                                                                | 9.77 ms: 1.15x faster                                                     |
| logging_simple             | 6.14 us                                                                | 5.37 us: 1.14x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 331 ms: 1.14x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 448 ms: 1.12x faster                                                      |
| regex_v8                   | 23.2 ms                                                                | 20.7 ms: 1.12x faster                                                     |
| docutils                   | 2.63 sec                                                               | 2.36 sec: 1.11x faster                                                    |
| dulwich_log                | 74.5 ms                                                                | 67.1 ms: 1.11x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.4 ms: 1.11x faster                                                     |
| django_template            | 34.2 ms                                                                | 31.0 ms: 1.10x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 54.0 ms: 1.10x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.06 us: 1.09x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 62.7 ms: 1.09x faster                                                     |
| pickle_pure_python         | 292 us                                                                 | 270 us: 1.08x faster                                                      |
| xml_etree_iterparse        | 94.4 ms                                                                | 87.7 ms: 1.08x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 79.8 ms: 1.07x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.68 ms: 1.05x faster                                                     |
| meteor_contest             | 101 ms                                                                 | 96.9 ms: 1.05x faster                                                     |
| 2to3                       | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| json                       | 4.98 ms                                                                | 4.80 ms: 1.04x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.47 sec: 1.03x faster                                                    |
| sympy_integrate            | 19.7 ms                                                                | 19.2 ms: 1.03x faster                                                     |
| sympy_expand               | 454 ms                                                                 | 445 ms: 1.02x faster                                                      |
| json_loads                 | 27.3 us                                                                | 26.8 us: 1.02x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 23.0 ms: 1.02x faster                                                     |
| raytrace                   | 250 ms                                                                 | 247 ms: 1.01x faster                                                      |
| unpickle                   | 14.6 us                                                                | 14.7 us: 1.01x slower                                                     |
| pycparser                  | 1.12 sec                                                               | 1.13 sec: 1.01x slower                                                    |
| python_startup_no_site     | 7.41 ms                                                                | 7.52 ms: 1.01x slower                                                     |
| pickle_dict                | 32.7 us                                                                | 33.4 us: 1.02x slower                                                     |
| sympy_str                  | 274 ms                                                                 | 280 ms: 1.02x slower                                                      |
| python_startup             | 11.0 ms                                                                | 11.3 ms: 1.02x slower                                                     |
| coverage                   | 82.5 ms                                                                | 85.3 ms: 1.03x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 141 ms: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| sympy_sum                  | 154 ms                                                                 | 163 ms: 1.06x slower                                                      |
| regex_compile              | 131 ms                                                                 | 140 ms: 1.06x slower                                                      |
| generators                 | 28.5 ms                                                                | 30.6 ms: 1.07x slower                                                     |
| pickle                     | 11.4 us                                                                | 12.4 us: 1.09x slower                                                     |
| unpickle_list              | 4.60 us                                                                | 5.22 us: 1.13x slower                                                     |
| pickle_list                | 4.81 us                                                                | 5.64 us: 1.17x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.64 ms: 1.23x slower                                                     |
| gc_traversal               | 3.32 ms                                                                | 4.10 ms: 1.24x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.31 ms: 1.42x slower                                                     |
| unpack_sequence            | 39.3 ns                                                                | 65.0 ns: 1.65x slower                                                     |
| telco                      | 7.77 ms                                                                | 129 ms: 16.65x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 193 ms: 17.57x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.11x faster                                                              |

Benchmark hidden because not significant (1): thrift
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-JIT/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.181x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.15x
- 95% likely to have a speedup of 1.14x
- 99% likely to have a speedup of 1.11x

# Memory
- memory change: 1.19x