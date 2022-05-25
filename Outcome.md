## Description
Simulate the *Outcome* characterized by its name.

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory), an outcome is a possible result of an [experiment](https://en.wikipedia.org/wiki/Experiment_(probability_theory)) or trial.[[1]](https://en.wikipedia.org/wiki/Outcome_(probability)#cite_note-1) Each possible outcome of a particular experiment is unique, and different outcomes are [mutually exclusive](https://en.wikipedia.org/wiki/Mutually_exclusive_events) (only one outcome will occur on each trial of the experiment). All of the possible outcomes of an experiment form the elements of a [sample space](https://en.wikipedia.org/wiki/Sample_space).[[2]](https://en.wikipedia.org/wiki/Outcome_(probability)#cite_note-2)

[Outcome definition - Wiki](https://en.wikipedia.org/wiki/Outcome_(probability))


## Reference

```python
   from probnode import Outcome
```

| Constructor        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `Outcome(name: str)`     | Initialize an *Outcome* with `name` | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Field        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `outcome.name`     | *Outcome* name | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

## Usage suggestions

Though this class may seem primitive. It can be readily inherited by user to create their own definition of *Outcome* for subsequent use. Though if so, they may have to manually implement its `__eq__`, `__repr__` as well as `__hash__` to avoid any conflict when using *Outcome* in other classes of this library