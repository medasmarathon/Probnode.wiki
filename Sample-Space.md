## Description
Simulate the *Sample space* on which the *Random variable* function.

Contains a defined *Outcome set*.

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory), the sample space (also called sample description space[[1]](https://en.wikipedia.org/wiki/Sample_space#cite_note-1) or possibility space[[2]](https://en.wikipedia.org/wiki/Sample_space#cite_note-2)) of an [experiment](https://en.wikipedia.org/wiki/Experiment_(probability_theory)) or random [trial](https://en.wikipedia.org/wiki/Trial_and_error) is the [set](https://en.wikipedia.org/wiki/Set_(mathematics)) of all possible [outcomes](https://en.wikipedia.org/wiki/Outcome_(probability)) or results of that experiment

[Sample Space definition - Wiki](https://en.wikipedia.org/wiki/Sample_space)


## Reference

```python
   from probnode import SampleSpace
```

| Constructor        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `SampleSpace(possible_outcomes : List[IOutcome])`     | Init and pass list of outcomes as *Outcome set*. *Outcome set* of *Sample space* cannot be reset after instance initialization | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Method        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `sample_space.has_outcome(outcome)`     | Check `outcome` exist in the *Outcome set* of this *Sample space* | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `sample_space.get_outcome_set()`       | Return *Outcome set* of this *Sample space*     | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |