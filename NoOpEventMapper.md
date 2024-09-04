
> class [NoOpEventMapper](NoOpEventMapper)&lt;[T](NoOpEventMapper) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; : [EventMapper](EventMapper)&lt;[T](NoOpEventMapper)&gt; 

No-op implementation of [EventMapper](EventMapper). Will return the same instance.

#### Parameters


| | |
|---|---|
| T | type boundary of the mapped object. |

## Constructors

### NoOpEventMapper

constructor()

###### Parameters


| | |
|---|---|
| T | type boundary of the mapped object. |

## Functions

### equals

open operator override fun [equals](NoOpEventMapper#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### hashCode

> open override fun [hashCode](NoOpEventMapper#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### map

> open override fun [map](NoOpEventMapper#map)(event: [T](NoOpEventMapper)): [T](NoOpEventMapper)

