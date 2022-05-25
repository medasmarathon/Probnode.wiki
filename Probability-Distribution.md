## Description

Simulate the _Probability distribution_ from user-function provided.

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory) and [statistics](https://en.wikipedia.org/wiki/Statistics), a probability distribution is the mathematical [function](<https://en.wikipedia.org/wiki/Function_(mathematics)>) that gives the probabilities of occurrence of different possible outcomes for an [experiment](<https://en.wikipedia.org/wiki/Experiment_(probability_theory)>).[[1]](https://en.wikipedia.org/wiki/Probability_distribution#cite_note-:02-1)[[2]](https://en.wikipedia.org/wiki/Probability_distribution#cite_note-2) It is a mathematical description of a [random](https://en.wikipedia.org/wiki/Randomness) phenomenon in terms of its [sample space](https://en.wikipedia.org/wiki/Sample_space) and the [probabilities](https://en.wikipedia.org/wiki/Probability) of [events](<https://en.wikipedia.org/wiki/Event_(probability_theory)>) ([subsets](https://en.wikipedia.org/wiki/Subset) of the sample space).[[3]](https://en.wikipedia.org/wiki/Probability_distribution#cite_note-:1-3)

[Probability distribution definition - Wiki](https://en.wikipedia.org/wiki/Probability_distribution)

## Reference

```python
   from probnode import ProbabilityDistribution
```

| Constructor                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Link                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ProbabilityDistribution( prob_function: Callable )` | Initialize _Probability distribution_ with input function. | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Method                                                                                 | Description                                      | Link                                                                 |
| -------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| `probability_distribution.__call__(event)` or simply `probability_distribution(event)` | Returns the probability of the _Event_ passed in | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

### Usage

Recommended to use `ProbabilityDistribution` in a more succinct fashion

```python
@ProbabilityDistribution
def my_custom_distribution_function(event):
  ...

# Then using the declared function
my_custom_distribution_function(event) # Directly
RandomVariable(my_custom_distribution_function, sample_space) # Or inside RandomVariable constructor
```
