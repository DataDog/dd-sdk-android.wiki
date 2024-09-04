
> class [ResourceId](ResourceId)(val key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val uuid: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?)

Describes a Resource being tracked in RUM.

A resource will first try to be matched with the UUID if possible, and if missing will use the key property. The UUID should be unique (based off of [UUID](https://developer.android.com/reference/kotlin/java/util/UUID.html) class). If missing, because key could have duplicates, this can lead to unpredictable behaviors and erroneous Resource timings.

#### Parameters


| | |
|---|---|
| key | a key to identify the resource |
| uuid | a UUID based unique identifier (optional) |

## Constructors

### ResourceId

constructor(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), uuid: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?)

###### Parameters


| | |
|---|---|
| key | a key to identify the resource |
| uuid | a UUID based unique identifier (optional) |

## Properties

### key

> val [key](ResourceId#key): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

###### Parameters


| | |
|---|---|
| key | a key to identify the resource |


### uuid

> val [uuid](ResourceId#uuid): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

###### Parameters


| | |
|---|---|
| uuid | a UUID based unique identifier (optional) |

## Functions

### equals

open operator override fun [equals](ResourceId#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### hashCode

> open override fun [hashCode](ResourceId#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

