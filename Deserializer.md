
> interface [Deserializer](Deserializer)&lt;[P](Deserializer) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), [R](Deserializer) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;

The Deserializer<P, R> generic interface. Should be implemented by any custom deserializer.

FOR INTERNAL USAGE ONLY. THIS INTERFACE CONTENT MAY CHANGE WITHOUT NOTICE.

## Functions

### deserialize

abstract fun [deserialize](Deserializer#deserialize)(model: [P](Deserializer)): [R](Deserializer)?

Deserializes the data from the given payload type into given output type.

###### Return

the model represented by the given payload, or null when deserialization is impossible.

