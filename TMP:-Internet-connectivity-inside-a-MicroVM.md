# This is a temporary page, will be deleted

## How to enable internet access inside a VM
Assuming host interface `eno49` and the MicroVM's tap name is `5_tap`
```
sudo iptables -t nat -A POSTROUTING -o eno49 -j MASQUERADE
sudo iptables -A FORWARD -i 5_tap -o eno49 -j ACCEPT
sudo iptables -A FORWARD -o 5_tap -i eno49 -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

To list the relevant iptables rules:
```
sudo iptables-save | grep ELATED,ESTABLISHED && sudo iptables-save | grep 5_tap && sudo iptables-save | grep eno49
```

## Running a chain of 2 functions, one calling another

### Deploy functions

Deploy `producer.*` and `consumer.*` functions using the following YAML:
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  namespace: default
spec:
  template:
    spec:
      containers:
        - image: crccheck/hello-world:latest # Stub image. See https://github.com/ease-lab/vhive/issues/68
          ports:
            - name: h2c # For GRPC support
              containerPort: 50051
          env:
            - name: GUEST_PORT # Port on which the firecracker-containerd container is accepting requests
              value: "50051"
            - name: GUEST_IMAGE # Container image to use for firecracker-containerd container
              value: "vhiveease/vhive-bench:latest"
```

with the command:
```
kn service apply [producer|consumer] -f producer-consumer.yaml --concurrency-target 1 --scale 1
```

### Build a framework for latency analysis
```
git clone --single-branch --branch deployment https://github.com/ease-lab/vhive-bench.git
cd vhive-bench
sudo bash initialize_machine.sh
mkdir latency-samples
./main -o latency-samples -g endpoints -c experiments/tests/vhive/data-transfer.json
```
