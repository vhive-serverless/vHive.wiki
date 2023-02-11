**To be incorporated into the `docs` folder**

This wiki page describes how to make changes to Knative Serving and use the changed version of Knative in vHive.

## Get Knative
1. Install [Knative requirements](https://github.com/knative/serving/blob/main/DEVELOPMENT.md#install-requirements):
   1. Install [`ko`](https://github.com/google/ko):
      ```bash
      wget -qO- https://github.com/google/ko/releases/download/v0.8.3/ko_0.8.3_Linux_x86_64.tar.gz | sudo tar -C /usr/bin/ -xz ko
      sudo chmod +x /usr/bin/ko 
      ```
   2. Install `go` (1.14 or later); already installed on CloudLab.
   3. Install `git`; already installed on CloudLab.
4. Login to Docker Hub account that the Knative images will be pushed to.
   ```bash
   ko login index.docker.io -u <DOCKERHUB USERNAME> -p <DOCKERHUB PASSWORD>
   ```
5. [Set up your environment](https://github.com/knative/serving/blob/main/DEVELOPMENT.md#set-up-your-environment) for building:
   ```bash
   cat << EOF >> ~/.bashrc
   export GOROOT=$(go env GOROOT)
   export GOPATH="$HOME/go"
   export PATH="${PATH}:${GOPATH}/bin"
   export KO_DOCKER_REPO='docker.io/<DOCKERHUB USERNAME>'
   EOF
   ```
   - `<DOCKER HUB USERNAME>` must be the same username that you used to login in the previous step.
6. Git clone your fork.
   ```bash
   git clone https://github.com/ease-lab/serving
   cd serving
   ```
7. Add knative/serving as an upstream and pull the version branch.
   ```bash
   git remote add upstream https://github.com/knative/serving.git
   git pull upstream <FEATURE BRANCH>:<NEW LOCAL BRANCH>
   git checkout <NEW LOCAL BRANCH>
   ```
8. We maintain our serving branch as a pull request [here](https://github.com/ease-lab/serving/pull/10). Take this as reference and make changes accordingly.

9. Generate new Knative YAMLs (by building the relevant Docker images and uploading them to Docker Hub too):
   ```bash
   ./hack/generate-yamls.sh . new-yamls.txt
   ```
10. Copy the generated Knative YAMLs to a well-known location:
       ```bash
       mkdir -p ~/new-yamls
       cp $(cat new-yamls.txt) ~/new-yamls
       ```
11. Copy the generated Knative YAMLs to your local machine if you have used a remote server---**execute the following on your local machine**:
       ```bash
       # Say, you are at the root of ease-lab/vhive repository...
       rsync -zr <HOSTNAME>:new-yamls/ configs/knative_yamls/ --progress=info2
       ```
12. Update the `vhive/configs/knative_yamls` with newly generated yamls.
13. Commit and push/merge your changes to/at both repos!
