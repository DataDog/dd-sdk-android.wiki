
> object [Trace](Trace)

An entry point to Datadog Traces feature.

## Functions

### enable


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [enable](Trace#enable)(traceConfiguration: TraceConfiguration, sdkCore: SdkCore = Datadog.getInstance())

Enables a Traces feature based on the configuration provided.

###### Parameters


| | |
|---|---|
| traceConfiguration | Configuration to use for the feature. |
| sdkCore | SDK instance to register feature in. If not provided, default SDK instance will be used. |

