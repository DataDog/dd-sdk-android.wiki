
> class [Builder](Logger.Builder)@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)constructor(sdkCore: SdkCore = Datadog.getInstance())

A Builder class for a [Logger](Logger).

#### Parameters


| | |
|---|---|
| sdkCore | SDK instance to bind to. If not provided, default instance will be used. |

## Constructors

### Builder


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(sdkCore: SdkCore = Datadog.getInstance())

###### Parameters


| | |
|---|---|
| sdkCore | SDK instance to bind to. If not provided, default instance will be used. |

## Functions

### build

> fun [build](Logger.Builder#build)(): [Logger](Logger)

Builds a [Logger](Logger) based on the current state of this Builder.


### setBundleWithRumEnabled

> fun [setBundleWithRumEnabled](Logger.Builder#setBundleWithRumEnabled)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Logger.Builder](Logger.Builder)

Enables the logs bundling with the current active View. If this feature is enabled all the logs from this moment on will be bundled with the current view information and you will be able to see all the logs sent during a specific view in the Rum Explorer.

###### Parameters


| | |
|---|---|
| enabled | true by default |


### setBundleWithTraceEnabled

> fun [setBundleWithTraceEnabled](Logger.Builder#setBundleWithTraceEnabled)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Logger.Builder](Logger.Builder)

Enables the logs bundling with the current active trace. If this feature is enabled all the logs from this moment on will be bundled with the current trace and you will be able to see all the logs sent during a specific trace.

###### Parameters


| | |
|---|---|
| enabled | true by default |


### setLogcatLogsEnabled

> fun [setLogcatLogsEnabled](Logger.Builder#setLogcatLogsEnabled)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Logger.Builder](Logger.Builder)

Enables your logs to be duplicated in LogCat.

###### Parameters


| | |
|---|---|
| enabled | false by default |


### setName

> fun [setName](Logger.Builder#setName)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Logger.Builder](Logger.Builder)

Sets the logger name that will appear in your logs when a throwable is attached.

###### Parameters


| | |
|---|---|
| name | the logger custom name (default = application package name) |


### setNetworkInfoEnabled

> fun [setNetworkInfoEnabled](Logger.Builder#setNetworkInfoEnabled)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Logger.Builder](Logger.Builder)

Enables network information to be automatically added in your logs.

###### Parameters


| | |
|---|---|
| enabled | false by default |


### setRemoteLogThreshold

> fun [setRemoteLogThreshold](Logger.Builder#setRemoteLogThreshold)(minLogThreshold: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Logger.Builder](Logger.Builder)

Sets a minimum threshold (priority) for the log to be sent to the Datadog servers. If log priority is below this one, then it won't be sent. Default value is -1 (allow all).

###### Parameters


| | |
|---|---|
| minLogThreshold | Minimum log threshold to be sent to the Datadog servers. |


### setRemoteSampleRate

> fun [setRemoteSampleRate](Logger.Builder#setRemoteSampleRate)(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)): [Logger.Builder](Logger.Builder)

Sets the sample rate for this Logger.

###### Parameters


| | |
|---|---|
| sampleRate | the sample rate, in percent. A value of `30` means we'll send 30% of the logs. If value is `0`, no logs will be sent to Datadog. Default is 100.0 (ie: all logs are sent). |


### setService

> fun [setService](Logger.Builder#setService)(service: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Logger.Builder](Logger.Builder)

Sets the service name that will appear in your logs.

###### Parameters


| | |
|---|---|
| service | the service name (default = application package name) |

