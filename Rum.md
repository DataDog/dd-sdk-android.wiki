
> object [Rum](Rum)

An entry point to Datadog RUM feature.

## Functions

### enable


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [enable](Rum#enable)(rumConfiguration: RumConfiguration, sdkCore: SdkCore = Datadog.getInstance())

Enables a RUM feature based on the configuration provided and registers RUM monitor.

###### Parameters


| | |
|---|---|
| rumConfiguration | Configuration to use for the feature. |
| sdkCore | SDK instance to register feature in. If not provided, default SDK instance will be used. |

