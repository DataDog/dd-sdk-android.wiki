
> class [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy)@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)constructor(trackExtras: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), componentPredicate: ComponentPredicate&lt;[Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)&gt; = AcceptAllActivities()) : [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy), ViewTrackingStrategy

A ViewTrackingStrategy that will track [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) as RUM Views.

Each activity's lifecycle will be monitored to start and stop RUM Views when relevant.

#### Parameters


| | |
|---|---|
| trackExtras | whether to track the Activity's Intent information (extra attributes, action, data URI) |
| componentPredicate | to accept the Activities that will be taken into account as valid RUM View events. |

## Constructors

### ActivityViewTrackingStrategy


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(trackExtras: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), componentPredicate: ComponentPredicate&lt;[Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)&gt; = AcceptAllActivities())

###### Parameters


| | |
|---|---|
| trackExtras | whether to track the Activity's Intent information (extra attributes, action, data URI) |
| componentPredicate | to accept the Activities that will be taken into account as valid RUM View events. |

## Functions

### equals

open operator override fun [equals](ActivityViewTrackingStrategy#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### hashCode

> open override fun [hashCode](ActivityViewTrackingStrategy#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### onActivityResumed


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityResumed](ActivityViewTrackingStrategy#onActivityResumed)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))


### onActivityStopped


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> open override fun [onActivityStopped](ActivityViewTrackingStrategy#onActivityStopped)(activity: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html))

