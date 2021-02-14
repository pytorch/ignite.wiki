## Getting started

There few basic requirements for new contributors. They have to accomplish the following steps:
- [x] read project's [contributing guide](https://github.com/pytorch/ignite/blob/master/CONTRIBUTING.md) and setup development environment
- [x] learn the [concepts of the project](https://pytorch.org/ignite/concepts.html)
- [x] run some of our [examples](https://pytorch.org/ignite/examples.html) 

To be considered as a GSoC student, it is necessary to have **at least 3 accepted PRs** to the project. They can be something small like a doc fix or a simple bug fix. Please, see [_help wanted_ issues](https://github.com/pytorch/ignite/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).


# Projects

* [Improve Metrics module](#improve-metrics-module)
* [Development of a Higher-level API](#development-of-a-higher-level-api)

## Improve Metrics module

[Metrics module](https://pytorch.org/ignite/metrics.html) in PyTorch-Ignite proposes very unique features to evaluate a trained PyTorch model in an online manner and for any type of computation settings (single process or distributed configuration). Namely, the module provides essential metrics for classification/segmentation tasks and various regression metrics.

The plan for the improvements contains the following topics:
- All metrics should work in distributed configuration ([#1284](https://github.com/pytorch/ignite/issues/1284))
  - explore asymmetric distributed metrics computation. [PyTorch uneven distributed input support](https://pytorch.org/docs/stable/generated/torch.nn.parallel.DistributedDataParallel.html#torch.nn.parallel.DistributedDataParallel.join).
  - provide configurable distributed metrics reduce/gather methods ([#1242](https://github.com/pytorch/ignite/issues/1242))
- Metrics for object detection task: implement mean Average Precision metric
- Metrics for NLP: essential metrics for common tasks: ROUGE, BLEU, etc
- Metrics for GANs: FID, PPL, others (see [#998](https://github.com/pytorch/ignite/issues/998))
- Add minor improvements:
  - better support of sklearn metrics
  - classification metrics with micro/macro options

### Expected outcome

- Implemented new metrics for various tasks: mAP, ROUGE, FID
- All library's metrics work in distributed configuration
- Solved major metrics related issues: [#1284](https://github.com/pytorch/ignite/issues/1284), [#1283](https://github.com/pytorch/ignite/issues/1283), [#520](https://github.com/pytorch/ignite/issues/520), [#513](https://github.com/pytorch/ignite/issues/513)

### Preferred skills and mindset

- [x] Fluent with Python
- [x] Already trained neural networks with PyTorch
- [x] Willing to maintain AI-related open-source project
- [x] Curiosity and motivation to learn new technical things

### Complexity rating

4 / 5

### Potential mentors:

* Victor [vfdev-5](https://github.com/vfdev-5)
* Sylvain [sdesrozis](https://github.com/sdesrozis)

## Development of a Higher-level API

Library provides a very flexible way to construct a model's trainer, however this API can be optionally simplified further for a number of common tasks ([#912](https://github.com/pytorch/ignite/issues/912)). 

- Implement a Higher-level API
  - We can explore a solution with `Model.fit` API as [here](https://github.com/lRomul/argus) and others from [#912](https://github.com/pytorch/ignite/issues/912).
    - Nice to have: a short document presenting all studied approaches with pros/cons.
  - Prototype few solutions and analyze pros/cons of these approaches.
    - We should keep in mind that adopted approach have to be "generic" (single/multiple models/optimizers, data sources etc).
- Work on providing a factory to create different `training_step` functions featured with
  - Automatic Mixed Precision ([#1235](https://github.com/pytorch/ignite/issues/1235)): Nvidia/Apex or native AMP, TPU support
  - Distributed and other options, like automatic batch size via [toma](https://github.com/BlackHC/toma) etc
- Create examples using new API


### Expected outcome

- Implemented new Higher-level API based on decided
- Implemented helper methods to create new trainers
- Implemented 2-3 examples with new Higher-level API

### Preferred skills and mindset

- [x] Fluent with Python
- [x] Already trained neural networks with PyTorch
- [x] Do not afraid of try/fail/succeed work

### Complexity rating

3 / 5


### Potential mentors:

* Victor [vfdev-5](https://github.com/vfdev-5)
* Sylvain [sdesrozis](https://github.com/sdesrozis)


