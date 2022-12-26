* Access to our compute infra: create an account on [cloudlab.us](http://cloudlab.us/), request to join the ntu-serverless (NTU Singapore), RPerf (EASE lab@UoEdi) or faas-sched (EASL Lab@ETHZ) project there. You can rent xl170 and other low-end machines (because they are available more often) for your work.
* Read an overview [paper](https://cacm.acm.org/magazines/2021/5/252179-what-serverless-computing-is-and-should-become/fulltext) about serverless computing, its current state and limitations. Feel free to ask any question on these channels: 
  * #serverless-projects, for EASE Lab contributors only
  * #vhive-serverless-reserch on Firecracker Slack, for external contributors.

* You are going to use Docker extensively so you need to build solid Docker expertise before starting your projects. Read [Docker Overview](https://docs.docker.com/get-started/overview/), ask questions, and pass the [Get Started tutorial](https://docs.docker.com/get-started/) entirely. (would take ~1 day)
* Working with GitHub: [workflow with PRs](https://guides.github.com/introduction/flow/), [workflow with forks](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/working-with-forks) (note that you should use Rebase&Merge avoiding merge commits when working on a PR); a [complete guide](https://github.com/ease-lab/vhive/blob/main/docs/contributing_to_vhive.md) for contributors in detail: Git, GitHub, Golang modules.
* Once you get access to CloudLab (don’t try on a bare-metal machine such as your laptop!), try out vHive’s [quickstart guide](https://github.com/ease-lab/vhive/blob/main/docs/quickstart_guide.md). Please report anything inconsistent, unclear, confusing and suggest improvements. This would be of great help to the whole community (14+ universities, 5+ companies as of Sep 2021).
* In many cases, Golang will be one of your main languages in these projects. You need to read and solve all the exercises in the [Tour of Go tutorial](https://tour.golang.org/welcome/1). (would take ~2 days).
* an extra [tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) on Kubernetes
* Knative [get-started](https://knative.dev/docs/serving/getting-started-knative-app/) guide (don’t dig deeper than that for now, no exercises besides the vhive quickstart guide). try to understand the difference between a classic kubernetes deployment and Knative

## Lectures and Tutorials
* Dmitrii's lecture on public cloud in the OS course 2021, [Google slides](https://docs.google.com/presentation/d/1v1RGDKT85tpny4SwXxlWK-ZSrRqsiDJDFkzZo6DZMqc/edit?usp=sharing)
* Dmitrii's lecture on serverless computing at ASPLOS'22 tutorial, [YouTube](https://www.youtube.com/watch?v=GtNN5yXX-vg&list=PLVdxPJaekjWqBsEUwnrYRQCaMqvcDVsBE&index=1&t=1s)