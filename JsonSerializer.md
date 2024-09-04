
> object [JsonSerializer](JsonSerializer)

## Functions

### safeMapValuesToJson

> fun [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;.[safeMapValuesToJson](JsonSerializer#safeMapValuesToJson)(internalLogger: [InternalLogger](InternalLogger)): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), JsonElement&gt;

This method will convert all values to JSON in a safe way, meaning if serialization fails for the particular value, the process will continue and faulty value will be dropped.


### toJsonElement

> fun [toJsonElement](JsonSerializer#toJsonElement)(item: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): JsonElement

Converts arbitrary object to the JsonElement with the best effort. [Any.toString](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/to-string.html) is used as a fallback.

