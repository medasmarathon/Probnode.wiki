## Description
Simulate the *Random Variable* operating on the *Sample space*, and the measure induced by *Random variable* will be `float`.

In the formal mathematical language of [measure theory](https://en.wikipedia.org/wiki/Measure_theory), a random variable is defined as a [measurable function](https://en.wikipedia.org/wiki/Measurable_function) from a [probability measure space](https://en.wikipedia.org/wiki/Probability_measure_space) (called the sample space) to a [measurable space](https://en.wikipedia.org/wiki/Measurable_space).

[Random Variable definition - Wiki](https://en.wikipedia.org/wiki/Random_variable)

More on difference between *Random variable* and *Probability measure* [here](https://math.stackexchange.com/questions/3483910/what-is-the-difference-between-a-probability-measure-and-a-measure-induced-by-a).

## Reference

```python
   from probnode import RandomVariable
```

| Constructor        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `RandomVariable( probability_distributionn: ProbabilityDistribution,
      sample_space: SampleSpace)`     | Initialize *Random variable* with *Probability distribution* and *Sample Space* its operating on | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| | `probability_distribution`: the distribution [function](https://github.com/medasmarathon/Probnode/wiki/Probability-Function) to give the probabilities for the input *Event* passed to *Random variable* | |
| | `sample_space`: *Sample space* (with its *Outcome set*) determines which *Event* can pass through to be processed by *Probability function* | |

| Method        | Description           | Link  |
| ------------- |-----------------------| ----- |
| `random_variable.__call__(event)`  or `random_variable(event)`   | Returns the probability value of the *Event* passed in, determined by *Probability distribution* | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |