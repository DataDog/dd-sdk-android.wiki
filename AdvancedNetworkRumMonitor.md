
> interface [AdvancedNetworkRumMonitor](AdvancedNetworkRumMonitor)

FOR INTERNAL USAGE ONLY.

## Functions

### addResourceTiming

abstract fun [addResourceTiming](AdvancedNetworkRumMonitor#addResourceTiming)(key: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), timing: [ResourceTiming](ResourceTiming))


### notifyInterceptorInstantiated

abstract fun [notifyInterceptorInstantiated](AdvancedNetworkRumMonitor#notifyInterceptorInstantiated)()


### startResource

abstract fun [startResource](AdvancedNetworkRumMonitor#startResource)(key: ResourceId, method: [RumResourceMethod](RumResourceMethod), url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Notify that a new Resource is being loaded, linked with the [key](AdvancedNetworkRumMonitor#startResource) instance.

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
| [AdvancedNetworkRumMonitor.stopResource](AdvancedNetworkRumMonitor#stopResource) |
| [AdvancedNetworkRumMonitor.stopResourceWithError](AdvancedNetworkRumMonitor#stopResourceWithError) |


### stopResource

abstract fun [stopResource](AdvancedNetworkRumMonitor#stopResource)(key: ResourceId, statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, size: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)?, kind: [RumResourceKind](RumResourceKind), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Stops a previously started Resource, linked with the [key](AdvancedNetworkRumMonitor#stopResource) instance.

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
| [AdvancedNetworkRumMonitor.startResource](AdvancedNetworkRumMonitor#startResource) |
| [AdvancedNetworkRumMonitor.stopResourceWithError](AdvancedNetworkRumMonitor#stopResourceWithError) |


### stopResourceWithError

abstract fun [stopResourceWithError](AdvancedNetworkRumMonitor#stopResourceWithError)(key: ResourceId, statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html), attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Stops a previously started Resource that failed loading, linked with the [key](AdvancedNetworkRumMonitor#stopResourceWithError) instance.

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
| [AdvancedNetworkRumMonitor.startResource](AdvancedNetworkRumMonitor#startResource) |
| [AdvancedNetworkRumMonitor.stopResource](AdvancedNetworkRumMonitor#stopResource) |

abstract fun [stopResourceWithError](AdvancedNetworkRumMonitor#stopResourceWithError)(key: ResourceId, statusCode: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [RumErrorSource](RumErrorSource), stackTrace: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), errorType: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Stops a previously started Resource that failed loading, linked with the [key](AdvancedNetworkRumMonitor#stopResourceWithError) instance by providing the intercepted stacktrace. Note: This method should only be used from hybrid application.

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
| [AdvancedNetworkRumMonitor.startResource](AdvancedNetworkRumMonitor#startResource) |
| [AdvancedNetworkRumMonitor.stopResource](AdvancedNetworkRumMonitor#stopResource) |


### waitForResourceTiming

abstract fun [waitForResourceTiming](AdvancedNetworkRumMonitor#waitForResourceTiming)(key: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html))

