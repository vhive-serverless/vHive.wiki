# To be incorporated into the `docs` folder

This wiki page describes how to make changes to Knative Serving and use the changed version of Knative in vHive.

## Get Knative
1. Install the Knative [requirements](https://github.com/knative/serving/blob/master/DEVELOPMENT.md#install-requirements). `kubectl` is not required.
2. Install docker and use `docker login` to log in the account that the Knative images will be pushed to.
3. [Set up your environment](https://github.com/knative/serving/blob/master/DEVELOPMENT.md#set-up-your-environment)
4. [Check out your fork](https://github.com/knative/serving/blob/master/DEVELOPMENT.md#check-out-your-fork)
5. Make the required changes to Knative.
6. Run `./generate-yamls . new-yamls.txt`. This will build Knative and push the required images to the docker account provided.
8. The `new-yamls.txt` file will list the new Knative yaml files generated. Copy the yaml files into the vHive repository at `vhive/configs/knative_yamls`
8. Push the changes to Knative and vHive.
