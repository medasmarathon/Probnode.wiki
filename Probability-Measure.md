## Description

Simulate the _Probability measure_.

The [probability measure](https://en.wikipedia.org/wiki/Probability_measure) {\displaystyle P}P is a [set function](https://en.wikipedia.org/wiki/Set_function) returning an event's [probability](https://en.wikipedia.org/wiki/Probability). A probability is a real number between zero (impossible events have probability zero, though probability-zero events are not necessarily impossible) and one (the event happens [almost surely](https://en.wikipedia.org/wiki/Almost_surely), with almost total certainty). Thus $$ {\displaystyle P}P $$ is a function $$ {\displaystyle P:{\mathcal {F}}\to [0,1].}{\displaystyle P:{\mathcal {F}}\to [0,1].} $$

[Probability measure definition - Wiki](https://en.wikipedia.org/wiki/Probability_measure)
or in the context of Probability Space defined [here](https://en.wikipedia.org/wiki/Probability_space#Introduction)

## Reference

```python
   from probnode import ProbabilityMeasure
```

Or, alternatively,

```python
   from probnode import P__
```

| Constructor                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Link                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ProbabilityMeasure( event: BaseEvent = None, random_variable: RandomVariable )` | Initialize _Probability measure_ with defined _Random variable_ on _Event_. | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `P__( random_variable: RandomVariable )` | Initialize _Probability measure_ with defined _Random variable_. | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Method                                                                                 | Description                                      | Link                                                                 |
| -------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| `probability_distribution.__call__(event)` or simply `probability_distribution(event)` | Returns the probability of the _Event_ passed in | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

### Some insights

Given that the [σ-algebra](https://en.wikipedia.org/wiki/%CE%A3-algebra) {\displaystyle {\mathcal {F}}}{\mathcal {F}} is a collection of all the [events](https://en.wikipedia.org/wiki/Event_(probability_theory)) we would like to consider. 
A _Probability measure_ (is a function {\displaystyle P:{\mathcal {F}}\to [0,1].}{\displaystyle P:{\mathcal {F}}\to [0,1].} ) , alone, does not specify which _Sample space_  {\displaystyle \Omega }\Omega  it operating on, thus cannot be used to interpret _Event_.

A _Probability measure_ belonging to a _Probability space_, a mathematical triplet {\displaystyle (\Omega ,{\mathcal {F}},P)}(\Omega ,{\mathcal {F}},P), or in other word, belonging to a _Random variable_ {\displaystyle X\colon \Omega \to E}{\displaystyle X\colon \Omega \to E} ( The technical axiomatic definition requires {\displaystyle \Omega }\Omega  to be a sample space of a [probability triple](https://en.wikipedia.org/wiki/Probability_space) {\displaystyle (\Omega ,{\mathcal {F}},\operatorname {P} )}{\displaystyle (\Omega ,{\mathcal {F}},\operatorname {P} )} (see the [measure-theoretic definition](https://en.wikipedia.org/wiki/Random_variable#Measure-theoretic_definition)) ), can thus be useful as a function to interpret _Event_

### Usage


