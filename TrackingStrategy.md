
> interface [TrackingStrategy](TrackingStrategy)

The TrackingStrategy interface.

#### Inheritors

| |
|---|
| [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy) |
| ViewTrackingStrategy |

## Functions

### register

abstract fun [register](TrackingStrategy#register)(sdkCore: SdkCore, context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html))

This method will register the tracking strategy to the current Context and SDK instance.

###### Parameters


| | |
|---|---|
| sdkCore | as SdkCore |
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |


### unregister

abstract fun [unregister](TrackingStrategy#unregister)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)?)

This method will unregister the tracking strategy from the current Context.

###### Parameters


| | |
|---|---|
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |

