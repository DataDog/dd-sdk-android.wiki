
> abstract class [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy) : [Application.ActivityLifecycleCallbacks](https://developer.android.com/reference/kotlin/android/app/Application.ActivityLifecycleCallbacks.html), TrackingStrategy

The ActivityLifecycleTrackingStrategy as an [Application.ActivityLifecycleCallbacks](https://developer.android.com/reference/kotlin/android/app/Application.ActivityLifecycleCallbacks.html) based implementation of the TrackingStrategy.

#### Inheritors

| |
|---|
| ActivityViewTrackingStrategy |
| FragmentViewTrackingStrategy |
| MixedViewTrackingStrategy |
| NavigationViewTrackingStrategy |

## Constructors

### ActivityLifecycleTrackingStrategy

constructor()

## Functions

### onActivityCreated


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityCreated](ActivityLifecycleTrackingStrategy#onActivityCreated)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html), savedInstanceState: [Bundle](https://developer.android.com/reference/kotlin/android/os/Bundle.html)?)


### onActivityDestroyed


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityDestroyed](ActivityLifecycleTrackingStrategy#onActivityDestroyed)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityPaused


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityPaused](ActivityLifecycleTrackingStrategy#onActivityPaused)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityResumed


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityResumed](ActivityLifecycleTrackingStrategy#onActivityResumed)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivitySaveInstanceState


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivitySaveInstanceState](ActivityLifecycleTrackingStrategy#onActivitySaveInstanceState)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html), outState: [Bundle](https://developer.android.com/reference/kotlin/android/os/Bundle.html))


### onActivityStarted


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStarted](ActivityLifecycleTrackingStrategy#onActivityStarted)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityStopped


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStopped](ActivityLifecycleTrackingStrategy#onActivityStopped)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### register

> open override fun [register](ActivityLifecycleTrackingStrategy#register)(sdkCore: SdkCore, context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html))

This method will register the tracking strategy to the current Context and SDK instance.

###### Parameters


| | |
|---|---|
| sdkCore | as SdkCore |
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |


### unregister

> open override fun [unregister](ActivityLifecycleTrackingStrategy#unregister)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)?)

This method will unregister the tracking strategy from the current Context.

###### Parameters


| | |
|---|---|
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |

