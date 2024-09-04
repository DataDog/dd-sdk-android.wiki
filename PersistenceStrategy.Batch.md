
> data class [Batch](PersistenceStrategy.Batch)(val batchId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val metadata: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)? = null, val events: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[RawBatchEvent](RawBatchEvent)&gt; = mutableListOf())

Describes the content of event batch.

## Constructors

### Batch

constructor(batchId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), metadata: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)? = null, events: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[RawBatchEvent](RawBatchEvent)&gt; = mutableListOf())

## Properties

### batchId

> val [batchId](PersistenceStrategy.Batch#batchId): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### events

> val [events](PersistenceStrategy.Batch#events): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[RawBatchEvent](RawBatchEvent)&gt;


### metadata

> val [metadata](PersistenceStrategy.Batch#metadata): [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)? = null

