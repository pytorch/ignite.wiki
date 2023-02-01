Google Summer of Code 2023 project ideas for PyTorch-Ignite

## What is GSoC

>  During Google Summer of Code, participating contributors are paired with mentors from open source organizations, gaining exposure to real-world software development techniques. Contributors will learn from experienced open source developers while writing code for real-world projects! A small stipend is provided as an incentive.

> Participating organizations use the program to identify and bring in new, excited developers. Many of those new developers will continue to contribute to their new communities and open source long after GSoC is over. 

- https://summerofcode.withgoogle.com/about


## Getting started

Thank you for your interest in applying for Google Summer of Code with PyTorch-Ignite ! We are definitely looking for new developers who will contribute and continue to contribute to their new communities and open source.

There are few basic requirements for new contributors. They have to accomplish the following steps:
- [x] read project's [contributing guide](https://github.com/pytorch/ignite/blob/master/CONTRIBUTING.md) and setup development environment
- [x] learn the [concepts of the project](https://pytorch-ignite.ai/concepts/)
- [x] run some of our [examples](https://github.com/pytorch/ignite/tree/master/examples) 

To be considered as a GSoC student, it is necessary to have **at least 3 accepted PRs** to the project. Please, see [_help wanted_ issues](https://github.com/pytorch/ignite/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). For specific questions and details please reach out to us on [Discord](https://pytorch-ignite.ai/chat), [#start-contributing channel](https://discord.com/channels/831462531327328276/844863443893878824)


# Projects

* [Examples and integrations](#examples-and-integrations-175-hours) (175 hours)
* [Code-generator templates](#code-generator-templates-175-hours) (175 hours)

---

## Examples and integrations (175 hours)

According to our [Roadmap](https://github.com/pytorch/ignite/wiki/Roadmap), we would like to provide more integrations with other tools to simplify Machine/Deep Learning end-to-end applications.

In this project we would like to provide more examples of PyTorch-Ignite using other tools bringing new features or insights, e.g. federated learning, interpretability, hyper-parameter tuning, etc.

- (medium) Code an example for federated learning with PySift or any other equivalent tool ([openfl](https://github.com/intel/openfl), ...). [#1378](https://github.com/pytorch/ignite/issues/1378)

- (medium) Code an example of hyper-parameters tuning using Ray tune, [#1735](https://github.com/pytorch/ignite/issues/1735)

- (medium) Code an example using ffcv : https://ffcv.io/

- (hard) Port Detectron2 training script and use ignite instead of custom trainer.

- (hard) Define a scope and code an example using [pytorch Distributed RPC framework](https://pytorch.org/tutorials/intermediate/rpc_tutorial.html).

We can discuss and add other integrations during the GSoC program if needed.

We may decide later about example format: a tutorial or plain script or a template to our [code-generator](https://code-generator.pytorch-ignite.ai/). Writing tutorials may be more time expensive but better for visibilty. Minimal requirement is a python script. Providing a code-generator template is desirable.


### Expected outcome

We would expect at least 4 medium items (hard item == 2 medium) from the above list to be done for this project. In addition, it would be nice to have a short blog post communicating about the work done.


### Required skills

- [x] Intermediate level for Python and Git
- [x] Intermediate knowledge of PyTorch
- [x] Beginner knowledge of PyTorch-Ignite codebase

### Preferred skills and mindset

- [x] Fluent with Python
- [x] Already trained neural networks with PyTorch
- [x] Willing to maintain AI-related open-source project
- [x] Curiosity and motivation to learn new technical things

### Complexity rating

4 / 5 or medium

### Expected project size 

175 hours

### Potential mentors:

* Victor [vfdev-5](https://github.com/vfdev-5)




---

## Code-generator templates (175 hours)

We are providing to PyTorch-Ignite's community a [code-generator tool](https://code-generator.pytorch-ignite.ai/), a web application built with Vue.js 3 to quickly produce quick-start python code for common training tasks in deep learning. Code is using PyTorch framework and PyTorch-Ignite library and it can be configured in the UI.

This tools can be helpful to start working on a task without rewriting everything from scratch: Kaggle competition, client prototype project, etc. 

The idea is to provide more valuable templates: object detection, RL, knowledge distillation, active learning, few-shot learning, unsupervised learning, diffusion etc

In addition to that we need to improve the current state of the templates, the application and the [its code](https://github.com/pytorch-ignite/code-generator).

We are thinking of the following work plan:

- (easy) Review all existing templates and improve their readmes and the learning curve

- (medium) Add a reinforcement learning template based on [pytorch-ignite's example](https://github.com/pytorch/ignite/tree/master/examples/reinforcement_learning)

- (medium) Add an object detection template

- (hard) Add a template on one of the following topics: knowledge distillation, active learning, few-shot learning, unsupervised learning, diffusion


### Expected outcome

We would expect all easy and at least 3 medium items (hard item == 2 medium) from the above list to be done for this project. In addition, it would be nice to have a short blog post communicating about the work done.


### Required skills

- [x] Intermediate level for Python and Git
- [x] Basic understanding how to write Javascript code
- [x] Intermediate knowledge of PyTorch
- [x] Beginner knowledge of PyTorch-Ignite codebase

### Preferred skills and mindset

- [x] Fluent with Python
- [x] Already trained neural networks with PyTorch
- [x] Willing to maintain AI-related open-source project
- [x] Curiosity and motivation to learn new technical things

### Complexity rating

4 / 5 or medium

### Expected project size 

175 hours

### Potential mentors:

* Victor [vfdev-5](https://github.com/vfdev-5)
