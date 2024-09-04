
> interface [EventBatchWriter](EventBatchWriter)

Writer allowing FeatureScope to write events in the storage exposing current batch metadata.

## Functions

### currentMetadata


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [currentMetadata](EventBatchWriter#currentMetadata)(): [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)?

###### Return

the metadata of the current writeable batch


### write


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [write](EventBatchWriter#write)(event: RawBatchEvent, batchMetadata: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)?, eventType: EventType): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Writes the content of the event to the current available batch.

###### Return

true if event was written, false otherwise.

###### Parameters


| | |
|---|---|
| event | the event to write (content + metadata) |
| batchMetadata | the optional updated batch metadata |
| eventType | additional information about the event data |

