
> class [MapperSerializer](MapperSerializer)&lt;[T](MapperSerializer) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;(eventMapper: [EventMapper](EventMapper)&lt;[T](MapperSerializer)&gt;, serializer: [Serializer](Serializer)&lt;[T](MapperSerializer)&gt;) : [Serializer](Serializer)&lt;[T](MapperSerializer)&gt; 

Combines [EventMapper](EventMapper) and [Serializer](Serializer). First mapping is done, then serialization.

#### Parameters


| | |
|---|---|
| T | type of the data to map and serialize. |
| eventMapper | Event mapper to use. |
| serializer | Serializer to use. |

## Constructors

### MapperSerializer

constructor(eventMapper: [EventMapper](EventMapper)&lt;[T](MapperSerializer)&gt;, serializer: [Serializer](Serializer)&lt;[T](MapperSerializer)&gt;)

###### Parameters


| | |
|---|---|
| T | type of the data to map and serialize. |
| eventMapper | Event mapper to use. |
| serializer | Serializer to use. |

## Functions

### serialize

> open override fun [serialize](MapperSerializer#serialize)(model: [T](MapperSerializer)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

