
> fun interface [FeatureContextUpdateReceiver](FeatureContextUpdateReceiver)

Receiver for feature context updates.

## Functions

### onContextUpdate


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [onContextUpdate](FeatureContextUpdateReceiver#onContextUpdate)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), event: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Called when the context for a feature is updated.

###### Parameters


| | |
|---|---|
| featureName | the name of the feature |
| event | the updated context |

