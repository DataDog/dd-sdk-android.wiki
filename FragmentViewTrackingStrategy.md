
> class [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy) : [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy), ViewTrackingStrategy

A ViewTrackingStrategy that will track [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)s as RUM Views.

Each fragment's lifecycle will be monitored to start and stop RUM Views when relevant.

**Note**: This version of the [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy) is compatible with the AndroidX Compat Library.

## Constructors

### FragmentViewTrackingStrategy


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(trackArguments: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), supportFragmentComponentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)&gt; = AcceptAllSupportFragments(), defaultFragmentComponentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[Fragment](https://developer.android.com/reference/kotlin/android/app/Fragment.html)&gt; = AcceptAllDefaultFragment())

Creates instance of [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy).

###### Parameters


| | |
|---|---|
| trackArguments | whether we track Fragment arguments |
| supportFragmentComponentPredicate | to accept the Androidx Fragments that will be taken into account as valid RUM View events. |
| defaultFragmentComponentPredicate | to accept the default Android Fragments that will be taken into account as valid RUM View events. |

## Functions

### equals

open operator override fun [equals](FragmentViewTrackingStrategy#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### hashCode

> open override fun [hashCode](FragmentViewTrackingStrategy#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### onActivityStarted


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStarted](FragmentViewTrackingStrategy#onActivityStarted)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityStopped


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStopped](FragmentViewTrackingStrategy#onActivityStopped)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))

