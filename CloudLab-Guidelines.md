# CloudLab Guidelines

## CloudLab Profile
It is enough to use a base Ubuntu 18.04 profile. One such profile is [plamenpp/fccd](https://www.cloudlab.us/show-profile.php?uuid=77fc778c-cffc-11ea-9203-e4434b2381fc), which also allocates 200GB on ```/fccd```, which is helpful because CloudLab provides 16GB on ```/```.

## Nodes to Rent
SSD-equipped nodes are required for us because this is the target storage medium for our infrastructure. SSD nodes also enable faster setup/reboot. [Full list of CloudLab nodes](https://docs.cloudlab.us/hardware.html)

List of tested nodes: xl170 on Utah, rs440 on Mass, m400 on OneLab. All of these machines are SSD-equipped. The xl170 are normally less occupied than the other two.

## Stabilization and common problems
For the taps tests, it is required to increase the system's process identifier limit
```
sudo sysctl -w kernel.pid_max=4194303
sudo sysctl -w kernel.threads-max=999999999
```

There is a devmapper issue, which prevents disk space from being reclaimed if image snapshots are not cleaned up properly. This can happen during the development process when the orchestrator crashes. 

This is a problem when CloudLab gives 16GB and some of this is already occupied. While the space can be reclaimed on reboot, it is not productive to have to reboot all the time.

There is an easy, but short term workaround for this. Run tests only for the `helloworld` function in order to verify the main functionality of the orchestrator. Because the `helloworld` image is quite small, it is not necessary to reboot as often. You can do this by commenting out the other functions in `fccd-orchestrator_test.go` and `bench_test.go`. **Make sure you test all functions before merging!**

I am working on finding a way to change the directory where containerd stores images and image snapshots.