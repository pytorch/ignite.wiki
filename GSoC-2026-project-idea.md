Google Summer of Code 2026 project ideas for PyTorch-Ignite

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

* Development of a toolbox for training language models (175 hours)

---

## Development of a toolbox for training language models (175 hours)

The idea is to develop an open-source toolbox for training language models using PyTorch-Ignite. The goal of the toolbox is to provide a reusable codebase to train language models: transformer-based or alternative architectures (mamba, rwkv, etc) on datasets: synthetic, formal languages, natural languages, etc. The goal of the toolbox to help researchers to quickly test their ideas without recoding the training loop and only bringing:
- their model
- their code for the dataset or choosing from a built-in datasets
- training configuration, e.g. a YAML file. 
- (optionally) their train step
- (optionally) their entrypoint main script

We do not aim to train Large Language Models on large language corpus.

### Usage ideas (open for improvements)

1) Install the toolbox: `pip install trainite` (package name `trainite` may be subject to change)

2) Initialize a reusable training script:
```bash
$ trainite init --dataset=string-reverse
$ ls

configs/config.yaml
models/lang_model.py
datasets/str_rev_dataset.py
main.py
```

3) Provide the model implementation and customize the configuration
```bash
$ ls 

configs/new_transformer__reverse_string.yaml
models/new_transformer.py
main.py
```

4) Run the training:
``` 
$ python main.py configs/new_transformer__reverse_string.yaml --output=/output/

$ ls /output/*

/output/new_transformer__reverse_string/20260202_0123/
/output/new_transformer__reverse_string/20260202_0123/output.log
/output/new_transformer__reverse_string/20260202_0123/last.pt
/output/new_transformer__reverse_string/20260202_0123/best.pt
/output/new_transformer__reverse_string/20260202_0123/new_transformer__reverse_string.yaml
/output/new_transformer__reverse_string/20260202_0123/code/{main.py,new_transformer.py,...}
/output/new_transformer__reverse_string/20260202_0123/tensorboard/...
```

Toolbox specification is open for improvements.
We can also inspire from [code-generator](https://code-generator.pytorch-ignite.ai/).


### Expected outcome

- [ ] We can install the package 
- [ ] We can train and evaluate a basic transformer model on built-in datasets: e.g. string reversing
  - [ ] trained model has acceptable performance
- [ ] We can customize the model, criterion, trainer, dataset
- [ ] We should have a documentation

### Required skills

- [x] Good knowledge of Python and Git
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
* Gonzalo [goanpeca](https://github.com/goanpeca)

---

## AI Tooling

We appreciate the utility of artificial intelligence (AI) tools in modern software development. However, we expect full disclosure of any AI tools used to assist the development of PyTorch-Ignite project during Google Summer of Code.