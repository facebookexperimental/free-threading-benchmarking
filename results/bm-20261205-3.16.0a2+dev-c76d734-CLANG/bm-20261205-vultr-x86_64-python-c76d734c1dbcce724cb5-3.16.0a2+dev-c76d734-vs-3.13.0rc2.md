# Results vs. 3.13.0rc2

- fork: python
- ref: c76d734c1dbcce724cb5
- machine: linux-x86_64
- commit hash: c76d734
- commit date: 2026-12-05
- overall geometric mean: 1.095x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.05x faster
- Memory change: 1.18x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 248 ms: 1.05x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.21 sec: 1.19x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.14x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 221 ms: 1.70x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 322 ms: 1.43x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 485 ms: 1.37x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 642 ms: 1.37x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 678 ms: 1.33x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 270 ms: 1.31x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 493 ms: 1.29x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 332 ms: 1.23x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 272 ms: 1.22x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 438 ms: 1.15x faster                                                      |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.05x faster                                                    |
| coroutines                 | 23.3 ms                                                                | 24.4 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.24x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 168 ms: 1.29x faster                                                      |
| float          | 76.7 ms                                                                | 68.5 ms: 1.12x faster                                                     |
| nbody          | 85.3 ms                                                                | 80.6 ms: 1.06x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.15x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 21.5 ms: 1.08x faster                                                     |
| regex_effbot   | 3.21 ms                                                                | 3.15 ms: 1.02x faster                                                     |
| regex_dna      | 189 ms                                                                 | 187 ms: 1.01x faster                                                      |
| regex_compile  | 131 ms                                                                 | 143 ms: 1.09x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.01x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.07 ms: 1.32x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| unpickle_list        | 4.60 us                                                                | 4.18 us: 1.10x faster                                                     |
| xml_etree_process    | 59.2 ms                                                                | 55.4 ms: 1.07x faster                                                     |
| xml_etree_generate   | 85.4 ms                                                                | 81.0 ms: 1.05x faster                                                     |
| unpickle_pure_python | 208 us                                                                 | 203 us: 1.03x faster                                                      |
| json_loads           | 27.3 us                                                                | 26.8 us: 1.02x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 92.5 ms: 1.02x faster                                                     |
| pickle_dict          | 32.7 us                                                                | 32.3 us: 1.01x faster                                                     |
| unpickle             | 14.6 us                                                                | 14.4 us: 1.01x faster                                                     |
| pickle_pure_python   | 292 us                                                                 | 299 us: 1.03x slower                                                      |
| pickle_list          | 4.81 us                                                                | 5.20 us: 1.08x slower                                                     |
| pickle               | 11.4 us                                                                | 12.6 us: 1.11x slower                                                     |
| xml_etree_parse      | 136 ms                                                                 | 158 ms: 1.16x slower                                                      |
| Geometric mean       | (ref)                                                                  | 1.03x faster                                                              |

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.58 ms: 1.02x slower                                                     |
| python_startup         | 11.0 ms                                                                | 11.3 ms: 1.02x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.02x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 32.5 ms: 1.05x faster                                                     |
| mako            | 11.2 ms                                                                | 11.8 ms: 1.05x slower                                                     |
| Geometric mean  | (ref)                                                                  | 1.00x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 104 ms: 3.06x faster                                                      |
| mdp                        | 2.34 sec                                                               | 1.09 sec: 2.15x faster                                                    |
| async_generators           | 375 ms                                                                 | 221 ms: 1.70x faster                                                      |
| deepcopy                   | 357 us                                                                 | 211 us: 1.69x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 96.9 us: 1.61x faster                                                     |
| deepcopy_memo              | 38.1 us                                                                | 26.1 us: 1.46x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 322 ms: 1.43x faster                                                      |
| go                         | 141 ms                                                                 | 101 ms: 1.39x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 485 ms: 1.37x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 642 ms: 1.37x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.32 us: 1.34x faster                                                     |
| async_tree_io_tg           | 901 ms                                                                 | 678 ms: 1.33x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 8.07 ms: 1.32x faster                                                     |
| scimark_fft                | 348 ms                                                                 | 265 ms: 1.32x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 270 ms: 1.31x faster                                                      |
| scimark_sor                | 134 ms                                                                 | 103 ms: 1.29x faster                                                      |
| pidigits                   | 216 ms                                                                 | 168 ms: 1.29x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 493 ms: 1.29x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 84.7 ms: 1.27x faster                                                     |
| async_tree_memoization_tg  | 410 ms                                                                 | 332 ms: 1.23x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 3.86 ms: 1.23x faster                                                     |
| async_tree_none_tg         | 333 ms                                                                 | 272 ms: 1.22x faster                                                      |
| pyflate                    | 449 ms                                                                 | 371 ms: 1.21x faster                                                      |
| html5lib                   | 68.6 ms                                                                | 57.4 ms: 1.20x faster                                                     |
| docutils                   | 2.63 sec                                                               | 2.21 sec: 1.19x faster                                                    |
| richards                   | 44.4 ms                                                                | 38.4 ms: 1.15x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.86 sec: 1.15x faster                                                    |
| scimark_monte_carlo        | 65.8 ms                                                                | 57.1 ms: 1.15x faster                                                     |
| comprehensions             | 16.6 us                                                                | 14.4 us: 1.15x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 85.5 ns: 1.15x faster                                                     |
| asyncio_tcp                | 502 ms                                                                 | 438 ms: 1.15x faster                                                      |
| dulwich_log                | 74.5 ms                                                                | 65.1 ms: 1.14x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 99.1 ms: 1.13x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                    |
| richards_super             | 50.4 ms                                                                | 44.8 ms: 1.12x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.1 ms: 1.12x faster                                                     |
| float                      | 76.7 ms                                                                | 68.5 ms: 1.12x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 69.5 ms: 1.12x faster                                                     |
| logging_format             | 6.92 us                                                                | 6.24 us: 1.11x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.41 ms: 1.10x faster                                                     |
| unpickle_list              | 4.60 us                                                                | 4.18 us: 1.10x faster                                                     |
| logging_simple             | 6.14 us                                                                | 5.59 us: 1.10x faster                                                     |
| chaos                      | 56.3 ms                                                                | 51.5 ms: 1.09x faster                                                     |
| sympy_integrate            | 19.7 ms                                                                | 18.2 ms: 1.08x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 21.5 ms: 1.08x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 55.4 ms: 1.07x faster                                                     |
| deltablue                  | 3.10 ms                                                                | 2.91 ms: 1.07x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 353 ms: 1.07x faster                                                      |
| pycparser                  | 1.12 sec                                                               | 1.05 sec: 1.07x faster                                                    |
| nbody                      | 85.3 ms                                                                | 80.6 ms: 1.06x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 81.0 ms: 1.05x faster                                                     |
| django_template            | 34.2 ms                                                                | 32.5 ms: 1.05x faster                                                     |
| sqlite_synth               | 2.25 us                                                                | 2.14 us: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.05x faster                                                    |
| 2to3                       | 259 ms                                                                 | 248 ms: 1.05x faster                                                      |
| sympy_str                  | 274 ms                                                                 | 264 ms: 1.04x faster                                                      |
| thrift                     | 772 us                                                                 | 746 us: 1.03x faster                                                      |
| sympy_sum                  | 154 ms                                                                 | 150 ms: 1.03x faster                                                      |
| crypto_pyaes               | 68.2 ms                                                                | 66.3 ms: 1.03x faster                                                     |
| unpickle_pure_python       | 208 us                                                                 | 203 us: 1.03x faster                                                      |
| json_loads                 | 27.3 us                                                                | 26.8 us: 1.02x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 92.5 ms: 1.02x faster                                                     |
| regex_effbot               | 3.21 ms                                                                | 3.15 ms: 1.02x faster                                                     |
| pickle_dict                | 32.7 us                                                                | 32.3 us: 1.01x faster                                                     |
| unpickle                   | 14.6 us                                                                | 14.4 us: 1.01x faster                                                     |
| raytrace                   | 250 ms                                                                 | 247 ms: 1.01x faster                                                      |
| coverage                   | 82.5 ms                                                                | 81.7 ms: 1.01x faster                                                     |
| sympy_expand               | 454 ms                                                                 | 450 ms: 1.01x faster                                                      |
| regex_dna                  | 189 ms                                                                 | 187 ms: 1.01x faster                                                      |
| meteor_contest             | 101 ms                                                                 | 102 ms: 1.01x slower                                                      |
| pprint_safe_repr           | 719 ms                                                                 | 728 ms: 1.01x slower                                                      |
| pprint_pformat             | 1.46 sec                                                               | 1.48 sec: 1.02x slower                                                    |
| json                       | 4.98 ms                                                                | 5.07 ms: 1.02x slower                                                     |
| python_startup_no_site     | 7.41 ms                                                                | 7.58 ms: 1.02x slower                                                     |
| python_startup             | 11.0 ms                                                                | 11.3 ms: 1.02x slower                                                     |
| pickle_pure_python         | 292 us                                                                 | 299 us: 1.03x slower                                                      |
| coroutines                 | 23.3 ms                                                                | 24.4 ms: 1.05x slower                                                     |
| mako                       | 11.2 ms                                                                | 11.8 ms: 1.05x slower                                                     |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| generators                 | 28.5 ms                                                                | 30.6 ms: 1.07x slower                                                     |
| pickle_list                | 4.81 us                                                                | 5.20 us: 1.08x slower                                                     |
| regex_compile              | 131 ms                                                                 | 143 ms: 1.09x slower                                                      |
| unpack_sequence            | 39.3 ns                                                                | 42.9 ns: 1.09x slower                                                     |
| pickle                     | 11.4 us                                                                | 12.6 us: 1.11x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 158 ms: 1.16x slower                                                      |
| gc_traversal               | 3.32 ms                                                                | 4.09 ms: 1.23x slower                                                     |
| create_gc_cycles           | 1.33 ms                                                                | 1.76 ms: 1.32x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.28 ms: 1.39x slower                                                     |
| telco                      | 7.77 ms                                                                | 153 ms: 19.63x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 282 ms: 25.65x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.04x faster                                                              |
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261205-3.16.0a2+dev-c76d734-CLANG/bm-20261205-vultr-x86_64-python-c76d734c1dbcce724cb5-3.16.0a2+dev-c76d734.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.095x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.07x
- 95% likely to have a speedup of 1.06x
- 99% likely to have a speedup of 1.05x

# Memory
- memory change: 1.18x