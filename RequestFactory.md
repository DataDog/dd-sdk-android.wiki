
> fun interface [RequestFactory](RequestFactory)

Factory used to build requests from the batches stored.

## Types

[RequestFactory.Companion](RequestFactory.Companion)

## Functions

### create

abstract fun [create](RequestFactory#create)(context: [DatadogContext](DatadogContext), batchData: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;RawBatchEvent&gt;, batchMetadata: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)?): [Request](Request)?

Creates a request for the given batch.

###### Parameters


| | |
|---|---|
| context | Datadog SDK context. |
| batchData | Raw data of the batch. |
| batchMetadata | Raw metadata of the batch. |

###### Throws

| | |
|---|---|
| [Exception](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html) | in case the request could not be created. |

