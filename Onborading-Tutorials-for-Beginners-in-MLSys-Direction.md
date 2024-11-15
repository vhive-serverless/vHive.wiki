Notice: This tutorial was last updated on Nov.15, 2024, by LaiRuiqi and is upon experiment.
# Introduction
This is the tutorial written for newcomers to Hyscale Lab who aim to study in MLSys direction; before you start reading this tutorial, please make sure you have read the general tutorial [vHive New Developer Crash Course](https://github.com/vhive-serverless/vHive/wiki/vHive-New-Developer-Crash-Course)

Although the vHive crash course has already offered most of the basic techniques we need to learn to work with each other, there are specific requirements for MLSys direction. In this tutorial, we will offer some hands-on training sessions together with paper reading.

# Paper Reading
Two most important papers to read:
* [paged-attention](https://arxiv.org/abs/2309.06180)

Open-source repo: https://github.com/vllm-project/vllm

vllm is the open-source inference engine developed by UC Berkeley. It offers high throughput LLM inference by multiple techniques, including paged-attention and flash-attention. Most of the latest inference work uses it as a baseline or inference backend.

* [ServerlessLLM](https://arxiv.org/abs/2401.14351)

ServerlessLLM is an open-source cluster-level inference system. It offers serverless LLM inference by optimizing the cold-start latency of loading the LLM model from CPU to GPU using a locality-aware loading technique. We're also the maintainers of this open-source community.



Open-source repo: https://github.com/vllm-project/vllm

# Hands-on session
Only reading paper is not enough for understanding, therefore we provide some hands-on session, which compromises a few simple tasks to lead you onboard.

## Access GPU resources
For this tutorial, we're going to use NSCC(National Super Computing Center) in Singapore, which offers free GPU resources to every university student at NTU.

1. Login the nscc webpage through: https://user.nscc.sg/saml/
2. After login, you will obtain your NSCC account in NSCC User Portal. You can set your password/ssh key pair to log in the head node of NSCC, following the user guide by NSCC 
![image](https://github.com/user-attachments/assets/c03b6a2f-1130-4007-bf76-55258e6c81df)
You can access the user guides from here: https://help.nscc.sg/aspire2a/user-guide/
3. After successfully login, you will see the following information:
![image](https://github.com/user-attachments/assets/0d620541-2a7f-4ae4-8be0-288ce8fdee6a)
This information aims to remind you about your past usage. Each person has around 1500 hours of GPU usage.
4. Configure your private key.
First, since port 22 is banned on NSCC, configure ssh to use 443 instead:
```
cat <<EOF >> ~/.ssh/config
Host github.com
  Hostname ssh.github.com
  Port 443
EOF
chmod 600 ~/.ssh/config
```
Then, configure your private key to access github, for example, `~/.ssh/id_rsa`
```
chmod 600 ~/.ssh/id_rsa
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```
Try ssh to github:
```
ssh git@github.com
```
The following texts indicates you have succeeded:
```
PTY allocation request failed on channel 0
Hi <github ID>! You've successfully authenticated, but GitHub does not provide shell access.
```
5. Install conda
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p $HOME/miniconda3
$HOME/miniconda3/bin/conda init
```
6. Clone vllm
For this tutorial, we're going to use our own fork of vllm in: https://github.com/vhive-serverless/vllm/tree/vanilla
This is our forked version of vllm, we keep the version fixed at `v0.5.0`
```
git clone -b vanilla git@github.com:vhive-serverless/vllm.git
```
7. Book a GPU from NSCC and launch interactive bash
From now on, we're going to book a real GPU from NSCC. 

On the login node, execute the following:
```
qsub -I -l select=1:ngpus=1 -l walltime=1:00:00 -P personal-<user-name> -q normal
```
After entering the node, check `nvidia-smi`, you should see the following:
![image](https://github.com/user-attachments/assets/cab5283e-36d7-4639-8016-33197aae9f88)
A A100-40GB GPU is already booked for you for an hour

8. Install vllm from source
create a new conda environment:
```
conda create -n vllm python=3.10
conda activate vllm
module load cuda/12.2.2
module load git
module load gcc/10.3.0
cd vllm/
CUDACXX=/app/apps/cuda/12.2.2/bin/nvcc CC=/opt/cray/pe/gcc/10.3.0/bin/gcc pip install -e .
```
Install vllm from source would take around 10 minutes.
However, I've met problem in this step:
```
/var/tmp/pbs.8711014.pbs101/pip-build-env-_dhp5lja/overlay/lib/python3.10/site-packages/torch/include/c10/util/C++17.h:13:2: error: #error "You're trying to build PyTorch with a too old version of GCC. We need GCC 9 or later."
```
It seems that we should use gcc later than 9, however, I've already loaded `gcc/10.3.0` and have set it in environment variable, I tried:
```
export CC=/opt/cray/pe/gcc/10.3.0/bin/gcc
```
also doesn't help

