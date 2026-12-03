# SAT benchmark pilot baseline

## Run conditions

- Source revision: `5a1f948` (`Add SAT benchmark query metadata checks`)
- Environment: WSL2, Ubuntu 26.04, x86_64, Linux kernel `6.18.58.1-microsoft-standard-WSL2`
- Compiler: `g++ 15.2.0`
- Build: separate clean builds for `SAT_BACKEND=lingeling` and `SAT_BACKEND=cryptominisat`; Lingeling `sld` captured each workload
- Workloads: `c432_mux`, `c432_xor`, `c499_random`, `c880_mux` as listed in `source/src/SAT_BENCHMARK.md`
- Repetitions: three captures per workload; both replayers consumed each captured trace in the same pass
- Replay timeout: 600 seconds per trace and solver
- Reports: the 12 `*-pass[1-3].json` files in this directory

## Results

Times below are medians across three passes of summed per-query solve time for all trace contexts of that workload. Decisions are total decisions across those contexts in one pass; counts were stable across passes.

| Workload | Solved queries per pass | Lingeling median | CryptoMiniSat median | CryptoMiniSat / Lingeling | Lingeling decisions | CryptoMiniSat decisions |
|---|---:|---:|---:|---:|---:|---:|
| `c432_mux` | 24 | 40.860 ms | 89.160 ms | 2.18x | 5,126 | 3,243 |
| `c432_xor` | 27 | 114.186 ms | 226.369 ms | 1.98x | 18,177 | 8,861 |
| `c499_random` | 18 | 37.330 ms | 132.504 ms | 3.55x | 8,193 | 7,239 |
| `c880_mux` | 60 | 361.727 ms | 990.103 ms | 2.74x | 47,672 | 35,950 |

All 96 replay runs reported `ok`; paired solver replays had matching trace hashes and query outcomes. No query timed out or reported an incorrect result. The assumption and expected-result sequence was stable across passes. Each workload produced four solver contexts; one context had no queries.

The raw trace hashes differ between passes because each trace embeds its process ID and source-solver query timing/decision counters. Hashes therefore pair the two solvers within one pass; they are not a cross-pass workload identifier.

## Interpretation

Lingeling had lower median query time on all four pilot workloads. This is a narrow baseline, not enough evidence to change production selection: it covers four smoke-test cases and only the two adapters currently available. Per-query timing excludes workload capture, and the pilot does not measure switching/restarting solvers inside an attack.

The replay output included correctness, per-query runtime, and decision counts for both backends. No ticket is needed for those statistics. The pilot exposed the remaining coverage gap: no other proposed portfolio backend can yet be measured. [Issue #3](https://github.com/kebathoai/Modified_SAT_Attack_on_Logic_Locking/issues/3) scopes an audit and benchmark-only adapter for CaDiCaL, without changing production solver selection.
