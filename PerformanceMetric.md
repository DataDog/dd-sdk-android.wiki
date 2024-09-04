
> interface [PerformanceMetric](PerformanceMetric)

Base class for performance metric events.

## Types

[PerformanceMetric.Companion](PerformanceMetric.Companion)

## Functions

### stopAndSend

abstract fun [stopAndSend](PerformanceMetric#stopAndSend)(isSuccessful: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html))

Stops measuring and sends the performance metric.

###### Parameters


| | |
|---|---|
| isSuccessful | -     was the operation being measured completed successfully. |

