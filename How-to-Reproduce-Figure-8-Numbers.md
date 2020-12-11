## Prerequisites
1. Firecracker-containerd needs to be started on the machine.
2. After each experiment, run the cleanup script `./scripts/clean_fcctr.sh`

## MinIO preparation
In order to run the s3 workloads, a MinIO server needs to be set up which hosts the input files to the workloads.

1. `./install_minio.sh`
2. In a new terminal, `./start_minio_server.sh`
3. `./create_minio_bucket.sh`
4. `put_in_bucket.sh`

Now the input files exist in a MinIO bucket.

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