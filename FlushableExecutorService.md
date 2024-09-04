
> interface [FlushableExecutorService](FlushableExecutorService) : [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html)

An [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html) which backing queue can be drained to a collection.

## Types

[FlushableExecutorService.Factory](FlushableExecutorService.Factory)

## Functions

### drainTo

abstract fun [drainTo](FlushableExecutorService#drainTo)(destination: [MutableCollection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-collection/index.html)&lt;[Runnable](https://developer.android.com/reference/kotlin/java/lang/Runnable.html)&gt;)

Drains the queue backing this [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html) into the provided mutable collection. After this operation, the executor's queue will be empty, and all the runnable entries added to the destination won't have run yet.

###### Parameters


| | |
|---|---|
| destination | the collection into which [Runnable](https://developer.android.com/reference/kotlin/java/lang/Runnable.html) in the queue should be drained to. |

