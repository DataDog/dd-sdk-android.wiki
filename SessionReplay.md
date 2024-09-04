
> object [SessionReplay](SessionReplay)

An entry point to Datadog Session Replay feature.

## Functions

### enable


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [enable](SessionReplay#enable)(sessionReplayConfiguration: SessionReplayConfiguration, sdkCore: SdkCore = Datadog.getInstance())

Enables a SessionReplay feature based on the configuration provided.

###### Parameters


| | |
|---|---|
| sessionReplayConfiguration | Configuration to use for the feature. |
| sdkCore | SDK instance to register feature in. If not provided, default SDK instance will be used. |

