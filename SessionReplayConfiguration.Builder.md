
> class [Builder](SessionReplayConfiguration.Builder)(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html))

A Builder class for a [SessionReplayConfiguration](SessionReplayConfiguration).

#### Parameters


| | |
|---|---|
| sampleRate | must be a value between 0 and 100. A value of 0 means no session will be recorded, 100 means all sessions will be recorded. |

## Constructors

### Builder

constructor(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html))

###### Parameters


| | |
|---|---|
| sampleRate | must be a value between 0 and 100. A value of 0 means no session will be recorded, 100 means all sessions will be recorded. |

## Functions

### addExtensionSupport

> fun [addExtensionSupport](SessionReplayConfiguration.Builder#addExtensionSupport)(extensionSupport: [ExtensionSupport](ExtensionSupport)): [SessionReplayConfiguration.Builder](SessionReplayConfiguration.Builder)

Adds an extension support implementation. This is mostly used when you want to provide different behaviour of the Session Replay when using other Android UI frameworks than the default ones.

###### See also

| |
|---|
| ExtensionSupport.getLegacyCustomViewMappers |


### build

> fun [build](SessionReplayConfiguration.Builder#build)(): [SessionReplayConfiguration](SessionReplayConfiguration)

Builds a [SessionReplayConfiguration](SessionReplayConfiguration) based on the current state of this Builder.


### setPrivacy

> fun [setPrivacy](SessionReplayConfiguration.Builder#setPrivacy)(privacy: [SessionReplayPrivacy](SessionReplayPrivacy)): [SessionReplayConfiguration.Builder](SessionReplayConfiguration.Builder)

Sets the privacy rule for the Session Replay feature. If not specified all the elements will be masked by default (MASK).

###### See also

| |
|---|
| [SessionReplayPrivacy.ALLOW](SessionReplayPrivacy) |
| [SessionReplayPrivacy.MASK](SessionReplayPrivacy) |
| [SessionReplayPrivacy.MASK_USER_INPUT](SessionReplayPrivacy) |


### useCustomEndpoint

> fun [useCustomEndpoint](SessionReplayConfiguration.Builder#useCustomEndpoint)(endpoint: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [SessionReplayConfiguration.Builder](SessionReplayConfiguration.Builder)

Let the Session Replay target a custom server.

