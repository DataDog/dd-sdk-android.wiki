
> interface [Factory](PersistenceStrategy.Factory)

A factory used to create an instance of a [PersistenceStrategy](PersistenceStrategy).

Each instance of a persistence strategy should have independent storage. Data written to one instance must not be readable from another one.

## Functions

### create

abstract fun [create](PersistenceStrategy.Factory#create)(identifier: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), maxItemsPerBatch: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), maxBatchSize: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [PersistenceStrategy](PersistenceStrategy)

Creates an instance of a [PersistenceStrategy](PersistenceStrategy).

###### Parameters


| | |
|---|---|
| identifier | the identifier for the persistence strategy. |
| maxItemsPerBatch | the maximum number of individual events in a batch |
| maxBatchSize | the maximum size (in bytes) of a complete batch |

