
> object [Datadog](Datadog)

This class initializes the Datadog SDK, and sets up communication with the server.

## Functions

### _internalProxy

> fun [_internalProxy](Datadog#_internalProxy)(instanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null): _InternalProxy

For Datadog internal use only.

###### See also

| |
|---|
| _InternalProxy |


### addUserProperties


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [addUserProperties](Datadog#addUserProperties)(extraInfo: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;, sdkCore: SdkCore = getInstance())

Sets additional information on the UserInfo object

If properties had originally been set with [SdkCore.setUserInfo](Datadog#setUserInfo), they will be preserved. In the event of a conflict on key, the new property will prevail.

###### Parameters


| | |
|---|---|
| extraInfo | additional information. An extra information can be nested up to 8 levels deep. Keys using more than 8 levels will be sanitized by SDK. |
| sdkCore | SDK instance to add user properties. If not provided, default SDK instance will be used. |


### clearAllData


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

> fun [clearAllData](Datadog#clearAllData)(sdkCore: SdkCore = getInstance())

Clears all unsent data in all registered features.

###### Parameters


| | |
|---|---|
| sdkCore | SDK instance to clear the data. If not provided, default SDK instance will be used. |


### getInstance


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [getInstance](Datadog#getInstance)(instanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null): SdkCore

Retrieve the initialized SDK instance attached to the given name, or the default instance if the name is null.

###### Return

the existing instance linked with the given name, or no-op instance if instance with given name is not yet initialized.

###### Parameters


| | |
|---|---|
| instanceName | the name of the instance to retrieve, or null to get the default instance |


### getVerbosity


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [getVerbosity](Datadog#getVerbosity)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

Gets the verbosity of this instance of the Datadog SDK.

Messages with a priority level equal or above the given level will be sent to Android's Logcat.


### initialize


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [initialize](Datadog#initialize)(instanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html), configuration: Configuration, trackingConsent: TrackingConsent): SdkCore?

Initializes a named instance of the Datadog SDK.

###### Return

the initialized SDK instance, or null if something prevents the SDK from being initialized

###### Parameters


| | |
|---|---|
| instanceName | the name of the instance (or null to initialize the default instance). Note that the instance name should be stable across builds. |
| context | your application context |
| configuration | the configuration for the SDK library |
| trackingConsent | as the initial state of the tracking consent flag |

###### See also

| |
|---|
| Configuration |
| TrackingConsent |

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if the env name is using illegal characters and your application is in debug mode otherwise returns null and stops initializing the SDK |


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [initialize](Datadog#initialize)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html), configuration: Configuration, trackingConsent: TrackingConsent): SdkCore?

Initializes the Datadog SDK.

###### Return

the initialized SDK instance, or null if something prevents the SDK from being initialized

###### Parameters


| | |
|---|---|
| context | your application context |
| configuration | the configuration for the SDK library |
| trackingConsent | as the initial state of the tracking consent flag |

###### See also

| |
|---|
| Configuration |
| TrackingConsent |

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if the env name is using illegal characters and your application is in debug mode otherwise returns null and stops initializing the SDK |


### isInitialized


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [isInitialized](Datadog#isInitialized)(instanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Checks if SDK instance with a given name is initialized.

###### Return

whenever the instance with given name is initialized or not.

###### Parameters


| | |
|---|---|
| instanceName | the name of the instance to retrieve, or null to check the default instance |


### setTrackingConsent


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [setTrackingConsent](Datadog#setTrackingConsent)(consent: TrackingConsent, sdkCore: SdkCore = getInstance())

Sets the tracking consent regarding the data collection for this instance of the Datadog SDK.

###### Parameters


| | |
|---|---|
| consent | which can take one of the values (TrackingConsent.PENDING, TrackingConsent.GRANTED, TrackingConsent.NOT_GRANTED) |
| sdkCore | SDK instance to set tracking consent in. If not provided, default SDK instance will be used. |


### setUserInfo


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [setUserInfo](Datadog#setUserInfo)(id: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, email: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, extraInfo: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap(), sdkCore: SdkCore = getInstance())

Sets the user information.

###### Parameters


| | |
|---|---|
| id | (nullable) a unique user identifier (relevant to your business domain) |
| name | (nullable) the user name or alias |
| email | (nullable) the user email |
| extraInfo | additional information. An extra information can be nested up to 8 levels deep. Keys using more than 8 levels will be sanitized by SDK. |
| sdkCore | SDK instance to set user info in. If not provided, default SDK instance will be used. |


### setVerbosity


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [setVerbosity](Datadog#setVerbosity)(level: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))

Sets the verbosity of this instance of the Datadog SDK.

Messages with a priority level equal or above the given level will be sent to Android's Logcat.

###### Parameters


| | |
|---|---|
| level | one of the Android [android.util.Log](https://developer.android.com/reference/kotlin/android/util/Log.html) constants ([android.util.Log.VERBOSE](https://developer.android.com/reference/kotlin/android/util/Log.html#verbose), [android.util.Log.DEBUG](https://developer.android.com/reference/kotlin/android/util/Log.html#debug), [android.util.Log.INFO](https://developer.android.com/reference/kotlin/android/util/Log.html#info), [android.util.Log.WARN](https://developer.android.com/reference/kotlin/android/util/Log.html#warn), [android.util.Log.ERROR](https://developer.android.com/reference/kotlin/android/util/Log.html#error), [android.util.Log.ASSERT](https://developer.android.com/reference/kotlin/android/util/Log.html#assert)). |


### stopInstance


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [stopInstance](Datadog#stopInstance)(instanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null)

Stop the initialized SDK instance attached to the given name, or the default instance if the name is null.

###### Parameters


| | |
|---|---|
| instanceName | the name of the instance to stop, or null to stop the default instance |

