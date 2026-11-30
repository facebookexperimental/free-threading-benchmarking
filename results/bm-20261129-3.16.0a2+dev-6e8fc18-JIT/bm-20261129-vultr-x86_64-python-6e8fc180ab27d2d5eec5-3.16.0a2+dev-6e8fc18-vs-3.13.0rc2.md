# Results vs. 3.13.0rc2

- fork: python
- ref: 6e8fc180ab27d2d5eec5
- machine: linux-x86_64
- commit hash: 6e8fc18
- commit date: 2026-11-29
- overall geometric mean: 1.176x faster
- HPT reliability: 100.00%
- HPT 99th percentile: 1.12x faster
- Memory change: 1.18x

Benchmarks with tag 'apps':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| 2to3           | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| docutils       | 2.63 sec                                                               | 2.33 sec: 1.13x faster                                                    |
| html5lib       | 68.6 ms                                                                | 57.8 ms: 1.19x faster                                                     |
| Geometric mean | (ref)                                                                  | 1.12x faster                                                              |

Benchmarks with tag 'asyncio':
==============================

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| async_generators           | 375 ms                                                                 | 239 ms: 1.57x faster                                                      |
| async_tree_memoization     | 459 ms                                                                 | 307 ms: 1.49x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 618 ms: 1.43x faster                                                      |
| async_tree_none            | 353 ms                                                                 | 253 ms: 1.40x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 647 ms: 1.39x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 488 ms: 1.37x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 319 ms: 1.29x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 260 ms: 1.28x faster                                                      |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 505 ms: 1.25x faster                                                      |
| asyncio_tcp                | 502 ms                                                                 | 436 ms: 1.15x faster                                                      |
| coroutines                 | 23.3 ms                                                                | 22.1 ms: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.05x faster                                                    |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| Geometric mean             | (ref)                                                                  | 1.27x faster                                                              |

Benchmarks with tag 'math':
===========================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| float          | 76.7 ms                                                                | 54.1 ms: 1.42x faster                                                     |
| nbody          | 85.3 ms                                                                | 60.5 ms: 1.41x faster                                                     |
| pidigits       | 216 ms                                                                 | 185 ms: 1.17x faster                                                      |
| Geometric mean | (ref)                                                                  | 1.33x faster                                                              |

Benchmarks with tag 'regex':
============================

| Benchmark      | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| regex_effbot   | 3.21 ms                                                                | 2.39 ms: 1.34x faster                                                     |
| regex_dna      | 189 ms                                                                 | 154 ms: 1.23x faster                                                      |
| regex_v8       | 23.2 ms                                                                | 19.8 ms: 1.17x faster                                                     |
| regex_compile  | 131 ms                                                                 | 141 ms: 1.08x slower                                                      |
| Geometric mean | (ref)                                                                  | 1.16x faster                                                              |

Benchmarks with tag 'serialize':
================================

| Benchmark            | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| json_dumps           | 10.6 ms                                                                | 7.84 ms: 1.36x faster                                                     |
| tomli_loads          | 2.01 sec                                                               | 1.49 sec: 1.35x faster                                                    |
| unpickle_pure_python | 208 us                                                                 | 171 us: 1.22x faster                                                      |
| xml_etree_process    | 59.2 ms                                                                | 54.6 ms: 1.08x faster                                                     |
| xml_etree_iterparse  | 94.4 ms                                                                | 87.0 ms: 1.08x faster                                                     |
| pickle_pure_python   | 292 us                                                                 | 270 us: 1.08x faster                                                      |
| xml_etree_generate   | 85.4 ms                                                                | 80.3 ms: 1.06x faster                                                     |
| json_loads           | 27.3 us                                                                | 27.0 us: 1.01x faster                                                     |
| xml_etree_parse      | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| unpickle_list        | 4.60 us                                                                | 4.90 us: 1.07x slower                                                     |
| pickle_dict          | 32.7 us                                                                | 35.1 us: 1.07x slower                                                     |
| pickle               | 11.4 us                                                                | 12.6 us: 1.11x slower                                                     |
| pickle_list          | 4.81 us                                                                | 5.79 us: 1.20x slower                                                     |
| Geometric mean       | (ref)                                                                  | 1.05x faster                                                              |

Benchmark hidden because not significant (1): unpickle

Benchmarks with tag 'startup':
==============================

| Benchmark              | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| python_startup_no_site | 7.41 ms                                                                | 7.44 ms: 1.00x slower                                                     |
| python_startup         | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| Geometric mean         | (ref)                                                                  | 1.01x slower                                                              |

Benchmarks with tag 'template':
===============================

| Benchmark       | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|-----------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| mako            | 11.2 ms                                                                | 9.81 ms: 1.14x faster                                                     |
| django_template | 34.2 ms                                                                | 31.8 ms: 1.08x faster                                                     |
| Geometric mean  | (ref)                                                                  | 1.11x faster                                                              |

All benchmarks:
===============

| Benchmark                  | bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5 | bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18 |
|----------------------------|:----------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| pylint                     | 317 ms                                                                 | 106 ms: 3.00x faster                                                      |
| richards_super             | 50.4 ms                                                                | 20.5 ms: 2.46x faster                                                     |
| richards                   | 44.4 ms                                                                | 18.5 ms: 2.40x faster                                                     |
| mdp                        | 2.34 sec                                                               | 1.16 sec: 2.02x faster                                                    |
| scimark_sor                | 134 ms                                                                 | 78.3 ms: 1.71x faster                                                     |
| deepcopy                   | 357 us                                                                 | 219 us: 1.64x faster                                                      |
| typing_runtime_protocols   | 156 us                                                                 | 95.5 us: 1.63x faster                                                     |
| deepcopy_memo              | 38.1 us                                                                | 23.6 us: 1.61x faster                                                     |
| async_generators           | 375 ms                                                                 | 239 ms: 1.57x faster                                                      |
| spectral_norm              | 108 ms                                                                 | 69.3 ms: 1.55x faster                                                     |
| async_tree_memoization     | 459 ms                                                                 | 307 ms: 1.49x faster                                                      |
| async_tree_io              | 881 ms                                                                 | 618 ms: 1.43x faster                                                      |
| go                         | 141 ms                                                                 | 98.9 ms: 1.42x faster                                                     |
| float                      | 76.7 ms                                                                | 54.1 ms: 1.42x faster                                                     |
| nbody                      | 85.3 ms                                                                | 60.5 ms: 1.41x faster                                                     |
| scimark_lu                 | 112 ms                                                                 | 79.8 ms: 1.41x faster                                                     |
| async_tree_none            | 353 ms                                                                 | 253 ms: 1.40x faster                                                      |
| async_tree_io_tg           | 901 ms                                                                 | 647 ms: 1.39x faster                                                      |
| scimark_fft                | 348 ms                                                                 | 255 ms: 1.37x faster                                                      |
| async_tree_cpu_io_mixed    | 666 ms                                                                 | 488 ms: 1.37x faster                                                      |
| json_dumps                 | 10.6 ms                                                                | 7.84 ms: 1.36x faster                                                     |
| tomli_loads                | 2.01 sec                                                               | 1.49 sec: 1.35x faster                                                    |
| regex_effbot               | 3.21 ms                                                                | 2.39 ms: 1.34x faster                                                     |
| pyflate                    | 449 ms                                                                 | 342 ms: 1.31x faster                                                      |
| async_tree_memoization_tg  | 410 ms                                                                 | 319 ms: 1.29x faster                                                      |
| async_tree_none_tg         | 333 ms                                                                 | 260 ms: 1.28x faster                                                      |
| deepcopy_reduce            | 3.12 us                                                                | 2.47 us: 1.26x faster                                                     |
| async_tree_cpu_io_mixed_tg | 634 ms                                                                 | 505 ms: 1.25x faster                                                      |
| scimark_monte_carlo        | 65.8 ms                                                                | 52.8 ms: 1.25x faster                                                     |
| logging_silent             | 98.2 ns                                                                | 79.3 ns: 1.24x faster                                                     |
| regex_dna                  | 189 ms                                                                 | 154 ms: 1.23x faster                                                      |
| unpickle_pure_python       | 208 us                                                                 | 171 us: 1.22x faster                                                      |
| comprehensions             | 16.6 us                                                                | 13.7 us: 1.21x faster                                                     |
| nqueens                    | 77.7 ms                                                                | 65.0 ms: 1.20x faster                                                     |
| html5lib                   | 68.6 ms                                                                | 57.8 ms: 1.19x faster                                                     |
| logging_format             | 6.92 us                                                                | 5.89 us: 1.18x faster                                                     |
| regex_v8                   | 23.2 ms                                                                | 19.8 ms: 1.17x faster                                                     |
| pidigits                   | 216 ms                                                                 | 185 ms: 1.17x faster                                                      |
| scimark_sparse_mat_mult    | 4.75 ms                                                                | 4.07 ms: 1.17x faster                                                     |
| pprint_safe_repr           | 719 ms                                                                 | 618 ms: 1.16x faster                                                      |
| chaos                      | 56.3 ms                                                                | 48.5 ms: 1.16x faster                                                     |
| bpe_tokeniser              | 4.46 sec                                                               | 3.85 sec: 1.16x faster                                                    |
| asyncio_tcp                | 502 ms                                                                 | 436 ms: 1.15x faster                                                      |
| logging_simple             | 6.14 us                                                                | 5.34 us: 1.15x faster                                                     |
| mako                       | 11.2 ms                                                                | 9.81 ms: 1.14x faster                                                     |
| fannkuch                   | 376 ms                                                                 | 330 ms: 1.14x faster                                                      |
| deltablue                  | 3.10 ms                                                                | 2.72 ms: 1.14x faster                                                     |
| pprint_pformat             | 1.46 sec                                                               | 1.29 sec: 1.13x faster                                                    |
| docutils                   | 2.63 sec                                                               | 2.33 sec: 1.13x faster                                                    |
| sqlite_synth               | 2.25 us                                                                | 2.03 us: 1.11x faster                                                     |
| dulwich_log                | 74.5 ms                                                                | 67.5 ms: 1.10x faster                                                     |
| pathlib                    | 19.3 ms                                                                | 17.6 ms: 1.10x faster                                                     |
| crypto_pyaes               | 68.2 ms                                                                | 62.7 ms: 1.09x faster                                                     |
| xml_etree_process          | 59.2 ms                                                                | 54.6 ms: 1.08x faster                                                     |
| xml_etree_iterparse        | 94.4 ms                                                                | 87.0 ms: 1.08x faster                                                     |
| pickle_pure_python         | 292 us                                                                 | 270 us: 1.08x faster                                                      |
| django_template            | 34.2 ms                                                                | 31.8 ms: 1.08x faster                                                     |
| xml_etree_generate         | 85.4 ms                                                                | 80.3 ms: 1.06x faster                                                     |
| coroutines                 | 23.3 ms                                                                | 22.1 ms: 1.05x faster                                                     |
| meteor_contest             | 101 ms                                                                 | 96.4 ms: 1.05x faster                                                     |
| hexiom                     | 5.95 ms                                                                | 5.66 ms: 1.05x faster                                                     |
| asyncio_tcp_ssl            | 1.51 sec                                                               | 1.45 sec: 1.05x faster                                                    |
| 2to3                       | 259 ms                                                                 | 249 ms: 1.04x faster                                                      |
| json                       | 4.98 ms                                                                | 4.88 ms: 1.02x faster                                                     |
| json_loads                 | 27.3 us                                                                | 27.0 us: 1.01x faster                                                     |
| raytrace                   | 250 ms                                                                 | 248 ms: 1.01x faster                                                      |
| python_startup_no_site     | 7.41 ms                                                                | 7.44 ms: 1.00x slower                                                     |
| python_startup             | 11.0 ms                                                                | 11.1 ms: 1.01x slower                                                     |
| generators                 | 28.5 ms                                                                | 28.8 ms: 1.01x slower                                                     |
| thrift                     | 772 us                                                                 | 780 us: 1.01x slower                                                      |
| sympy_expand               | 454 ms                                                                 | 460 ms: 1.01x slower                                                      |
| coverage                   | 82.5 ms                                                                | 84.7 ms: 1.03x slower                                                     |
| xml_etree_parse            | 136 ms                                                                 | 142 ms: 1.04x slower                                                      |
| asyncio_websockets         | 517 ms                                                                 | 543 ms: 1.05x slower                                                      |
| sympy_str                  | 274 ms                                                                 | 290 ms: 1.06x slower                                                      |
| unpickle_list              | 4.60 us                                                                | 4.90 us: 1.07x slower                                                     |
| sympy_sum                  | 154 ms                                                                 | 165 ms: 1.07x slower                                                      |
| pickle_dict                | 32.7 us                                                                | 35.1 us: 1.07x slower                                                     |
| regex_compile              | 131 ms                                                                 | 141 ms: 1.08x slower                                                      |
| gc_traversal               | 3.32 ms                                                                | 3.61 ms: 1.09x slower                                                     |
| pickle                     | 11.4 us                                                                | 12.6 us: 1.11x slower                                                     |
| pickle_list                | 4.81 us                                                                | 5.79 us: 1.20x slower                                                     |
| bench_thread_pool          | 924 us                                                                 | 1.30 ms: 1.41x slower                                                     |
| unpack_sequence            | 39.3 ns                                                                | 63.8 ns: 1.62x slower                                                     |
| bench_mp_pool              | 11.0 ms                                                                | 181 ms: 16.47x slower                                                     |
| telco                      | 7.77 ms                                                                | 132 ms: 17.04x slower                                                     |
| Geometric mean             | (ref)                                                                  | 1.11x faster                                                              |

Benchmark hidden because not significant (4): sympy_integrate, unpickle, create_gc_cycles, pycparser
Ignored benchmarks (12) of results/bm-20240920-3.13.0rc2-4981ec5/bm-20240920-vultr-x86_64-python-4981ec59ded050919eb2-3.13.0rc2-4981ec5.json: aiohttp, chameleon, dask, flaskblogging, genshi_text, genshi_xml, gunicorn, sqlglot_normalize, sqlglot_optimize, sqlglot_parse, sqlglot_transpile, tornado_http
Ignored benchmarks (10) of results/bm-20261129-3.16.0a2+dev-6e8fc18-JIT/bm-20261129-vultr-x86_64-python-6e8fc180ab27d2d5eec5-3.16.0a2+dev-6e8fc18.json: connected_components, k_core, many_optionals, shortest_path, sphinx, sqlglot_v2_normalize, sqlglot_v2_optimize, sqlglot_v2_parse, sqlglot_v2_transpile, subparsers

- Geometric mean (including insignificant results): 1.176x faster

# HPT report

- Reliability score: 100.00% likely to be faster
- 90% likely to have a speedup of 1.15x
- 95% likely to have a speedup of 1.13x
- 99% likely to have a speedup of 1.12x

# Memory
- memory change: 1.18x