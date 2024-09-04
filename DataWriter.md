
> interface [DataWriter](DataWriter)&lt;[T](DataWriter)&gt;

Interface to be implemented by the class which wants to write arbitrary data with the given EventBatchWriter.

## Functions

### write


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [write](DataWriter#write)(writer: EventBatchWriter, element: [T](DataWriter), eventType: EventType): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Writes the element with a given EventBatchWriter.

###### Return

true if element was written, false otherwise.

###### Parameters


| | |
|---|---|
| writer | the writer to use |
| element | the event to write |
| eventType | additional info about the event |

