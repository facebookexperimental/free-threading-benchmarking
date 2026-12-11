# Results vs. 3.13.0rc2

- fork: itamaro
- ref: tls_dialect_gnu2
- machine: linux-x86_64
- commit hash: 9e6622a
- commit date: 2026-12-10
- overall geometric mean: 1.071x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.02x faster
- Memory change: 1.14x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 251 ms: 1.03x faster                                                   |
| docutils       | 2.63 sec                                                               | 2.28 sec: 1.15x faster                                                 |
| html5lib       | 68.6 ms                                                                | 57.1 ms: 1.20x faster                                                  |
| Geometric mean | (ref)                                                                  | 1.13x faster                                                           |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                   |
| async_tree_memoization     | 459 ms                                                                 | 336 ms: 1.37x faster                                                   |
| async_tree_io              | 881 ms                                                                 | 660 ms: 1.34x faster                                                   |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 505 ms: 1.32x faster                                                   |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                   |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                   |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 510 ms: 1.24x faster                                                   |
| async_tree_memoization_tg  | 410 ms                                                                 | 339 ms: 1.21x faster                                                   |
| async_tree_none_tg         | 333 ms                                                                 | 278 ms: 1.20x faster                                                   |
| coroutines                 | 23.3 ms                                                                | 22.8 ms: 1.02x faster                                                  |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                   |
| Geometric mean             | (ref)                                                                  | 1.25x faster                                                           |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| pidigits       | 216 ms                                                                 | 161 ms: 1.34x faster                                                   |
| float          | 76.7 ms                                                                | 72.4 ms: 1.06x faster                                                  |
| nbody          | 85.3 ms                                                                | 88.7 ms: 1.04x slower                                                  |
| Geometric mean | (ref)                                                                  | 1.11x faster                                                           |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.57 ms: 1.25x faster                                                  |
| regex_dna      | 189 ms                                                                 | 171 ms: 1.11x faster                                                   |
| regex_v8       | 23.2 ms                                                                | 21.4 ms: 1.09x faster                                                  |
| regex_compile  | 131 ms                                                                 | 144 ms: 1.10x slower                                                   |
| Geometric mean | (ref)                                                                  | 1.08x faster                                                           |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 8.23 ms: 1.29x faster                                                  |
| tomli_loads          | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                 |
| xml_etree_iterparse  | 94.4 ms                                                                | 89.7 ms: 1.05x faster                                                  |
| json_loads           | 27.3 us                                                                | 26.5 us: 1.03x faster                                                  |
| xml_etree_generate   | 85.4 ms                                                                | 83.8 ms: 1.02x faster                                                  |
| unpickle_pure_python | 208 us                                                                 | 207 us: 1.01x faster                                                   |
| xml_etree_parse      | 136 ms                                                                 | 141 ms: 1.04x slower                                                   |
| pickle_pure_python   | 292 us                                                                 | 315 us: 1.08x slower                                                   |
| Geometric mean       | (ref)                                                                  | 1.04x faster                                                           |

Benchmark hidden because not significant (1): xml_etree_process

Benchmarks with tag 'startup':
==============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| python_startup | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                  |
| Geometric mean | (ref)                                                                  | 1.01x slower                                                           |

Benchmark hidden because not significant (1): python_startup_no_site

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|-----------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 11.0 ms: 1.02x faster                                                  |
| django_template | 34.2 ms                                                                | 34.8 ms: 1.02x slower                                                  |
| Geometric mean  | (ref)                                                                  | 1.00x faster                                                           |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a |
|----------------------------|:----------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 107 ms: 2.96x faster                                                   |
| mdp                        | 2.34 sec                                                               | 1.14 sec: 2.06x faster                                                 |
| async_generators           | 375 ms                                                                 | 226 ms: 1.66x faster                                                   |
| deepcopy                   | 357 us                                                                 | 229 us: 1.56x faster                                                   |
| typing_runtime_protocols   | 156 us                                                                 | 105 us: 1.48x faster                                                   |
| deepcopy_memo              | 38.1 us                                                                | 26.9 us: 1.41x faster                                                  |
| async_tree_memoization     | 459 ms                                                                 | 336 ms: 1.37x faster                                                   |
| pidigits                   | 216 ms                                                                 | 161 ms: 1.34x faster                                                   |
| go                         | 141 ms                                                                 | 105 ms: 1.34x faster                                                   |
| async_tree_io              | 881 ms                                                                 | 660 ms: 1.34x faster                                                   |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 505 ms: 1.32x faster                                                   |
| async_tree_io_tg           | 901 ms                                                                 | 691 ms: 1.30x faster                                                   |
| json_dumps                 | 10.6 ms                                                                | 8.23 ms: 1.29x faster                                                  |
| async_tree_none            | 353 ms                                                                 | 278 ms: 1.27x faster                                                   |
| regex_effbot               | 3.21 ms                                                                | 2.57 ms: 1.25x faster                                                  |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 510 ms: 1.24x faster                                                   |
| deepcopy_reduce            | 3.12 us                                                                | 2.53 us: 1.23x faster                                                  |
| scimark_sor                | 134 ms                                                                 | 109 ms: 1.23x faster                                                   |
| async_tree_memoization_tg  | 410 ms                                                                 | 339 ms: 1.21x faster                                                   |
| scimark_fft                | 348 ms                                                                 | 289 ms: 1.20x faster                                                   |
| html5lib                   | 68.6 ms                                                                | 57.1 ms: 1.20x faster                                                  |
| async_tree_none_tg         | 333 ms                                                                 | 278 ms: 1.20x faster                                                   |
| spectral_norm              | 108 ms                                                                 | 90.6 ms: 1.19x faster                                                  |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.08 ms: 1.16x faster                                                  |
| docutils                   | 2.63 sec                                                               | 2.28 sec: 1.15x faster                                                 |
| dulwich_log                | 74.5 ms                                                                | 65.3 ms: 1.14x faster                                                  |
| tomli_loads                | 2.01 sec                                                               | 1.78 sec: 1.13x faster                                                 |
| pyflate                    | 449 ms                                                                 | 402 ms: 1.12x faster                                                   |
| regex_dna                  | 189 ms                                                                 | 171 ms: 1.11x faster                                                   |
| bpe_tokeniser              | 4.46 sec                                                               | 4.05 sec: 1.10x faster                                                 |
| scimark_lu                 | 112 ms                                                                 | 103 ms: 1.09x faster                                                   |
| regex_v8                   | 23.2 ms                                                                | 21.4 ms: 1.09x faster                                                  |
| scimark_monte_carlo        | 65.8 ms                                                                | 60.6 ms: 1.09x faster                                                  |
| pathlib                    | 19.3 ms                                                                | 17.8 ms: 1.08x faster                                                  |
| float                      | 76.7 ms                                                                | 72.4 ms: 1.06x faster                                                  |
| xml_etree_iterparse        | 94.4 ms                                                                | 89.7 ms: 1.05x faster                                                  |
| comprehensions             | 16.6 us                                                                | 15.8 us: 1.05x faster                                                  |
| hexiom                     | 5.95 ms                                                                | 5.66 ms: 1.05x faster                                                  |
| logging_format             | 6.92 us                                                                | 6.59 us: 1.05x faster                                                  |
| sqlite_synth               | 2.25 us                                                                | 2.15 us: 1.05x faster                                                  |
| sympy_integrate            | 19.7 ms                                                                | 18.8 ms: 1.05x faster                                                  |
| pprint_safe_repr           | 719 ms                                                                 | 690 ms: 1.04x faster                                                   |
| 2to3                       | 259 ms                                                                 | 251 ms: 1.03x faster                                                   |
| pprint_pformat             | 1.46 sec                                                               | 1.41 sec: 1.03x faster                                                 |
| json_loads                 | 27.3 us                                                                | 26.5 us: 1.03x faster                                                  |
| nqueens                    | 77.7 ms                                                                | 75.9 ms: 1.02x faster                                                  |
| coroutines                 | 23.3 ms                                                                | 22.8 ms: 1.02x faster                                                  |
| logging_simple             | 6.14 us                                                                | 6.01 us: 1.02x faster                                                  |
| json                       | 4.98 ms                                                                | 4.88 ms: 1.02x faster                                                  |
| chaos                      | 56.3 ms                                                                | 55.1 ms: 1.02x faster                                                  |
| mako                       | 11.2 ms                                                                | 11.0 ms: 1.02x faster                                                  |
| logging_silent             | 98.2 ns                                                                | 96.3 ns: 1.02x faster                                                  |
| xml_etree_generate         | 85.4 ms                                                                | 83.8 ms: 1.02x faster                                                  |
| richards                   | 44.4 ms                                                                | 43.6 ms: 1.02x faster                                                  |
| crypto_pyaes               | 68.2 ms                                                                | 67.0 ms: 1.02x faster                                                  |
| sympy_str                  | 274 ms                                                                 | 271 ms: 1.01x faster                                                   |
| generators                 | 28.5 ms                                                                | 28.2 ms: 1.01x faster                                                  |
| fannkuch                   | 376 ms                                                                 | 373 ms: 1.01x faster                                                   |
| richards_super             | 50.4 ms                                                                | 50.0 ms: 1.01x faster                                                  |
| unpickle_pure_python       | 208 us                                                                 | 207 us: 1.01x faster                                                   |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                  |
| sympy_expand               | 454 ms                                                                 | 460 ms: 1.01x slower                                                   |
| raytrace                   | 250 ms                                                                 | 254 ms: 1.02x slower                                                   |
| django_template            | 34.2 ms                                                                | 34.8 ms: 1.02x slower                                                  |
| meteor_contest             | 101 ms                                                                 | 103 ms: 1.02x slower                                                   |
| coverage                   | 82.5 ms                                                                | 84.9 ms: 1.03x slower                                                  |
| thrift                     | 772 us                                                                 | 794 us: 1.03x slower                                                   |
| pycparser                  | 1.12 sec                                                               | 1.15 sec: 1.03x slower                                                 |
| xml_etree_parse            | 136 ms                                                                 | 141 ms: 1.04x slower                                                   |
| nbody                      | 85.3 ms                                                                | 88.7 ms: 1.04x slower                                                  |
| asyncio_websockets         | 517 ms                                                                 | 544 ms: 1.05x slower                                                   |
| deltablue                  | 3.10 ms                                                                | 3.29 ms: 1.06x slower                                                  |
| pickle_pure_python         | 292 us                                                                 | 315 us: 1.08x slower                                                   |
| regex_compile              | 131 ms                                                                 | 144 ms: 1.10x slower                                                   |
| gc_traversal               | 3.32 ms                                                                | 3.74 ms: 1.13x slower                                                  |
| create_gc_cycles           | 1.33 ms                                                                | 1.64 ms: 1.23x slower                                                  |
| bench_thread_pool          | 924 us                                                                 | 1.32 ms: 1.43x slower                                                  |
| telco                      | 7.77 ms                                                                | 156 ms: 20.07x slower                                                  |
| bench_mp_pool              | 11.0 ms                                                                | 271 ms: 24.60x slower                                                  |
| Geometric mean             | (ref)                                                                  | 1.02x faster                                                           |

Benchmark hidden because not significant (3): python_startup_no_site, xml_etree_process, sympy_sum
Ignored benchmarks (20) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, asyncio_tcp, asyncio_tcp_ssl, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, pickle, pickle_dict, pickle_list, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http, unpack_sequence, unpickle, unpickle_list
Ignored benchmarks (10) of results/bm-20261210-3.16.0a2+dev-9e6622a/bm-20261210-vultr-x86_64-itamaro-tls_dialect_gnu2-3.16.0a2+dev-9e6622a.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.071x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.04x
- 95% likely to have a speedup of 1.03x
- 99% likely to have a speedup of 1.02x

# Memory
- memory change: 1.14x