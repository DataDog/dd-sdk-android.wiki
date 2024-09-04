
> class [NavigationViewTrackingStrategy](NavigationViewTrackingStrategy)(@[IdRes](https://developer.android.com/reference/kotlin/androidx/annotation/IdRes.html)navigationViewId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), trackArguments: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), componentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)&gt; = AcceptAllNavDestinations()) : [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy), ViewTrackingStrategy, [NavController.OnDestinationChangedListener](https://developer.android.com/reference/kotlin/androidx/navigation/NavController.OnDestinationChangedListener.html)

A ViewTrackingStrategy that will track [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)s within a NavigationHost as RUM Views.

#### Parameters


| | |
|---|---|
| navigationViewId | the id of the NavHost view within the hosting [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html). |
| trackArguments | whether to track navigation arguments |
| componentPredicate | the predicate to keep/discard/rename the tracked [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)s |

## Constructors

### NavigationViewTrackingStrategy

constructor(@[IdRes](https://developer.android.com/reference/kotlin/androidx/annotation/IdRes.html)navigationViewId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), trackArguments: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), componentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)&gt; = AcceptAllNavDestinations())

###### Parameters


| | |
|---|---|
| navigationViewId | the id of the NavHost view within the hosting [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html). |
| trackArguments | whether to track navigation arguments |
| componentPredicate | the predicate to keep/discard/rename the tracked [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)s |

## Functions

### onActivityPaused


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityPaused](NavigationViewTrackingStrategy#onActivityPaused)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityStarted


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStarted](NavigationViewTrackingStrategy#onActivityStarted)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityStopped


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStopped](NavigationViewTrackingStrategy#onActivityStopped)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onDestinationChanged

> open override fun [onDestinationChanged](NavigationViewTrackingStrategy#onDestinationChanged)(controller: [NavController](https://developer.android.com/reference/kotlin/androidx/navigation/NavController.html), destination: [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html), arguments: [Bundle](https://developer.android.com/reference/kotlin/android/os/Bundle.html)?)


### startTracking

> fun [startTracking](NavigationViewTrackingStrategy#startTracking)()

Starts tracking on current activity.

This is automatically called when activity starts. If using static navigation setup, with navigation container in XML layout, there's no need to call it manually. However if using dynamic navigation setup where navigation controller is created programmatically, then this function must be called after navigation controller is injected into view hierarchy. Regardless of the usage, the function always relies on view ID provided with the constructor.

If activity is stopped, the function will return immediately without starting tracking.


### stopTracking

> fun [stopTracking](NavigationViewTrackingStrategy#stopTracking)()

Stops tracking current activity.

This is automatically called when activity stops. If using static navigation setup, with navigation container in XML layout, there's no need to call it manually. Even with dynamic navigation setup where navigation controller is created programmatically, default behavior should be enough. But the function is here in case tracking needs to be managed outside of the default activity lifecycle. In this case note that it's possible to call [startTracking](NavigationViewTrackingStrategy#startTracking) and [stopTracking](NavigationViewTrackingStrategy#stopTracking) multiple times in succession.

If activity is stopped, the function will return immediately.

