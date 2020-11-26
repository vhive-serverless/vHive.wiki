## Common problems
There is a devmapper issue, which prevents disk space from being reclaimed if image snapshots are not cleaned up properly. This can happen during the development process when the orchestrator crashes. 

This is a problem when CloudLab gives 16GB and some of this is already occupied. While the space can be reclaimed on reboot, it is not productive to have to reboot all the time.

There is an easy, but short term workaround for this. Run tests only for the `helloworld` function in order to verify the main functionality of the orchestrator. Because the `helloworld` image is quite small, it is not necessary to reboot as often. You can do this by commenting out the other functions in `fccd-orchestrator_test.go` and `bench_test.go`. **Make sure you test all functions before merging!**

I am working on finding a way to change the directory where containerd stores images and image snapshots.n