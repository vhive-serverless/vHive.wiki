## Getting access to the IT infrastructure

1. Access to the CloudLab compute infra: create an account on [cloudlab.us](http://cloudlab.us/), request to join the ntu-cloud (NTU Singapore), RPerf (EASE lab@UoEdi) or faas-sched (EASL Lab@ETHZ) project there. You can rent xl170 and other low-end machines (because they are available more often) for your work.
> [NTU ONLY] You may also get access to resources of the NTU SCSE cloud, depending on the project needs.

> NOTE: DO NOT USE vHIVE ON YOUR LOCAL LAPTOP/DESKTOP** to avoid configuration and incompatibility issues unless you know what you are doing.

2. Join the [vHive Slack](https://join.slack.com/t/vhivetutorials/shared_invite/zt-1fk4v71gn-nV5oev5sc9F4fePg3_OZMQ). Feel free to ask any question on these channels: 
- `#fyp-[stellar|vhive|edge]-projects`, for the NTU HyScale contributors only;
- `#general in the vHive Community Slack`, for external contributors.

***

## Going thru MIT's "The missing semester"

This [course](https://missing.csail.mit.edu/) will teach you all the necessary practical skills you need as a systems programmer. Most of its contents should be familiar but please brush up on everything.

## Learning about Serverless

3. Lectures and Tutorials
- Dmitrii's lecture on public cloud in the OS course 2021, [Google slides](https://docs.google.com/presentation/d/1v1RGDKT85tpny4SwXxlWK-ZSrRqsiDJDFkzZo6DZMqc/edit?usp=sharing)
- Dmitrii's lecture on serverless computing at ASPLOS'22 tutorial, [YouTube](https://www.youtube.com/watch?v=GtNN5yXX-vg&list=PLVdxPJaekjWqBsEUwnrYRQCaMqvcDVsBE&index=1&t=1s)

4. Read an overview [paper](https://cacm.acm.org/magazines/2021/5/252179-what-serverless-computing-is-and-should-become/fulltext) about serverless computing, its current state, and limitations. 

***

## Learning how to use relevant technologies

5. Read [Docker Overview](https://docs.docker.com/get-started/overview/) about using Docker containers, ask questions, and pass the [Get Started tutorial](https://docs.docker.com/get-started/) entirely. (would take ~1 day)

6. Read about working with GitHub: [workflow with PRs](https://guides.github.com/introduction/flow/), [workflow with forks](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/working-with-forks) (note that you should use Rebase&Merge avoiding merge commits when working on a PR); a [complete guide](https://github.com/ease-lab/vhive/blob/main/docs/contributing_to_vhive.md) for contributors in detail: Git, GitHub, Golang modules.

7. In most cases, Golang will be your main language in these projects. You must read and solve all the exercises in the [Tour of Go tutorial](https://tour.golang.org/welcome/1). (would take ~2 days).
8. an extra [tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) on Kubernetes

9. Knative [get-started](https://knative.dev/docs/serving/getting-started-knative-app/) guide (don’t dig deeper than that for now, no exercises besides the vHive quickstart guide). Try to understand the difference between a classic Kubernetes deployment and Knative, and between AWS Lambda and Knative.

***

## Trying Serverless with vHive

10. Once you get access to CloudLab or the CCDS cloud (don’t try vHive on your laptop, the installation may mess up your laptop settings!), try out vHive’s [quickstart guide](https://github.com/ease-lab/vhive/blob/main/docs/quickstart_guide.md). Please report anything inconsistent, unclear, or confusing and suggest improvements. This would greatly help the community (24+ universities, 6+ companies as of 2023).

11. You can use [k9s](https://github.com/derailed/k9s) to easily monitor and interact with Kubernetes.

