## Description

Simulate the _Event_ concepts.

In [probability theory](https://en.wikipedia.org/wiki/Probability_theory), an event is a [set](<https://en.wikipedia.org/wiki/Set_(mathematics)>) of [outcomes](<https://en.wikipedia.org/wiki/Outcome_(probability)>) of an [experiment](<https://en.wikipedia.org/wiki/Experiment_(probability_theory)>) (a [subset](https://en.wikipedia.org/wiki/Subset) of the [sample space](https://en.wikipedia.org/wiki/Sample_space)) to which a probability is assigned.[[1]](https://en.wikipedia.org/wiki/Event_(probability_theory)#cite_note-1) A single outcome may be an element of many different events,[[2]](https://en.wikipedia.org/wiki/Event_(probability_theory)#cite_note-2) and different events in an experiment are usually not equally likely, since they may include very different groups of outcomes.[[3]](https://en.wikipedia.org/wiki/Event_(probability_theory)#cite_note-3) An event consisting of only a single outcome is called an [elementary event](https://en.wikipedia.org/wiki/Elementary_event) or an atomic event; that is, it is a [singleton set](https://en.wikipedia.org/wiki/Singleton_set).

[Event definition - Wiki](<https://en.wikipedia.org/wiki/Event_(probability_theory)>)

## Reference

```python
   from probnode import Event
```

| Constructor                               | Description                                                                                                   | Link                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `Event(outcome: IOutcome) -> AtomicEvent` | Initialize _Event_ with single outcome e.g. [_Atomic event_](https://en.wikipedia.org/wiki/Elementary_event). | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
|    | Can also initialize _Event_ from set operation of other events. `and_event = event1 & event2`                               | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

| Method                    | Description                                                                                                              | Link                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| `event.get_outcome_set()` | Returns the _Outcome set_ of the _Event_                                                                                 | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `event.complement()`      | Returns the _Complementary event_ of the current _Event_ [Definition](https://en.wikipedia.org/wiki/Complementary_event) | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

### Types

| Event Types                | Description                                                                                                                                                                | Link                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `AtomicEvent`              | _Event_ of single outcome                                                                                                                                                  | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `ComplementaryAtomicEvent` | The complement of any `AtomicEvent` A is the event [not A], i.e. the event that A does not occur. [Definition](https://en.wikipedia.org/wiki/Complementary_event)          | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `UnconditionalEvent`       | Any _Event_ that is neither `AtomicEvent` nor `ComplementAtomicEvent`. This is the base class for complex event class, and should not be used directly to create instances | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `AndEvent`                 | _Event_ of both 2 _Events_ occuring                                                                                                                                        | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `OrEvent`                  | _Event_ of either 1 in 2 _Events_ occuring                                                                                                                                 | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |
| `ConditionalEvent`         | _Event_ of some _Event_ A occuring given the occurence of _Event_ B                                                                                                        | [basic](https://github.com/medasmarathon/Probnode/wiki/Basic-usages) |

# Notes

For any complex _Event_ which is constructed from 3 or more _Events_. Simply chaining the events with set operations
```python
come_complex_event = (event_1 & event_2) // event_3 # P((event_1 and event_2) when event_3)
```