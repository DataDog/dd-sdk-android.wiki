
> interface [Feature](Feature)

Interface to be implemented by the feature, which doesn't require any storage, to be registered with SdkCore.

#### Inheritors

| |
|---|
| StorageBackedFeature |

## Types

[Feature.Companion](Feature.Companion)

## Properties

### name

abstract val [name](Feature#name): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Name of the feature.

## Functions

### onInitialize

abstract fun [onInitialize](Feature#onInitialize)(appContext: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html))

This method is called during feature initialization. At this stage feature should setup itself.

###### Parameters


| | |
|---|---|
| appContext | Application context. |


### onStop

abstract fun [onStop](Feature#onStop)()

This method is called during feature de-initialization. At this stage feature should stop itself and release resources held.

