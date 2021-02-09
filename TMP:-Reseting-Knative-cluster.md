## Temporary page that is going to become a part of a new setup cleaning script.

To clean up the resources
```
# delete all alive instances (queue proxies and other non-MicroVM containers)
kn service delete --all

sudo kubeadm reset --cri-socket /etc/firecracker-containerd/fccd-cri.sock -f
# Kill MicroVMs and clean up the resources
sudo pkill -INT vhive
sudo pkill -INT firec
sudo pkill -9 containerd
./scripts/create_devmapper.sh
sudo rm /etc/firecracker-containerd/fccd-cri.sock
rm ${HOME}/.kube/config

#optional (only if vhive does not gracefully exit)
ifconfig -a | grep _tap | cut -f1 -d":" | while read line ; do sudo ip link delete "$line" ; done
ifconfig -a | grep tap_ | cut -f1 -d":" | while read line ; do sudo ip link delete "$line" ; done
sudo ip link delete br0
sudo ip link delete br1
```

To create a clean Knative cluster:
```
sudo containerd
sudo /usr/local/bin/firecracker-containerd --config /etc/firecracker-containerd/config.toml
sudo ./vhive
./scripts/cluster/create_one_node_cluster.sh
```