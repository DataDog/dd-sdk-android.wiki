
> interface [Serializer](Serializer)&lt;[T](Serializer) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;

An interface which can transform an object of type [T](Serializer) into a formatted String.

#### Inheritors

| |
|---|
| MapperSerializer |

## Types

[Serializer.Companion](Serializer.Companion)

## Functions

### serialize

abstract fun [serialize](Serializer#serialize)(model: [T](Serializer)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

Serializes the data into a String.

###### Return

the String representing the data or null if any exception occurs

