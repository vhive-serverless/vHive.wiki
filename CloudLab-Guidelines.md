# CloudLab Guidelines
This wiki page describes how to set up the vHive infrastructure on CloudLab. 

### CloudLab Profile
It is enough to use a base Ubuntu 18.04 image for each node and connect the nodes in a LAN. One profile which does this is [plamenpp/knative-fccd](https://www.cloudlab.us/show-profile.php?uuid=c8fb47db-2013-11eb-b7c5-e4434b2381fc). This profile also allocates 200GB on ```/fccd```, which is helpful because CloudLab provides 16GB on ```/```.

### Nodes to Rent
SSD-equipped nodes are required for us. [Full list of CloudLab nodes](https://docs.cloudlab.us/hardware.html)

List of tested nodes: xl170 on Utah, rs440 on Mass, m400 on OneLab. All of these machines are SSD-equipped. The xl170 are normally less occupied than the other two.

## Set up Knative cluster
1. Clone the vHive repository on each node
`git clone https://github.com/ease-lab/vhive-orchestrator.git`

Assuming you are at the root of the repository:

2. Run `./scripts/cloudlab/setup_node.sh` on each node. This script can print `Command failed` when creating the devmapper. This is fine.

3. On the master:

	3.1. Start containerd `sudo containerd`. It is recommended to do this in another terminal. This can show an error `failed to load cni during init`. We will initialize CNI later.

	3.2. Run `./scripts/cluster/create_multinode_cluster.sh`. This will ask you the following: `All nodes need to be joined in the cluster. Have you joined all nodes? (y/n)` Do not answer with "yes" yet. You will also see a line like the following: `kubeadm join IP:PORT --token <token> --discovery-token-ca-cert-hash <hash>`. You will use this command to join worker nodes to the cluster.

4. On each worker node:

	4.1. Run `./scripts/cluster/setup_worker_kubelet.sh`

	4.2. Start containerd `sudo containerd`. It is recommended to do this in another terminal. This can show an error `failed to load cni during init`. We will initialize CNI later.

	4.3. Start firecracker-containerd `sudo PATH=$PATH /usr/local/bin/firecracker-containerd --config /etc/firecracker-containerd/config.toml`

	4.4. Build and start the vHive host orchestrator `go build && sudo ./fccd-orchestrator`. **Note:** it is important to build the code before running tests.

	4.5. Run the join command from 3.2. with `sudo`.

5. Once all worker nodes are joined, go back to the master and answer with "y" to the prompt. The cluster is setting up now. 

6. Once the set up returns, run `watch kubectl get pods --all-namespaces` and wait until all pods show as "Running" or "Completed".

## Deploy functions
work in progress

# OUTDATED
## Common problems
There is a devmapper issue, which prevents disk space from being reclaimed if image snapshots are not cleaned up properly. This can happen during the development process when the orchestrator crashes. 

This is a problem when CloudLab gives 16GB and some of this is already occupied. While the space can be reclaimed on reboot, it is not productive to have to reboot all the time.

There is an easy, but short term workaround for this. Run tests only for the `helloworld` function in order to verify the main functionality of the orchestrator. Because the `helloworld` image is quite small, it is not necessary to reboot as often. You can do this by commenting out the other functions in `fccd-orchestrator_test.go` and `bench_test.go`. **Make sure you test all functions before merging!**

I am working on finding a way to change the directory where containerd stores images and image snapshots.n