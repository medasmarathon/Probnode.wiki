## Description

Simulate the _Probability measure_.

The [probability measure](https://en.wikipedia.org/wiki/Probability_measure) {\displaystyle P}P is a [set function](https://en.wikipedia.org/wiki/Set_function) returning an event's [probability](https://en.wikipedia.org/wiki/Probability). A probability is a real number between zero (impossible events have probability zero, though probability-zero events are not necessarily impossible) and one (the event happens [almost surely](https://en.wikipedia.org/wiki/Almost_surely), with almost total certainty). Thus P is a function P:F→[0,1] .

[Probability measure definition - Wiki](https://en.wikipedia.org/wiki/Probability_measure)
or in the context of Probability Space defined [here](https://en.wikipedia.org/wiki/Probability_space#Introduction)

## Reference

```python
   from probnode import P__
```

Or, alternatively,

```python
   from probnode import ProbabilityMeasureOfEvent
```

| Constructor                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Link                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Probability measure: `P__(random_variable: RandomVariable)` | Initialize _Probability measure_ (for example: `p_X = P__(random_variable)` with defined _Random variable_. Passing event to the _Probability measure_ will return the _Probability measure_ on the _event_, `p_X(event)` (equals `ProbabilityMeasureOfEvent(event, random_variable)` | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| Probability measure of specified event: `ProbabilityMeasureOfEvent(event: BaseEvent, random_variable: RandomVariable)` | Create a determined, or encased _Probability measure_ with defined _Random variable_ on specified _Event_. | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Method                                                                                 | Description                                      | Link                                                                 |
| -------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| `probability_measure_of_event.value` | Returns the calculated probability of the _Event_ passed in | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

### Some insights

Given that the [σ-algebra](https://en.wikipedia.org/wiki/%CE%A3-algebra) F  is a collection of all the [events](https://en.wikipedia.org/wiki/Event_(probability_theory)) we would like to consider. 
A _Probability measure_ (is a function P:F → [0,1]  ) , alone, does not specify which _Sample space_ Ω  it operating on, thus cannot be used to interpret _Event_.

A _Probability measure_ belonging to a _Probability space_, a mathematical triplet  (Ω,F,P) , or in other word, belonging to a _Random variable_ X:Ω→R( The technical axiomatic definition requires Ω to be a sample space of a [probability triple](https://en.wikipedia.org/wiki/Probability_space)  (Ω,F,P) (see the [measure-theoretic definition](https://en.wikipedia.org/wiki/Random_variable#Measure-theoretic_definition)) ), can thus be useful as a function to interpret _Event_

### Characteristics

If the _Random variable_ is not specified, or cannot determine the probability of the event, the probability value will return as `None`


