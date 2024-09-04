
> class [Builder](RumConfiguration.Builder)(applicationId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

A Builder class for a [RumConfiguration](RumConfiguration).

#### Parameters


| | |
|---|---|
| applicationId | your applicationId for RUM events |

## Constructors

### Builder

constructor(applicationId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

###### Parameters


| | |
|---|---|
| applicationId | your applicationId for RUM events |

## Functions

### build

> fun [build](RumConfiguration.Builder#build)(): [RumConfiguration](RumConfiguration)

Builds a [RumConfiguration](RumConfiguration) based on the current state of this Builder.


### disableUserInteractionTracking

> fun [disableUserInteractionTracking](RumConfiguration.Builder#disableUserInteractionTracking)(): [RumConfiguration.Builder](RumConfiguration.Builder)

Disable the user interaction automatic tracker.


### setActionEventMapper

> fun [setActionEventMapper](RumConfiguration.Builder#setActionEventMapper)(eventMapper: EventMapper&lt;ActionEvent&gt;): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the EventMapper for the RUM ActionEvent. You can use this interface implementation to modify the ActionEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the EventMapper implementation. |


### setErrorEventMapper

> fun [setErrorEventMapper](RumConfiguration.Builder#setErrorEventMapper)(eventMapper: EventMapper&lt;ErrorEvent&gt;): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the EventMapper for the RUM ErrorEvent. You can use this interface implementation to modify the ErrorEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the EventMapper implementation. |


### setLongTaskEventMapper

> fun [setLongTaskEventMapper](RumConfiguration.Builder#setLongTaskEventMapper)(eventMapper: EventMapper&lt;LongTaskEvent&gt;): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the EventMapper for the RUM LongTaskEvent. You can use this interface implementation to modify the LongTaskEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the EventMapper implementation. |


### setResourceEventMapper

> fun [setResourceEventMapper](RumConfiguration.Builder#setResourceEventMapper)(eventMapper: EventMapper&lt;ResourceEvent&gt;): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the EventMapper for the RUM ResourceEvent. You can use this interface implementation to modify the ResourceEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the EventMapper implementation. |


### setSessionListener

> fun [setSessionListener](RumConfiguration.Builder#setSessionListener)(sessionListener: [RumSessionListener](RumSessionListener)): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the Session listener.

###### Parameters


| | |
|---|---|
| sessionListener | the listener to notify whenever a new Session starts. |


### setSessionSampleRate

> fun [setSessionSampleRate](RumConfiguration.Builder#setSessionSampleRate)(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the sample rate for RUM Sessions.

###### Parameters


| | |
|---|---|
| sampleRate | the sample rate must be a value between 0 and 100. A value of 0 means no RUM event will be sent, 100 means all sessions will be kept. |


### setTelemetrySampleRate

> fun [setTelemetrySampleRate](RumConfiguration.Builder#setTelemetrySampleRate)(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the sample rate for Internal Telemetry (info related to the work of the SDK internals). Default value is 20.

###### Parameters


| | |
|---|---|
| sampleRate | the sample rate must be a value between 0 and 100. A value of 0 means no telemetry will be sent, 100 means all telemetry will be kept. |


### setViewEventMapper

> fun [setViewEventMapper](RumConfiguration.Builder#setViewEventMapper)(eventMapper: [ViewEventMapper](ViewEventMapper)): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the [ViewEventMapper](ViewEventMapper) for the RUM ViewEvent. You can use this interface implementation to modify the ViewEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the [ViewEventMapper](ViewEventMapper) implementation. |


### setVitalsUpdateFrequency

> fun [setVitalsUpdateFrequency](RumConfiguration.Builder#setVitalsUpdateFrequency)(frequency: [VitalsUpdateFrequency](VitalsUpdateFrequency)): [RumConfiguration.Builder](RumConfiguration.Builder)

Allows to specify the frequency at which to update the mobile vitals data provided in the RUM ViewEvent.

###### Parameters


| | |
|---|---|
| frequency | as [VitalsUpdateFrequency](VitalsUpdateFrequency) |

###### See also

| |
|---|
| [VitalsUpdateFrequency](VitalsUpdateFrequency) |


### trackBackgroundEvents

> fun [trackBackgroundEvents](RumConfiguration.Builder#trackBackgroundEvents)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Enables/Disables tracking RUM event when no Activity is in foreground.

By default, background events are not tracked. Enabling this feature might increase the number of sessions tracked and impact your billing.

###### Parameters


| | |
|---|---|
| enabled | whether background events should be tracked in RUM. |


### trackFrustrations

> fun [trackFrustrations](RumConfiguration.Builder#trackFrustrations)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Enables/Disables tracking of frustration signals.

By default frustration signals are tracked. Currently the SDK supports detecting error taps which occur when an error follows a user action tap.

###### Parameters


| | |
|---|---|
| enabled | whether frustration signals should be tracked in RUM. |


### trackLongTasks


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [trackLongTasks](RumConfiguration.Builder#trackLongTasks)(longTaskThresholdMs: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = RumFeature.DEFAULT_LONG_TASK_THRESHOLD_MS): [RumConfiguration.Builder](RumConfiguration.Builder)

Enable long operations on the main thread to be tracked automatically. Any long running operation on the main thread will appear as Long Tasks in Datadog RUM Explorer

###### Parameters


| | |
|---|---|
| longTaskThresholdMs | the threshold in milliseconds above which a task running on the Main thread [Looper](https://developer.android.com/reference/kotlin/android/os/Looper.html) is considered as a long task (default 100ms). Setting a value less than or equal to 0 disables the long task tracking |


### trackNonFatalAnrs

> fun [trackNonFatalAnrs](RumConfiguration.Builder#trackNonFatalAnrs)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Enable tracking of non-fatal ANRs. This is enabled by default on Android API 29 and below, and disabled by default on Android API 30 and above. Android API 30+ has a capability to report fatal ANRs (always enabled). Please note, that tracking non-fatal ANRs is using Watchdog thread approach, which can be noisy, and also leads to ANR duplication on Android 30+ if fatal ANR happened, because Watchdog thread approach cannot categorize ANR as fatal or non-fatal.

###### Parameters


| | |
|---|---|
| enabled | whether tracking of non-fatal ANRs is enabled or not. |


### trackUserInteractions


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [trackUserInteractions](RumConfiguration.Builder#trackUserInteractions)(touchTargetExtraAttributesProviders: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[ViewAttributesProvider](ViewAttributesProvider)&gt; = emptyArray(), interactionPredicate: [InteractionPredicate](InteractionPredicate) = NoOpInteractionPredicate()): [RumConfiguration.Builder](RumConfiguration.Builder)

Enable the user interaction automatic tracker. By enabling this feature the SDK will intercept UI interaction events (e.g.: taps, scrolls, swipes) and automatically send those as RUM UserActions for you.

###### Parameters


| | |
|---|---|
| touchTargetExtraAttributesProviders | an array with your own implementation of the target attributes provider. |
| interactionPredicate | an interface to provide custom values for the actions events properties. |

###### See also

| |
|---|
| [ViewAttributesProvider](ViewAttributesProvider) |
| [InteractionPredicate](InteractionPredicate) |


### useCustomEndpoint

> fun [useCustomEndpoint](RumConfiguration.Builder#useCustomEndpoint)(endpoint: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [RumConfiguration.Builder](RumConfiguration.Builder)

Let the RUM feature target a custom server.


### useViewTrackingStrategy

> fun [useViewTrackingStrategy](RumConfiguration.Builder#useViewTrackingStrategy)(strategy: [ViewTrackingStrategy](ViewTrackingStrategy)?): [RumConfiguration.Builder](RumConfiguration.Builder)

Sets the automatic view tracking strategy used by the SDK. By default [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy) will be used.

###### Parameters


| | |
|---|---|
| strategy | as the [ViewTrackingStrategy](ViewTrackingStrategy) Note: If null is passed, the RUM Monitor will let you handle View events manually. This means that you should call [RumMonitor.startView](RumMonitor) and [RumMonitor.stopView](RumMonitor) yourself. A view should be started when it becomes visible and interactive (equivalent to `onResume`) and be stopped when it's paused (equivalent to `onPause`). |

###### See also

| |
|---|
| [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy) |
| [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy) |
| [MixedViewTrackingStrategy](MixedViewTrackingStrategy) |
| [NavigationViewTrackingStrategy](NavigationViewTrackingStrategy) |

