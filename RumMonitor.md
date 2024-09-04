
> interface [RumMonitor](RumMonitor)

A class enabling Datadog RUM features.

It allows you to record User events that can be explored and analyzed in Datadog Dashboards.

You can only have one active RumMonitor, and should retrieve it from the [GlobalRumMonitor](GlobalRumMonitor) object.

## Properties

### debug

abstract var [debug](RumMonitor#debug): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Utility setting to inspect the active RUM View. If set, a debugging outline will be displayed on top of the application, describing the name of the active RUM View in the default SDK instance (if any). May be used to debug issues with RUM instrumentation in your app.

Default value is `false`.

## Functions

### _getInternal

abstract fun [_getInternal](RumMonitor#_getInternal)(): _RumInternalProxy?

For Datadog internal use only.

###### See also

| |
|---|
| _RumInternalProxy |


### addAction

abstract fun [addAction](RumMonitor#addAction)(type: [RumActionType](RumActionType), name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Notifies that an action happened. This is used to track discrete actions (e.g.: tap).

###### Parameters


| | |
|---|---|
| type | the action type |
| name | the action identifier |
| attributes | additional custom attributes to attach to the action. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.startAction](RumMonitor#startAction) |
| [RumMonitor.stopAction](RumMonitor#stopAction) |


### addAttribute

abstract fun [addAttribute](RumMonitor#addAttribute)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?)

Adds a global attribute to all future RUM events.

###### Parameters


| | |
|---|---|
| key | the attribute key (non null) |
| value | the attribute value (or null) |


### addError

abstract fun [addError](RumMonitor#addError)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)?, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Notifies that an error occurred in the active View.

###### Parameters


| | |
|---|---|
| message | a message explaining the error |
| source | the source of the error |
| throwable | the throwable |
| attributes | additional custom attributes to attach to the error. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. Users that want to supply a custom fingerprint for this error can add a value under the key [RumAttributes.ERROR_FINGERPRINT](RumAttributes) |


### addErrorWithStacktrace

abstract fun [addErrorWithStacktrace](RumMonitor#addErrorWithStacktrace)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), stacktrace: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Notifies that an error occurred in the active View.

This method is meant for non-native or cross platform frameworks (such as React Native or Flutter) to send error information to Datadog. Although it can be used directly, it is recommended to pass a Throwable instead.

###### Parameters


| | |
|---|---|
| message | a message explaining the error |
| source | the source of the error |
| stacktrace | the error stacktrace information |
| attributes | additional custom attributes to attach to the error. Users that want to supply a custom fingerprint for this error can add a value under the key [RumAttributes.ERROR_FINGERPRINT](RumAttributes) |


### addFeatureFlagEvaluation

abstract fun [addFeatureFlagEvaluation](RumMonitor#addFeatureFlagEvaluation)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html))

Adds result of evaluating a feature flag to the view. Feature flag evaluations are local to the active view and are cleared when the view is stopped. If you need to submit more than one feature flag evaluation at the same time, consider using the [addFeatureFlagEvaluations](RumMonitor#addFeatureFlagEvaluations) method instead.

###### Parameters


| | |
|---|---|
| name | the name of the feature flag |
| value | the value the feature flag evaluated to |


### addFeatureFlagEvaluations

abstract fun [addFeatureFlagEvaluations](RumMonitor#addFeatureFlagEvaluations)(featureFlags: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;)

Adds result of evaluating a set of feature flag to the view. Feature flag evaluations are local to the active view and are cleared when the view is stopped.

###### Parameters


| | |
|---|---|
| featureFlags | the map of feature flags |


### addTiming

abstract fun [addTiming](RumMonitor#addTiming)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Adds a specific timing in the active View. The timing duration will be computed as the difference between the time the View was started and the time this function was called.

###### Parameters


| | |
|---|---|
| name | the name of the new custom timing attribute. Timings can be nested up to 8 levels deep. Names using more than 8 levels will be sanitized by SDK. |


### clearAttributes

abstract fun [clearAttributes](RumMonitor#clearAttributes)()

Clear all the global attributes added to this monitor.


### getAttributes

abstract fun [getAttributes](RumMonitor#getAttributes)(): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;

###### Return

the global attributes added to this monitor


### getCurrentSessionId

abstract fun [getCurrentSessionId](RumMonitor#getCurrentSessionId)(callback: ([String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html))

Get the current active session ID. The session ID will be null if no session is active or if the session has been sampled out.

This method uses an asynchronous callback to ensure all pending RUM events have been processed up to the moment of the call.

###### Parameters


| | |
|---|---|
| callback | the callback to be invoked with the current session id. |


### removeAttribute

abstract fun [removeAttribute](RumMonitor#removeAttribute)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Removes a global attribute from all future RUM events.

###### Parameters


| | |
|---|---|
| key | the attribute key (non null) |


### startAction

abstract fun [startAction](RumMonitor#startAction)(type: [RumActionType](RumActionType), name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Notifies that an action started. This is used to track long running actions (e.g.: scroll). Such an action must be stopped with [stopAction](RumMonitor#stopAction), and will be stopped automatically if it lasts more than 10 seconds.

###### Parameters


| | |
|---|---|
| type | the action type |
| name | the action identifier |
| attributes | additional custom attributes to attach to the action. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.stopAction](RumMonitor#stopAction) |
| [RumMonitor.addAction](RumMonitor#addAction) |


### startResource

abstract fun [startResource](RumMonitor#startResource)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), method: RumResourceMethod, url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Notify that a new Resource is being loaded, linked with the [key](RumMonitor#startResource) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the resource being loaded (usually your request or network call instance). |
| method | the method used to load the resource (E.g., for network: &quot;GET&quot; or &quot;POST&quot;) |
| url | the url or local path of the resource being loaded |
| attributes | additional custom attributes to attach to the resource. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.stopResource](RumMonitor#stopResource) |
| [RumMonitor.stopResourceWithError](RumMonitor#stopResourceWithError) |

abstract fun [~~startResource~~](RumMonitor#startResource)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), method: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

---

##### Deprecated

This method is deprecated and will be removed in the future versions. Use `startResource` method which takes `RumHttpMethod` as `method` parameter instead.

---

Notify that a new Resource is being loaded, linked with the [key](RumMonitor#startResource) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the resource being loaded (usually your request or network call instance). |
| method | the method used to load the resource (E.g., for network: &quot;GET&quot; or &quot;POST&quot;) |
| url | the url or local path of the resource being loaded |
| attributes | additional custom attributes to attach to the resource. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.stopResource](RumMonitor#stopResource) |
| [RumMonitor.stopResourceWithError](RumMonitor#stopResourceWithError) |


### startView

abstract fun [startView](RumMonitor#startView)(key: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Notifies that a View is being shown to the user, linked with the [key](RumMonitor#startView) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the active view (usually your [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) or [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html) instance). |
| name | the name of the view (usually your [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) or [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html) full class name) |
| attributes | additional custom attributes to attach to the view. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.stopView](RumMonitor#stopView) |


### stopAction

abstract fun [stopAction](RumMonitor#stopAction)(type: [RumActionType](RumActionType), name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Notifies that an action stopped, and update the action's type and name. This is used to stop tracking long running actions (e.g.: scroll), started with [startAction](RumMonitor#startAction).

###### Parameters


| | |
|---|---|
| type | the action type (overriding the last started action) |
| name | the action identifier (overriding the last started action) |
| attributes | additional custom attributes to attach to the action. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.addAction](RumMonitor#addAction) |
| [RumMonitor.startAction](RumMonitor#startAction) |


### stopResource

abstract fun [stopResource](RumMonitor#stopResource)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, size: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)?, kind: RumResourceKind, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Stops a previously started Resource, linked with the [key](RumMonitor#stopResource) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the active view (usually your request or network call instance). |
| statusCode | the status code of the resource (if any) |
| size | the size of the resource, in bytes |
| kind | the type of resource loaded |
| attributes | additional custom attributes to attach to the resource. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.startResource](RumMonitor#startResource) |
| [RumMonitor.stopResourceWithError](RumMonitor#stopResourceWithError) |


### stopResourceWithError

abstract fun [stopResourceWithError](RumMonitor#stopResourceWithError)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Stops a previously started Resource that failed loading, linked with the [key](RumMonitor#stopResourceWithError) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the active view (usually your request or network call instance). |
| statusCode | the status code of the resource (if any) |
| message | a message explaining the error |
| source | the source of the error |
| throwable | the throwable |
| attributes | additional custom attributes to attach to the error. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. Users that want to supply a custom fingerprint for this error can add a value under the key [RumAttributes.ERROR_FINGERPRINT](RumAttributes) |

###### See also

| |
|---|
| [RumMonitor.startResource](RumMonitor#startResource) |
| [RumMonitor.stopResource](RumMonitor#stopResource) |

abstract fun [stopResourceWithError](RumMonitor#stopResourceWithError)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), stackTrace: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), errorType: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Stops a previously started Resource that failed loading, linked with the [key](RumMonitor#stopResourceWithError) instance by providing the intercepted stacktrace. Note: This method should only be used from hybrid application.

###### Parameters


| | |
|---|---|
| key | the instance that represents the active view (usually your request or network call instance). |
| statusCode | the status code of the resource (if any) |
| message | a message explaining the error |
| source | the source of the error |
| stackTrace | the error stacktrace |
| errorType | the type of the error. Usually it should be the canonical name of the of the Exception class. |
| attributes | additional custom attributes to attach to the error. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. Users that want to supply a custom fingerprint for this error can add a value under the key [RumAttributes.ERROR_FINGERPRINT](RumAttributes) |

###### See also

| |
|---|
| [RumMonitor.startResource](RumMonitor#startResource) |
| [RumMonitor.stopResource](RumMonitor#stopResource) |


### stopSession

abstract fun [stopSession](RumMonitor#stopSession)()

Stops the current session. A new session will start in response to a call to `startView`, `addAction`, or `startAction`. If the session is started because of a call to `addAction`, or `startAction`, the last know view is restarted in the new session.


### stopView

abstract fun [stopView](RumMonitor#stopView)(key: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Stops a previously started View, linked with the [key](RumMonitor#stopView) instance.

###### Parameters


| | |
|---|---|
| key | the instance that represents the active view (usually your [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) or [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html) instance). |
| attributes | additional custom attributes to attach to the view. Attributes can be nested up to 9 levels deep. Keys using more than 9 levels will be sanitized by SDK. |

###### See also

| |
|---|
| [RumMonitor.startView](RumMonitor#startView) |

