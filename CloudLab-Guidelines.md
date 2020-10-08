# CloudLab Guidelines
This wiki page describes how to choose a CloudLab profile and machine for fccd-orchestrator. It also outlines a procedure to get the environment ready for fccd-orchestrator once the experiment is running.

## CloudLab Profile
It is enough to use a base Ubuntu 18.04 profile. One such profile is [plamenpp/fccd](https://www.cloudlab.us/show-profile.php?uuid=77fc778c-cffc-11ea-9203-e4434b2381fc), which also allocates 200GB on ```/fccd```, which is helpful because CloudLab provides 16GB on ```/```.

## Nodes to Rent
SSD-equipped nodes are required for us. [Full list of CloudLab nodes](https://docs.cloudlab.us/hardware.html)

List of tested nodes: xl170 on Utah, rs440 on Mass, m400 on OneLab. All of these machines are SSD-equipped. The xl170 are normally less occupied than the other two.

## Set up environment
### Prerequisites
1. Enter your public key in GitHub.
2. Configure your email and user for Git.
3. Clone the fccd-orchestrator repository.

### Setup
Assuming you are at the root of fccd-orchestrator and you are the root user.
1. `./scripts/setup.sh`
2. Start a new login shell
3. `./scripts/cloudlab/setup_containerd.sh`
4. `./scripts/create_devmapper.sh`

You can now start firecracker-containerd, clone the fccd-orchestrator repo, and start developing or testing. **IMPORTANT:** If at any point you need to restart the orchestrator or firecracker-containerd, you can use the `scripts/clean_fcctr.sh` script.

## Common problems
There is a devmapper issue, which prevents disk space from being reclaimed if image snapshots are not cleaned up properly. This can happen during the development process when the orchestrator crashes. 

This is a problem when CloudLab gives 16GB and some of this is already occupied. While the space can be reclaimed on reboot, it is not productive to have to reboot all the time.

There is an easy, but short term workaround for this. Run tests only for the `helloworld` function in order to verify the main functionality of the orchestrator. Because the `helloworld` image is quite small, it is not necessary to reboot as often. You can do this by commenting out the other functions in `fccd-orchestrator_test.go` and `bench_test.go`. **Make sure you test all functions before merging!**

I am working on finding a way to change the directory where containerd stores images and image snapshots.n