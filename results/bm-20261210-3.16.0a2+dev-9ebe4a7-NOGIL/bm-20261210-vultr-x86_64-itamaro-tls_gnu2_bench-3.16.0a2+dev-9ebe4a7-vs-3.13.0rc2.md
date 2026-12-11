# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_gnu2_bench
- machine: linux-x86_64
- commit hash: 9ebe4a7
- commit date: 2026-12-10
- overall geometric mean: 1.075x slower
- HPT reliability: 97.29%
- HPT 99th percentile: 1.00x slower
- Memory change: 1.30x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 297 ms: 1.14x slower                                                 |
| docutils       | 2.63 sec                                                               | 2.85 sec: 1.08x slower                                               |
| html5lib       | 68.6 ms                                                                | 65.1 ms: 1.05x faster                                                |
| Geometric mean | (ref)                                                                  | 1.06x slower                                                         |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| async_tree_io_tg           | 901 ms                                                                 | 711 ms: 1.27x faster                                                 |
| async_generators           | 375 ms                                                                 | 308 ms: 1.22x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 737 ms: 1.20x faster                                                 |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 585 ms: 1.14x faster                                                 |
| async_tree_memoization     | 459 ms                                                                 | 419 ms: 1.10x faster                                                 |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 580 ms: 1.09x faster                                                 |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                 |
| async_tree_none            | 353 ms                                                                 | 344 ms: 1.03x faster                                                 |
| async_tree_none_tg         | 333 ms                                                                 | 341 ms: 1.02x slower                                                 |
| coroutines                 | 23.3 ms                                                                | 27.5 ms: 1.18x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.07x faster                                                         |

Benchmark hidden because not significant (1): async_tree_memoization_tg

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 161 ms: 1.35x faster                                                 |
| float          | 76.7 ms                                                                | 85.9 ms: 1.12x slower                                                |
| nbody          | 85.3 ms                                                                | 131 ms: 1.54x slower                                                 |
| Geometric mean | (ref)                                                                  | 1.09x slower                                                         |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| regex_v8       | 23.2 ms                                                                | 20.0 ms: 1.16x faster                                                |
| regex_effbot   | 3.21 ms                                                                | 2.86 ms: 1.12x faster                                                |
| regex_dna      | 189 ms                                                                 | 173 ms: 1.09x faster                                                 |
| regex_compile  | 131 ms                                                                 | 172 ms: 1.31x slower                                                 |
| Geometric mean | (ref)                                                                  | 1.02x faster                                                         |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 9.49 ms: 1.12x faster                                                |
| xml_etree_iterparse  | 94.4 ms                                                                | 99.5 ms: 1.05x slower                                                |
| xml_etree_parse      | 136 ms                                                                 | 146 ms: 1.08x slower                                                 |
| unpickle_pure_python | 208 us                                                                 | 235 us: 1.13x slower                                                 |
| json_loads           | 27.3 us                                                                | 31.3 us: 1.14x slower                                                |
| xml_etree_generate   | 85.4 ms                                                                | 101 ms: 1.19x slower                                                 |
| pickle_pure_python   | 292 us                                                                 | 359 us: 1.23x slower                                                 |
| xml_etree_process    | 59.2 ms                                                                | 75.0 ms: 1.27x slower                                                |
| Geometric mean       | (ref)                                                                  | 1.10x slower                                                         |

Benchmark hidden because not significant (1): tomli_loads

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 9.10 ms: 1.23x slower                                                |
| python_startup         | 11.0 ms                                                                | 13.6 ms: 1.23x slower                                                |
| Geometric mean         | (ref)                                                                  | 1.23x slower                                                         |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|-----------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| django_template | 34.2 ms                                                                | 42.2 ms: 1.23x slower                                                |
| mako            | 11.2 ms                                                                | 15.4 ms: 1.37x slower                                                |
| Geometric mean  | (ref)                                                                  | 1.30x slower                                                         |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7 |
|----------------------------|:----------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 117 ms: 2.71x faster                                                 |
| gc_traversal               | 3.32 ms                                                                | 1.82 ms: 1.82x faster                                                |
| mdp                        | 2.34 sec                                                               | 1.35 sec: 1.73x faster                                               |
| bench_mp_pool              | 11.0 ms                                                                | 6.63 ms: 1.66x faster                                                |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.35x faster                                                 |
| deepcopy                   | 357 us                                                                 | 279 us: 1.28x faster                                                 |
| async_tree_io_tg           | 901 ms                                                                 | 711 ms: 1.27x faster                                                 |
| async_generators           | 375 ms                                                                 | 308 ms: 1.22x faster                                                 |
| typing_runtime_protocols   | 156 us                                                                 | 130 us: 1.20x faster                                                 |
| async_tree_io              | 881 ms                                                                 | 737 ms: 1.20x faster                                                 |
| regex_v8                   | 23.2 ms                                                                | 20.0 ms: 1.16x faster                                                |
| go                         | 141 ms                                                                 | 122 ms: 1.15x faster                                                 |
| deepcopy_memo              | 38.1 us                                                                | 33.1 us: 1.15x faster                                                |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 585 ms: 1.14x faster                                                 |
| regex_effbot               | 3.21 ms                                                                | 2.86 ms: 1.12x faster                                                |
| json_dumps                 | 10.6 ms                                                                | 9.49 ms: 1.12x faster                                                |
| async_tree_memoization     | 459 ms                                                                 | 419 ms: 1.10x faster                                                 |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 580 ms: 1.09x faster                                                 |
| regex_dna                  | 189 ms                                                                 | 173 ms: 1.09x faster                                                 |
| scimark_sor                | 134 ms                                                                 | 124 ms: 1.08x faster                                                 |
| sqlite_synth               | 2.25 us                                                                | 2.12 us: 1.06x faster                                                |
| html5lib                   | 68.6 ms                                                                | 65.1 ms: 1.05x faster                                                |
| asyncio_websockets         | 517 ms                                                                 | 502 ms: 1.03x faster                                                 |
| pathlib                    | 19.3 ms                                                                | 18.7 ms: 1.03x faster                                                |
| async_tree_none            | 353 ms                                                                 | 344 ms: 1.03x faster                                                 |
| dulwich_log                | 74.5 ms                                                                | 72.9 ms: 1.02x faster                                                |
| bpe_tokeniser              | 4.46 sec                                                               | 4.38 sec: 1.02x faster                                               |
| deepcopy_reduce            | 3.12 us                                                                | 3.10 us: 1.01x faster                                                |
| pyflate                    | 449 ms                                                                 | 455 ms: 1.01x slower                                                 |
| spectral_norm              | 108 ms                                                                 | 110 ms: 1.02x slower                                                 |
| async_tree_none_tg         | 333 ms                                                                 | 341 ms: 1.02x slower                                                 |
| xml_etree_iterparse        | 94.4 ms                                                                | 99.5 ms: 1.05x slower                                                |
| scimark_lu                 | 112 ms                                                                 | 121 ms: 1.08x slower                                                 |
| xml_etree_parse            | 136 ms                                                                 | 146 ms: 1.08x slower                                                 |
| pycparser                  | 1.12 sec                                                               | 1.21 sec: 1.08x slower                                               |
| docutils                   | 2.63 sec                                                               | 2.85 sec: 1.08x slower                                               |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 5.18 ms: 1.09x slower                                                |
| pprint_safe_repr           | 719 ms                                                                 | 791 ms: 1.10x slower                                                 |
| comprehensions             | 16.6 us                                                                | 18.4 us: 1.11x slower                                                |
| hexiom                     | 5.95 ms                                                                | 6.65 ms: 1.12x slower                                                |
| float                      | 76.7 ms                                                                | 85.9 ms: 1.12x slower                                                |
| pprint_pformat             | 1.46 sec                                                               | 1.63 sec: 1.12x slower                                               |
| json                       | 4.98 ms                                                                | 5.59 ms: 1.12x slower                                                |
| sympy_integrate            | 19.7 ms                                                                | 22.2 ms: 1.12x slower                                                |
| logging_silent             | 98.2 ns                                                                | 111 ns: 1.13x slower                                                 |
| unpickle_pure_python       | 208 us                                                                 | 235 us: 1.13x slower                                                 |
| json_loads                 | 27.3 us                                                                | 31.3 us: 1.14x slower                                                |
| 2to3                       | 259 ms                                                                 | 297 ms: 1.14x slower                                                 |
| logging_format             | 6.92 us                                                                | 7.91 us: 1.14x slower                                                |
| nqueens                    | 77.7 ms                                                                | 90.2 ms: 1.16x slower                                                |
| logging_simple             | 6.14 us                                                                | 7.16 us: 1.17x slower                                                |
| chaos                      | 56.3 ms                                                                | 65.8 ms: 1.17x slower                                                |
| coroutines                 | 23.3 ms                                                                | 27.5 ms: 1.18x slower                                                |
| sympy_sum                  | 154 ms                                                                 | 183 ms: 1.18x slower                                                 |
| sympy_str                  | 274 ms                                                                 | 325 ms: 1.18x slower                                                 |
| xml_etree_generate         | 85.4 ms                                                                | 101 ms: 1.19x slower                                                 |
| richards                   | 44.4 ms                                                                | 53.5 ms: 1.21x slower                                                |
| scimark_monte_carlo        | 65.8 ms                                                                | 79.4 ms: 1.21x slower                                                |
| richards_super             | 50.4 ms                                                                | 61.1 ms: 1.21x slower                                                |
| sympy_expand               | 454 ms                                                                 | 550 ms: 1.21x slower                                                 |
| deltablue                  | 3.10 ms                                                                | 3.76 ms: 1.21x slower                                                |
| generators                 | 28.5 ms                                                                | 34.9 ms: 1.22x slower                                                |
| python_startup_no_site     | 7.41 ms                                                                | 9.10 ms: 1.23x slower                                                |
| pickle_pure_python         | 292 us                                                                 | 359 us: 1.23x slower                                                 |
| django_template            | 34.2 ms                                                                | 42.2 ms: 1.23x slower                                                |
| python_startup             | 11.0 ms                                                                | 13.6 ms: 1.23x slower                                                |
| meteor_contest             | 101 ms                                                                 | 126 ms: 1.24x slower                                                 |
| xml_etree_process          | 59.2 ms                                                                | 75.0 ms: 1.27x slower                                                |
| thrift                     | 772 us                                                                 | 980 us: 1.27x slower                                                 |
| raytrace                   | 250 ms                                                                 | 318 ms: 1.27x slower                                                 |
| regex_compile              | 131 ms                                                                 | 172 ms: 1.31x slower                                                 |
| fannkuch                   | 376 ms                                                                 | 495 ms: 1.32x slower                                                 |
| crypto_pyaes               | 68.2 ms                                                                | 91.1 ms: 1.34x slower                                                |
| mako                       | 11.2 ms                                                                | 15.4 ms: 1.37x slower                                                |
| coverage                   | 82.5 ms                                                                | 124 ms: 1.50x slower                                                 |
| bench_thread_pool          | 924 us                                                                 | 1.42 ms: 1.53x slower                                                |
| nbody                      | 85.3 ms                                                                | 131 ms: 1.54x slower                                                 |
| telco                      | 7.77 ms                                                                | 172 ms: 22.16x slower                                                |
| Geometric mean             | (ref)                                                                  | 1.08x slower                                                         |

Benchmark hidden because not significant (4): async_tree_memoization_tg, tomli_loads, scimark_fft, create_gc_cycles
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9ebe4a7-NOGIL/bm-20261210-vultr-x86_64-itamaro-tls_gnu2_bench-3.16.0a2+dev-9ebe4a7.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.075x slower

# HPT report

- Reliability score: 97.29% likely to be slow
- 90% likely to have a slowdown of 1.01x
- 95% likely to have a slowdown of 1.00x
- 99% likely to have a slowdown of 1.00x

# Memory
- memory change: 1.30x