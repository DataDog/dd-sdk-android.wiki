
> interface [FeatureScope](FeatureScope)

Represents a Datadog feature.

## Properties

### dataStore

abstract val [dataStore](FeatureScope#dataStore): DataStoreHandler

Property to enable interaction with the data store.

## Functions

### sendEvent

abstract fun [sendEvent](FeatureScope#sendEvent)(event: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html))

Send event to a given feature. It will be sent in a synchronous way.

###### Parameters


| | |
|---|---|
| event | Event to send. |


### unwrap

abstract fun &lt;[T](FeatureScope#unwrap) : [Feature](Feature)&gt; [unwrap](FeatureScope#unwrap)(): [T](FeatureScope#unwrap)

Returns the original feature.


### withWriteContext


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [withWriteContext](FeatureScope#withWriteContext)(forceNewBatch: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, callback: ([DatadogContext](DatadogContext), EventBatchWriter) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html))

Utility to write an event, asynchronously.

###### Parameters


| | |
|---|---|
| forceNewBatch | if `true` forces the EventBatchWriter to write in a new file and not reuse the already existing pending data persistence file. By default it is `false`. |
| callback | an operation called with an up-to-date [DatadogContext](DatadogContext) and an EventBatchWriter. Callback will be executed on a worker thread from I/O pool. [DatadogContext](DatadogContext) will have a state created at the moment this method is called, before the thread switch for the callback invocation. |

