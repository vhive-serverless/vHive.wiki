To run your Knative functions without vHive:
```bash
git clone https://github.com/ease-lab/vhive
cd vhive
./scripts/cloudlab/setup_node.sh no-vhive
./scripts/cluster/create_one_node_cluster.sh no-vhive
# wait for the containers to boot up using 
watch kubectl get pods -A
# once all the containers are ready/complete, you may start Knative functions
kn service apply
```