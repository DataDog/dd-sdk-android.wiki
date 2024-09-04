
> fun interface [FeatureEventReceiver](FeatureEventReceiver)

Interface to implement in order to receive events sent using [FeatureScope.sendEvent](FeatureEventReceiver#sendEvent) API.

## Functions

### onReceive


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [onReceive](FeatureEventReceiver#onReceive)(event: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html))

Method invoked when event is received. It will be invoked on the thread which sent event.

###### Parameters


| | |
|---|---|
| event | Incoming event. |

