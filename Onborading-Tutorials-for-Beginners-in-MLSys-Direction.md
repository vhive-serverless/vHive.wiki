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
4. Clone vllm
For this tutorial, we're going to use our own fork of vllm in: https://github.com/vhive-serverless/vllm/tree/vanilla
This is our forked version of vllm, we keep the version fixed at `v0.5.0`

