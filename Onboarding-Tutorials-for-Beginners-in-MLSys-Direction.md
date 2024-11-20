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



Open-source repo: https://github.com/ServerlessLLM/ServerlessLLM

# Hands-on session
Only reading paper is not enough for understanding, therefore we provide some hands-on session, which compromises a few simple tasks to lead you onboard.

## Access GPU resources and try install vllm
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
You can check the user-name by typing `myproject`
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
CUDACXX=/app/apps/cuda/12.2.2/bin/nvcc CC=/opt/cray/pe/gcc/10.3.0/bin/gcc CXX=/opt/cray/pe/gcc/10.3.0/bin/g++ pip install -e .
```
Install vllm from source would take around 10 minutes.

9. Test LLM generation with vllm
Write the following python script:
```py
from vllm import LLM, SamplingParams
llm = LLM(model="facebook/opt-125m")
prompts = [
    "Welcome to LLM system research direction!",
]
sampling_params = SamplingParams(temperature=0, top_p=0.95)
outputs = llm.generate(prompts, sampling_params)
for output in outputs:
    prompt = output.prompt
    generated_text = output.outputs[0].text
    print(f"Prompt: {prompt!r}, Generated text: {generated_text!r}")
```
and executes it, see if the output is correct.

## Training tasks
Following are some take-home exercises you need to finish, from now on, there will be no step-by-step guidance.
1. Download LLMLoadgen

LLMLoadgen is the load generator we designed for LLM inference, it will send Http requests to API server with multiple formats that you can specify.

Download URL: https://github.com/vhive-serverless/LLMLoadgen/releases

It currently is still a private repo, so if you have no access, ask for permission to it.

After downloading the tarball, untar it, the binary is in `release/LLMLoadgen`

2. Starts an open-ai compatible server with vllm

In the previous steps, we have already run an one-time offline inference, which means, after one time of inference, the program exits. In real-life, inference is provided as a long-running service. 
Before starting the service, first use `ifconfig` to find out the current GPU node's ipaddress
In latest vllm version, it can be directly invoked from CLI, however, in our fork of vllm, you need to manually start it using:
```
python vllm/entrypoints/openai/api_server.py
```
You should see the API server is started and port is set to `8000`

3. Start LLMLoadgen
In the Login node:
```
cd LLMLoadgen/release
pip install -r requirements.txt
```
Then, start sending requests to API server using:
```
./LLMLoadgen -pattern azure-conv-100-10 -sim_dir ./plots -dataset azure -dst openai -ip <host_ip> -port 8000 -limit 100 -max_drift 100 -api_token token-abc123
```
This sends the first 100 requests in the trace to the API server

Based on the above guidance, finish the following task:
- Task A: Modify `vllm/entrypoints/openai/api_server.py` to collect the end-to-end latency of each request
- Task B: Use python note book(.ipynb) to plot the CDF plot for these 100 requests' e2e latency, mark the P99 Latency on the plot.
- Task C: Create a new branch named `handson_<yourname>` in `vllm`, push all modified contents to it, raise a PR in `vhive-serverless/vllm` repo and ask Ruiqi(github id: lrq619) for review.
- Bounus Points: Despite end-to-end latency, also collect each request's Time-to-first-token(TTFT) and Time-between-token(TBT), and also plot their CDF plots. 


