
> interface [FeatureSdkCore](FeatureSdkCore) : [SdkCore](SdkCore)

Extension of [SdkCore](SdkCore) containing the necessary methods for the features development.

SDK core is always guaranteed to implement this interface.

#### Inheritors

| |
|---|
| InternalSdkCore |

## Properties

### internalLogger

abstract val [internalLogger](FeatureSdkCore#internalLogger): [InternalLogger](InternalLogger)

Logger for the internal SDK purposes.

## Functions

### createScheduledExecutorService

abstract fun [createScheduledExecutorService](FeatureSdkCore#createScheduledExecutorService)(executorContext: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [ScheduledExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ScheduledExecutorService.html)

Returns a new [ScheduledExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ScheduledExecutorService.html), set up with internal monitoring. It will use a default of one thread and can spawn at most as many thread as there are CPU cores.

###### Parameters


| | |
|---|---|
| executorContext | Context to be used for logging and naming threads running on this executor. |


### createSingleThreadExecutorService

abstract fun [createSingleThreadExecutorService](FeatureSdkCore#createSingleThreadExecutorService)(executorContext: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html)

Returns a new single thread [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html), set up with backpressure and internal monitoring.

###### Parameters


| | |
|---|---|
| executorContext | Context to be used for logging and naming threads running on this executor. |


### getFeature

abstract fun [getFeature](FeatureSdkCore#getFeature)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [FeatureScope](FeatureScope)?

Retrieves a registered feature.

###### Return

the registered feature with the given name, or null

###### Parameters


| | |
|---|---|
| featureName | the name of the feature to retrieve |


### getFeatureContext

abstract fun [getFeatureContext](FeatureSdkCore#getFeatureContext)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;

Retrieves the context for the particular feature.

###### Return

Context for the given feature or empty map if feature is not registered.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |


### registerFeature

abstract fun [registerFeature](FeatureSdkCore#registerFeature)(feature: [Feature](Feature))

Registers a feature to this instance of the Datadog SDK.

###### Parameters


| | |
|---|---|
| feature | the feature to be registered. |


### removeContextUpdateReceiver

abstract fun [removeContextUpdateReceiver](FeatureSdkCore#removeContextUpdateReceiver)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), listener: [FeatureContextUpdateReceiver](FeatureContextUpdateReceiver))

Removes context update listener for the given feature.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |
| listener | Listener to remove. |


### removeEventReceiver

abstract fun [removeEventReceiver](FeatureSdkCore#removeEventReceiver)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Removes events receive for the given feature.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |


### setContextUpdateReceiver

abstract fun [setContextUpdateReceiver](FeatureSdkCore#setContextUpdateReceiver)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), listener: [FeatureContextUpdateReceiver](FeatureContextUpdateReceiver))

Sets context update receiver for the given feature.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |
| listener | Listener to remove. |


### setEventReceiver

abstract fun [setEventReceiver](FeatureSdkCore#setEventReceiver)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), receiver: [FeatureEventReceiver](FeatureEventReceiver))

Sets event receiver for the given feature.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |
| receiver | Event receiver. |


### updateFeatureContext

abstract fun [updateFeatureContext](FeatureSdkCore#updateFeatureContext)(featureName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), updateCallback: (context: [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html))

Updates the context if exists with the new entries. If there is no context yet for the provided [featureName](FeatureSdkCore#updateFeatureContext), a new one will be created.

###### Parameters


| | |
|---|---|
| featureName | Feature name. |
| updateCallback | Provides current feature context for the update. If there is no feature with the given name registered, callback won't be called. |

