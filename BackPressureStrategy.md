
> data class [BackPressureStrategy](BackPressureStrategy)(val capacity: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), val onThresholdReached: () -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), val onItemDropped: ([Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), val backpressureMitigation: [BackPressureMitigation](BackPressureMitigation))

#### Parameters


| | |
|---|---|
| capacity | the maximum size of the queue |
| onThresholdReached | callback called when the queue reaches full capacity |
| onItemDropped | called when an item is dropped because of this backpressure strategy |
| backpressureMitigation | the mitigation to use when reaching the capacity |

## Constructors

### BackPressureStrategy

constructor(capacity: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), onThresholdReached: () -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), onItemDropped: ([Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), backpressureMitigation: [BackPressureMitigation](BackPressureMitigation))

###### Parameters


| | |
|---|---|
| capacity | the maximum size of the queue |
| onThresholdReached | callback called when the queue reaches full capacity |
| onItemDropped | called when an item is dropped because of this backpressure strategy |
| backpressureMitigation | the mitigation to use when reaching the capacity |

## Properties

### backpressureMitigation

> val [backpressureMitigation](BackPressureStrategy#backpressureMitigation): [BackPressureMitigation](BackPressureMitigation)

###### Parameters


| | |
|---|---|
| backpressureMitigation | the mitigation to use when reaching the capacity |


### capacity

> val [capacity](BackPressureStrategy#capacity): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

###### Parameters


| | |
|---|---|
| capacity | the maximum size of the queue |


### onItemDropped

> val [onItemDropped](BackPressureStrategy#onItemDropped): ([Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

###### Parameters


| | |
|---|---|
| onItemDropped | called when an item is dropped because of this backpressure strategy |


### onThresholdReached

> val [onThresholdReached](BackPressureStrategy#onThresholdReached): () -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

###### Parameters


| | |
|---|---|
| onThresholdReached | callback called when the queue reaches full capacity |

