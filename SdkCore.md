
> interface [SdkCore](SdkCore)

SdkCore is the entry point to register Datadog features to the core registry.

#### Inheritors

| |
|---|
| FeatureSdkCore |

## Properties

### name

abstract val [name](SdkCore#name): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Name of the current SDK instance.


### service

abstract val [service](SdkCore#service): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Name of the service (given during the SDK initialization, otherwise package name is used).


### time

abstract val [time](SdkCore#time): TimeInfo

The current time (both device and server).

## Functions

### addUserProperties


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [addUserProperties](SdkCore#addUserProperties)(extraInfo: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Sets additional information on the UserInfo object

If properties had originally been set with [SdkCore.setUserInfo](SdkCore#setUserInfo), they will be preserved. In the event of a conflict on key, the new property will prevail.

###### Parameters


| | |
|---|---|
| extraInfo | additional information. An extra information can be nested up to 8 levels deep. Keys using more than 8 levels will be sanitized by SDK. |


### clearAllData


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [clearAllData](SdkCore#clearAllData)()

Clears all unsent data in all registered features.


### setTrackingConsent


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [setTrackingConsent](SdkCore#setTrackingConsent)(consent: TrackingConsent)

Sets the tracking consent regarding the data collection for this instance of the Datadog SDK.

###### Parameters


| | |
|---|---|
| consent | which can take one of the values (TrackingConsent.PENDING, TrackingConsent.GRANTED, TrackingConsent.NOT_GRANTED) |


### setUserInfo


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [setUserInfo](SdkCore#setUserInfo)(id: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, email: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, extraInfo: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sets the user information.

###### Parameters


| | |
|---|---|
| id | (nullable) a unique user identifier (relevant to your business domain) |
| name | (nullable) the user name or alias |
| email | (nullable) the user email |
| extraInfo | additional information. An extra information can be nested up to 8 levels deep. Keys using more than 8 levels will be sanitized by SDK. |

