
> interface [PersistenceStrategy](PersistenceStrategy)

The main strategy used to persist data between the moment it's tracked and created, and the moment it's uploaded to the intake.

## Types

[PersistenceStrategy.Batch](PersistenceStrategy.Batch)

[PersistenceStrategy.Factory](PersistenceStrategy.Factory)

## Functions

### currentMetadata


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [currentMetadata](PersistenceStrategy#currentMetadata)(): [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)?

###### Return

the metadata of the current writeable batch


### dropAll


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [dropAll](PersistenceStrategy#dropAll)()

Drop all data.


### lockAndReadNext


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [lockAndReadNext](PersistenceStrategy#lockAndReadNext)(): [PersistenceStrategy.Batch](PersistenceStrategy)?

Reads the next batch of data and lock it so that it can't be read or written to by anyone.


### migrateData

abstract fun [migrateData](PersistenceStrategy#migrateData)(targetStrategy: [PersistenceStrategy](PersistenceStrategy))

Migrate the data to a different [PersistenceStrategy](PersistenceStrategy). All readable and ongoing batches must be transferred to the given strategy.


### unlockAndDelete


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [unlockAndDelete](PersistenceStrategy#unlockAndDelete)(batchId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Marks the batch as unlocked and to be deleted. The corresponding batch should not be returned in any call to [lockAndReadNext](PersistenceStrategy#lockAndReadNext).


### unlockAndKeep


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [unlockAndKeep](PersistenceStrategy#unlockAndKeep)(batchId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Marks the batch as unlocked and to be kept to be read again later.


### write


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [write](PersistenceStrategy#write)(event: [RawBatchEvent](RawBatchEvent), batchMetadata: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)?, eventType: [EventType](EventType)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Writes the content of the event to the current available batch.

###### Return

true if event was written, false otherwise.

###### Parameters


| | |
|---|---|
| event | the event to write (content + metadata) |
| batchMetadata | the optional updated batch metadata |
| eventType | additional information about the event that can impact the way it is stored. Note: events with the CRASH type are being sent as part of the Crash Reporting feature, and implies that the process will exit soon, meaning that those event must be kept synchronously and in a way to be retrieved after the app restarts in a new process (e.g.: on the file system, or in a local database). |

