## Usage

```python
from probnode import Outcome, Event, P__, ProbabilityDistribution, SampleSpace, RandomVariable, BaseEvent, GenericSureEvent

outcome_head = Outcome("Head")
outcome_tail = Outcome("Tail")

sample_space = SampleSpace([outcome_head, outcome_tail])


@ProbabilityDistribution
def coin_tossing_probability_distribution(event: BaseEvent) -> float:
  if event == Event(outcome_head):
    return 0.5
  if event == Event(outcome_tail):
    return 0.5


random_var = RandomVariable(coin_tossing_probability_distribution, sample_space)

p_X = P__(random_var)
print(repr(p_X))
print(p_X(Event(outcome_head)).value) # 0.5
print(p_X(Event(outcome_tail)).value) # 0.5

```
