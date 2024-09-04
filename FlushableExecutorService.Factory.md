
> fun interface [Factory](FlushableExecutorService.Factory)

A Factory for a [FlushableExecutorService](FlushableExecutorService) implementation.

## Functions

### create

abstract fun [create](FlushableExecutorService.Factory#create)(internalLogger: [InternalLogger](InternalLogger), executorContext: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), backPressureStrategy: [BackPressureStrategy](BackPressureStrategy)): [FlushableExecutorService](FlushableExecutorService)

Create an instance of [FlushableExecutorService](FlushableExecutorService).

###### Return

the instance

###### Parameters


| | |
|---|---|
| internalLogger | the internal logger |
| executorContext | Context to be used for logging and naming threads running on this executor. |
| backPressureStrategy | the strategy to handle back-pressure |

