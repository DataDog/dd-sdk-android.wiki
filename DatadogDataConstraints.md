
> class [DatadogDataConstraints](DatadogDataConstraints)(internalLogger: [InternalLogger](InternalLogger)) : [DataConstraints](DataConstraints)

Data constraints validator per Datadog requirements.

#### Parameters


| | |
|---|---|
| internalLogger | Internal logger. |

## Constructors

### DatadogDataConstraints

constructor(internalLogger: [InternalLogger](InternalLogger))

###### Parameters


| | |
|---|---|
| internalLogger | Internal logger. |

## Functions

### validateAttributes

> open override fun &lt;[T](DatadogDataConstraints#validateAttributes)&gt; [validateAttributes](DatadogDataConstraints#validateAttributes)(attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [T](DatadogDataConstraints#validateAttributes)&gt;, keyPrefix: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, attributesGroupName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, reservedKeys: [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;): [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [T](DatadogDataConstraints#validateAttributes)&gt;


### validateTags

> open override fun [validateTags](DatadogDataConstraints#validateTags)(tags: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;


### validateTimings

> open override fun [validateTimings](DatadogDataConstraints#validateTimings)(timings: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)&gt;): [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)&gt;

