
> data class [DatadogContext](DatadogContext)(val site: [DatadogSite](DatadogSite), val clientToken: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val service: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val env: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val version: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val variant: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val source: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val sdkVersion: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val time: TimeInfo, val processInfo: ProcessInfo, val networkInfo: NetworkInfo, val deviceInfo: DeviceInfo, val userInfo: UserInfo, val trackingConsent: TrackingConsent, val appBuildId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val featuresContext: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;&gt;)

Contains system information, as well as user-specific and feature specific context info.

## Constructors

### DatadogContext

constructor(site: [DatadogSite](DatadogSite), clientToken: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), service: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), env: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), version: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), variant: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), source: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), sdkVersion: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), time: TimeInfo, processInfo: ProcessInfo, networkInfo: NetworkInfo, deviceInfo: DeviceInfo, userInfo: UserInfo, trackingConsent: TrackingConsent, appBuildId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, featuresContext: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;&gt;)

## Properties

### appBuildId

> val [appBuildId](DatadogContext#appBuildId): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?


### clientToken

> val [clientToken](DatadogContext#clientToken): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### deviceInfo

> val [deviceInfo](DatadogContext#deviceInfo): DeviceInfo


### env

> val [env](DatadogContext#env): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### featuresContext

> val [featuresContext](DatadogContext#featuresContext): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;&gt;


### networkInfo

> val [networkInfo](DatadogContext#networkInfo): NetworkInfo


### processInfo

> val [processInfo](DatadogContext#processInfo): ProcessInfo


### sdkVersion

> val [sdkVersion](DatadogContext#sdkVersion): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### service

> val [service](DatadogContext#service): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### site

> val [site](DatadogContext#site): [DatadogSite](DatadogSite)


### source

> val [source](DatadogContext#source): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### time

> val [time](DatadogContext#time): TimeInfo


### trackingConsent

> val [trackingConsent](DatadogContext#trackingConsent): TrackingConsent


### userInfo

> val [userInfo](DatadogContext#userInfo): UserInfo


### variant

> val [variant](DatadogContext#variant): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### version

> val [version](DatadogContext#version): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

