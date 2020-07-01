PyTorch-Ignite v0.4.0 has several backward compatibility breaking changes. Here we provide some information on how to adapt your code to v0.4.0.

## Simplified Engine

Engine in v0.3.0 provided automatically a [dataflow synchronization](https://pytorch.org/ignite/master/engine.html#dataflow-synchronization) during the run to manage a reproducible training. However, it was reported that this approach has several important drawbacks that we decided to remove this behaviour in Engine of v0.4.0 (https://github.com/pytorch/ignite/pull/940):
- no more internal patching of torch DataLoader
- seed argument of `Engine.run` is deprecated

### Code v0.3.0
```python
trainer = ...

trainer.run(data, max_epochs=N, seed=12)
```

### Code v0.4.0
```python
from ignite.utils import manual_seed

trainer = ...

manual_seed(12)
trainer.run(data, max_epochs=N)
```


Similar behaviour to v0.3.0 can be achieved with [DeterministicEngine](https://pytorch.org/ignite/master/engine.html#ignite.engine.deterministic.DeterministicEngine).


## `create_supervised_trainer/create_supervised_evaluator` and model device

In v0.4.0 `create_supervised_trainer` and `create_supervised_evaluator` do not move model to device anymore (https://github.com/pytorch/ignite/pull/910).

This is due to the fact that user should not move model to another device after constructing an optimizer for the model:
- https://pytorch.org/docs/stable/optim.html#constructing-it


### Code v0.3.0
```python
model = ...
optimizer = SGD(model.parameters(), ...)
criterion = ...

trainer = create_supervised_trainer(model, optimizer, criterion, device="cuda")
```

### Code v0.4.0
```python
model = ...

model.to("cuda")

optimizer = SGD(model.parameters(), ...)
criterion = ...

trainer = create_supervised_trainer(model, optimizer, criterion, device="cuda")
```

## Custom Events should inherit from `ignite.engine.EventEnum`

In v0.4.0 all built-in and custom events inherit from `EventEnum`. To define user event class, we need obligatory to inherit from `EventEnum`:

### Code v0.4.0

```python
from ignite.engine import EventEnum


class BackpropEvents(EventEnum):
    BACKWARD_STARTED = 'backward_started'
    BACKWARD_COMPLETED = 'backward_completed'
    OPTIM_STEP_COMPLETED = 'optim_step_completed'


trainer = Engine(update)
trainer.register_events(*BackpropEvents)
```




