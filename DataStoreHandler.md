
> interface [DataStoreHandler](DataStoreHandler)

Interface for the datastore.

## Types

[DataStoreHandler.Companion](DataStoreHandler.Companion)

## Functions

### clearAllData

abstract fun [clearAllData](DataStoreHandler#clearAllData)()

Removes all saved datastore entries.


### removeValue

abstract fun [removeValue](DataStoreHandler#removeValue)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), callback: DataStoreWriteCallback? = null)

Remove an entry from the datastore. This executes on a worker thread and not on the caller thread.

###### Parameters


| | |
|---|---|
| key | name of the datastore entry |
| callback | (optional) to indicate whether the operation succeeded or not. |


### setValue

abstract fun &lt;[T](DataStoreHandler#setValue) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [setValue](DataStoreHandler#setValue)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), data: [T](DataStoreHandler#setValue), version: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) = 0, callback: DataStoreWriteCallback? = null, serializer: Serializer&lt;[T](DataStoreHandler#setValue)&gt;)

Write data to the datastore. This executes on a worker thread and not on the caller thread.

###### Parameters


| | |
|---|---|
| T | datatype of the data to write to the datastore. |
| key | name of the datastore entry. |
| data | to write. |
| version | optional version for the entry. If not specified will give the entry version 0 - even if that would be a downgrade from the previous version. |
| callback | (optional) to indicate whether the operation succeeded or not. |
| serializer | to use to serialize the data. |


### value

abstract fun &lt;[T](DataStoreHandler#value) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [value](DataStoreHandler#value)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), version: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)? = null, callback: DataStoreReadCallback&lt;[T](DataStoreHandler#value)&gt;, deserializer: Deserializer&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [T](DataStoreHandler#value)&gt;)

Read data from the datastore. This executes on a worker thread and not on the caller thread.

###### Parameters


| | |
|---|---|
| T | datatype of the data to read from the datastore. |
| key | name of the datastore entry. |
| version | optional version to use when reading from the datastore. If specified, will only return data if the persistent entry exactly matches this version number. |
| callback | to return result asynchronously. |
| deserializer | to use to deserialize the data. |

