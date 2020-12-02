## Prerequisites
1. Firecracker-containerd needs to be started on the machine.
2. After each experiment, run the cleanup script `./scripts/clean_fcctr.sh`

## Running the benchmark
A benchmark needs to be run for each workload.

To get the REAP breakdown:
```
go test -v -run TestBenchServe -args -iter <iterNum> -snapshotsTest -benchDirTest <resultDir> -metricsTest -upfTest -funcName <funcName>
```

To get the baseline snapshots breakdown:
```
go test -v -run TestBenchServe -args -iter <iterNum> -snapshotsTest -benchDirTest <resultDir> -metricsTest -funcName <funcName>
```

The tests will produce a directory as specified by the `resultDir` argument. The directory will contain a file with the latency breakdown for `iterNum` invocation of `funcName` as well as the average breakdown. The total column is a sum of all latency components and it is not the end-to-end invocation latency. The end to end invocation latency is equal to `AddInstance + FuncInvocation`.