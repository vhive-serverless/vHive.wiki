## Prerequisites
1. Firecracker-containerd needs to be started on the machine.
2. After each experiment, run the cleanup script `./scripts/clean_fcctr.sh`

## MinIO preparation
In order to run the s3 workloads, a MinIO server needs to be set up which hosts the input files to the workloads.

1. `./install_minio.sh`
2. In a new terminal, `./start_minio_server.sh`. This will show the IP and the port of the server, for example, as `http://128.110.154.189:9000`. This will be necessary later
3. `./create_minio_bucket.sh http://128.110.154.189:9000`. Replace with the IP and port of the created minio server.
4. `put_in_bucket.sh`

Now the input files exist in a MinIO bucket called myminio/mybucket. You can view them by doing `mc ls mymiyio/mybucket`. 

## Running the benchmark
A benchmark needs to be run for each workload.

To get the REAP breakdown:
```
go test -v -run TestBenchServe -args -iter <iterNum> -snapshotsTest -benchDirTest <resultDir> -metricsTest -upfTest -funcName <funcName> -minioAddress <minioIPandPort>
```

To get the baseline snapshots breakdown:
```
go test -v -run TestBenchServe -args -iter <iterNum> -snapshotsTest -benchDirTest <resultDir> -metricsTest -funcName <funcName> -minioAddress <minioIPandPort>
```

The tests will produce a directory as specified by the `resultDir` argument. The directory will contain a file with the latency breakdown for `iterNum` invocation of `funcName` as well as the average breakdown. The total column is a sum of all latency components and it is not the end-to-end invocation latency. The end to end invocation latency is equal to `AddInstance + FuncInvocation`.

**NOTE:** The input for workloads which take their input from a minio bucket is taken from the minio server at address specified by the `minioIPandPort` agrument. This is specified as `128.110.154.189:9000` i.e. without the protocol prefix `http://`.