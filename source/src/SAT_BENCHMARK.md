# SAT workload benchmark

The benchmark captures the incremental calls made during an SAT attack, then replays each solver context against separately built backends. Normal runs are unchanged unless `SAT_TRACE_DIR` is set; the driver sets it only for its capture run.

## Build

Build the dependencies listed in `../../COMPILING.md`, then build the tool and Lingeling replayer:

```sh
cd source/src
make SAT_BACKEND=lingeling sld sat-benchmark
```

The only replayers supported by this checkout are Lingeling and the existing optional CryptoMiniSat adapter. To build a CryptoMiniSat replayer, CryptoMiniSat must first be built as described in `COMPILING.md`:

```sh
make clean
make SAT_BACKEND=cryptominisat sat-benchmark
cp sat-benchmark sat-benchmark-cryptominisat
make clean
make SAT_BACKEND=lingeling sld sat-benchmark
```

Each backend build must use a clean object tree so the compile-time adapter matches the executable.

## Run

From `source/src`, capture and compare one real attack workload:

```sh
python3 sat_benchmark.py \
  --encrypted ../../benchmarks/rnd/c880_enc50.bench \
  --original ../../benchmarks/original/c880.bench \
  --solver lingeling=./sat-benchmark \
  --solver cryptominisat=./sat-benchmark-cryptominisat \
  --timeout 600 \
  --output sat-benchmark-results.json
```

`--timeout` is a wall-clock limit in seconds for the whole replay of one solver context. The JSON report contains per-query elapsed time, result, correctness, decision count, run time, timeouts, trace SHA-256, and backend identity. A timeout marks the query that was running and leaves later queries as `not_run`.

Each trace records variable creation, freeze operations, clause additions, and solve assumptions in order. The replayer uses one fresh incremental solver per trace and verifies every result against the capture. The benchmark does not change the solver used by production attack runs. Add further solver adapters only after their assumptions and incremental behavior are verified.

## Pilot baseline

Use this fixed pilot corpus, selected from the repository's existing short end-to-end workload. It covers small, medium, and larger circuits, plus mux, XOR, and random locking workloads:

| Case | Encrypted input | Original input | Workload class |
|---|---|---|---|
| `c432_mux` | `benchmarks/toc13mux/c432_enc25.bench` | `benchmarks/original/c432.bench` | small, mux |
| `c432_xor` | `benchmarks/toc13xor/c432_enc50.bench` | `benchmarks/original/c432.bench` | small, XOR |
| `c499_random` | `benchmarks/rnd/c499_enc05.bench` | `benchmarks/original/c499.bench` | medium, random |
| `c880_mux` | `benchmarks/toc13mux/c880_enc50.bench` | `benchmarks/original/c880.bench` | larger, mux |

This is a pilot for checking the measurement path and comparing the currently supported Lingeling and CryptoMiniSat adapters. It is not a representative sample of every circuit family or a basis for changing production solver selection.

Build each replay executable from a clean object tree, then rebuild the attack capture executable with Lingeling. Keep the resulting two replayers and the Lingeling `sld` in the same build environment. From `source/src`, run three passes so timing noise is visible; both solver builds receive the same trace within each invocation:

```sh
mkdir -p ../../benchmarks/results/sat-baseline
for pass in 1 2 3; do
  for case in c432_mux c432_xor c499_random c880_mux; do
    case "$case" in
      c432_mux) encrypted=../../benchmarks/toc13mux/c432_enc25.bench; original=../../benchmarks/original/c432.bench ;;
      c432_xor) encrypted=../../benchmarks/toc13xor/c432_enc50.bench; original=../../benchmarks/original/c432.bench ;;
      c499_random) encrypted=../../benchmarks/rnd/c499_enc05.bench; original=../../benchmarks/original/c499.bench ;;
      c880_mux) encrypted=../../benchmarks/toc13mux/c880_enc50.bench; original=../../benchmarks/original/c880.bench ;;
    esac
    python3 sat_benchmark.py \
      --encrypted "$encrypted" --original "$original" \
      --solver lingeling=./sat-benchmark \
      --solver cryptominisat=./sat-benchmark-cryptominisat \
      --timeout 600 \
      --output "../../benchmarks/results/sat-baseline/${case}-pass${pass}.json"
  done
done
```

Compare per-query results, elapsed times, and decision counts across the three passes; retain timeout and error records rather than dropping them. Within each pass, compare solver runs only when their trace hashes match. Raw hashes are expected to differ across passes because the trace header contains a process ID and each query records source-solver elapsed time and decisions; use workload inputs and the recorded assumptions/results to check repeat consistency. Record the source revision, host/OS, compiler, build backend, and timeout alongside the JSON reports. Capture time is reported separately from replay time. Calculate PAR10 only after collecting all passes, treating timeout as ten times the 600-second limit; correctness failures are invalid measurements and must be investigated before ranking.

The pilot measurements and environment metadata are in [`../../benchmarks/results/sat-baseline/summary.md`](../../benchmarks/results/sat-baseline/summary.md); the raw JSON reports are saved beside it.
