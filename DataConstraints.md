
> interface [DataConstraints](DataConstraints)

This interface allows sanitizing logs locally before uploading them to the servers.

#### Inheritors

| |
|---|
| DatadogDataConstraints |

## Functions

### validateAttributes

abstract fun &lt;[T](DataConstraints#validateAttributes)&gt; [validateAttributes](DataConstraints#validateAttributes)(attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [T](DataConstraints#validateAttributes)&gt;, keyPrefix: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, attributesGroupName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, reservedKeys: [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; = emptySet()): [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [T](DataConstraints#validateAttributes)&gt;

Validates attributes according to the particular rules.

###### Parameters


| | |
|---|---|
| T | type of attribute values. |
| attributes | Attributes to validate. |
| keyPrefix | Optional key prefix for the attributes root (ex. &quot;usr&quot;). |
| attributesGroupName | Optional description for the attributes to validate. |
| reservedKeys | Collection of reserved key. If attribute name is in the reserved key, this attribute will be rejected. |


### validateTags

abstract fun [validateTags](DataConstraints#validateTags)(tags: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;

Validates tags according to the particular rules.

###### Parameters


| | |
|---|---|
| tags | Tags to validate. |


### validateTimings

abstract fun [validateTimings](DataConstraints#validateTimings)(timings: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)&gt;): [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)&gt;

Validate timings according to the particular rules.

###### Parameters


| | |
|---|---|
| timings | Timings to validate. |

