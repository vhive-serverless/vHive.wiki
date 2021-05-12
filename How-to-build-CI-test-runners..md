Integ test runner:
```bash
git clone https://github.com/ease-lab/vhive
cd vhive
docker build -f ./scripts/github_runner/Dockerfile.github_runner ./ -t vhiveease/integ_test_runner:ubuntu18base
```
CRI test runner
```bash
git clone https://github.com/ease-lab/vhive
cd vhive
docker build -f ./scripts/github_runner/Dockerfile.github_runner_cri ./ -t vhiveease/cri_test_runner
```