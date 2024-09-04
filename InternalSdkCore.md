
> interface [InternalSdkCore](InternalSdkCore) : [FeatureSdkCore](FeatureSdkCore)

FOR INTERNAL USAGE ONLY. THIS INTERFACE CONTENT MAY CHANGE WITHOUT NOTICE.

## Properties

### appStartTimeNs

abstract val [appStartTimeNs](InternalSdkCore#appStartTimeNs): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

Provide the time the application started in nanoseconds from device boot, or our best guess if the actual start time is not available. Note: since the implementation may rely on [System.nanoTime](https://developer.android.com/reference/kotlin/java/lang/System.html#nanotime), this property can only be used to measure elapsed time and is not related to any other notion of system or wall-clock time. The value is the time since VM start.


### firstPartyHostResolver

abstract val [firstPartyHostResolver](InternalSdkCore#firstPartyHostResolver): FirstPartyHostHeaderTypeResolver

Returns an instance of FirstPartyHostHeaderTypeResolver associated with the current SDK instance.


### isDeveloperModeEnabled

abstract val [isDeveloperModeEnabled](InternalSdkCore#isDeveloperModeEnabled): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Shows if core is running in developer mode (some settings are overwritten to simplify debugging during app development).


### lastFatalAnrSent


> @get:[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract val [lastFatalAnrSent](InternalSdkCore#lastFatalAnrSent): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)?

Reads information about last fatal ANR sent.


### lastViewEvent


> @get:[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract val [lastViewEvent](InternalSdkCore#lastViewEvent): JsonObject?

Reads last known RUM view event stored.


### networkInfo

abstract val [networkInfo](InternalSdkCore#networkInfo): [NetworkInfo](NetworkInfo)

Returns current state of network connection.


### rootStorageDir

abstract val [rootStorageDir](InternalSdkCore#rootStorageDir): [File](https://developer.android.com/reference/kotlin/java/io/File.html)?

Root folder for the hosting SDK instance.


### trackingConsent

abstract val [trackingConsent](InternalSdkCore#trackingConsent): TrackingConsent

Current tracking consent.

## Functions

### deleteLastViewEvent


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [deleteLastViewEvent](InternalSdkCore#deleteLastViewEvent)()

Deletes last RUM view event written.


### getAllFeatures

abstract fun [getAllFeatures](InternalSdkCore#getAllFeatures)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[FeatureScope](FeatureScope)&gt;

###### Return

all the registered features.


### getDatadogContext

abstract fun [getDatadogContext](InternalSdkCore#getDatadogContext)(): [DatadogContext](DatadogContext)?

###### Return

the current DatadogContext, or null


### getPersistenceExecutorService


> @[AnyThread](https://developer.android.com/reference/kotlin/androidx/annotation/AnyThread.html)

abstract fun [getPersistenceExecutorService](InternalSdkCore#getPersistenceExecutorService)(): [ExecutorService](https://developer.android.com/reference/kotlin/java/util/concurrent/ExecutorService.html)

Get an executor service for persistence purposes.

###### Return

the persistence executor to use for this SDK


### writeLastFatalAnrSent


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [writeLastFatalAnrSent](InternalSdkCore#writeLastFatalAnrSent)(anrTimestamp: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))

Writes timestamp of the last fatal ANR sent.


### writeLastViewEvent


> @[WorkerThread](https://developer.android.com/reference/kotlin/androidx/annotation/WorkerThread.html)

abstract fun [writeLastViewEvent](InternalSdkCore#writeLastViewEvent)(data: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html))

Writes current RUM view event to the dedicated file for the needs of NDK crash reporting.

###### Parameters


| | |
|---|---|
| data | Serialized RUM view event. |

