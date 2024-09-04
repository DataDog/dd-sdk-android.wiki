
> interface [DataStoreReadCallback](DataStoreReadCallback)&lt;[T](DataStoreReadCallback) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;

Callback for asynchronous read operations on the datastore.

#### Parameters


| | |
|---|---|
| T | the datatype being retrieved. |

## Functions

### onFailure

abstract fun [onFailure](DataStoreReadCallback#onFailure)()

Triggered on failing to read data from the datastore.


### onSuccess

abstract fun [onSuccess](DataStoreReadCallback#onSuccess)(dataStoreContent: DataStoreContent&lt;[T](DataStoreReadCallback)&gt;?)

Triggered on successfully reading data from the datastore.

###### Parameters


| | |
|---|---|
| dataStoreContent | (nullable) contains the datastore content if there was data to fetch, else null. |

