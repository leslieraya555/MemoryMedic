# MemoryMedic AI 2.0 — Local Verification

**Date:** December 8, 2026
**Environment:** Ubuntu 26.04 LTS, Multipass
**Project:** MemoryMedic AI 2.0
**Status:** Successful local verification

## C++ Build and Test

Commands executed:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure
```

Results:
- CMake configuration completed successfully.
- All C++ build targets completed.
- MemoryAnalyzerTests passed.
- CTest: 1 test passed, 0 failed.
- No clock-skew warnings appeared in this run.

## Controlled Workload Verification

Command:

```bash
bash scripts/run_demo.sh 25 500 8
```

| Workload | Validated samples |
| --- | ---: |
| normal_workload | 50 |
| burst_workload | 50 |
| cache_growth | 50 |
| linear_leak | 50 |
| Total | 200 |

Output directory:

`data/demo_20261208_195403_lmWNlpgD/`

The demonstration validated telemetry CSVs for all
four existing synthetic workload programs.

## Interpretation

The results confirm that the local C++ software
builds, its registered test passes, and the
controlled workload collector produces valid
telemetry files in this environment.

They do not independently establish model
generalization, real-world leak-detection
accuracy, false-positive rates, detection
latency, or production readiness.

## Next Research Milestone

Complete the independent benchmark described in:

`docs/independent_benchmark_plan.md`

This will evaluate previously unseen workloads
and monitoring overhead separately from the
historical synthetic benchmark.
