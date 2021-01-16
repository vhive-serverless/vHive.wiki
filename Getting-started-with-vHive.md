# vHive Setup Guidelines
This wiki page describes how to set up vHive. These guidelines list the instructions for setting up a serverless cluster on CloudLab but can be readily applied to any setting with x86 machines, running Ubuntu 18.04 with root access, with hardware virtualization support.

### CloudLab Profile
It is recommended to use a base Ubuntu 18.04 image for each node and connect the nodes in a LAN. You can use our CloudLab profile that is called [plamenpp/knative-fccd](https://www.cloudlab.us/show-profile.php?uuid=c8fb47db-2013-11eb-b7c5-e4434b2381fc). This profile allocates 200GB on ```/fccd```, which is helpful because CloudLab provides 16GB on ```/```.

### Nodes to Rent
SSD-equipped nodes are highly recommended. We suggest renting nodes on Cloudlab as their service is available to researchers world-wide. Full list of CloudLab nodes can be found [here](https://docs.cloudlab.us/hardware.html)

List of tested nodes on CloudLab: xl170 on Utah, rs440 on Mass, m400 on OneLab. All of these machines are SSD-equipped. The xl170 are normally less occupied than the other two.

## Pre-requisites

1. Copy the ssh keys that you use to authenticate on GitHub to all the nodes and type `eval "$(ssh-agent -s)" && ssh-add` to allow ssh authentication in the background. 

2. Install the dependencies on all the nodes:
```
sudo apt install -y acl bc dmsetup gcc g++ make
```

3. Check that on the worker nodes all the Firecracker pre-requisites (e.g., KVM virtualization is enabled) are satisfied, by following this [guide](https://github.com/firecracker-microvm/firecracker/blob/master/docs/getting-started.md).



## Set up Knative cluster

### On each node

1. Clone the vHive repository
`git clone https://github.com/ease-lab/vhive.git`

Assuming you are at the root of the repository:

2. Run `./scripts/cloudlab/setup_node.sh`. This script can print `Command failed` when creating the devmapper. This can be safely ignored.


### On each worker node

1. Run `./scripts/cluster/setup_worker_kubelet.sh`

2. In a new terminal, start containerd `sudo containerd`. This can show an error `failed to load cni during init`. We will initialize CNI later.

3. In a new terminal, start firecracker-containerd `sudo PATH=$PATH /usr/local/bin/firecracker-containerd --config /etc/firecracker-containerd/config.toml`

4. Build and start the vHive host orchestrator `source /etc/profile && go build && sudo ./vhive`. **Note:** it is important to build the code before running tests.


### On the master, **once all workers are all set**

1. Start containerd `sudo containerd` in a new terminal. This can show an error `failed to load cni during init`. We will initialize CNI later.

2. Run `./scripts/cluster/create_multinode_cluster.sh`. This will ask you the following: `All nodes need to be joined in the cluster. Have you joined all nodes? (y/n)` Leave this hanging in the terminal as we will go back to this later. However, in the same terminal you will see a line like the following: `kubeadm join IP:PORT --token <token> --discovery-token-ca-cert-hash <hash>`. You need to use this command to add each of the worker nodes to the Kubernetes cluster in the next step below.

### On each worker node

Add all worker nodes to the Kubernetes cluster by typing the command **on each worker** given to you on the master node:
```
sudo kubeadm join <IP>:<PORT> --token <token> --discovery-token-ca-cert-hash <hash>
```

### On the master node

1. Once all worker nodes are joined, go back to the master and answer with "y" to the prompt. The cluster is setting up now. 

2. Once the last command returns, run `watch kubectl get pods --all-namespaces` and wait until all pods show as "Running" or "Completed".

Congrats, your KNative cluster is ready!


## Deploy functions
You can configure the types and the number of functions to deploy in `examples/deployer/functions.json`. Then, type on the master node:

```
go run examples/deployer/client.go
```

Note that there are runtime arguments that you can specify if necessary. The script writes the deployed functions' URLs in a file (`urls.txt` by default).

## Invoke functions
To invoke the functions by typing (on any node of the kubernetes cluster):

```
go run examples/invoker/client.go
```

Note that there are runtime arguments (e.g., RPS or requests-per-second target, experiment duration) that you can specify if necessary. After invoking the functions from the input file (urls.txt by default), the script writes the measured latencies to an output file (`lat.csv` by default) for further analysis.

## Delete deployed functions

Type on the master node:
```
kn service delete --all
```