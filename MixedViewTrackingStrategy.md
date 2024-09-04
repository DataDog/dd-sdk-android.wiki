
> class [MixedViewTrackingStrategy](MixedViewTrackingStrategy) : [ActivityLifecycleTrackingStrategy](ActivityLifecycleTrackingStrategy), ViewTrackingStrategy

A ViewTrackingStrategy that will track [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) and [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html) as RUM View Events. This strategy will apply both the [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy) and the [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy) and will remain for you to decide whether to exclude some activities or fragments from tracking by providing an implementation for the right predicate in the constructor arguments.

#### Parameters


| | |
|---|---|
| activityViewTrackingStrategy | Strategy to track Activities. |
| fragmentViewTrackingStrategy | Strategy to track Fragments. |

#### See also

| |
|---|
| [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy) |
| [FragmentViewTrackingStrategy](FragmentViewTrackingStrategy) | **Note**: This version of the [MixedViewTrackingStrategy](MixedViewTrackingStrategy) is compatible with the AndroidX Compat Library. |

## Constructors

### MixedViewTrackingStrategy


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(trackExtras: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), componentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)&gt; = AcceptAllActivities(), supportFragmentComponentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)&gt; = AcceptAllSupportFragments(), defaultFragmentComponentPredicate: [ComponentPredicate](ComponentPredicate)&lt;[Fragment](https://developer.android.com/reference/kotlin/android/app/Fragment.html)&gt; = AcceptAllDefaultFragment())

## Functions

### equals

open operator override fun [equals](MixedViewTrackingStrategy#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### hashCode

> open override fun [hashCode](MixedViewTrackingStrategy#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### register

> open override fun [register](MixedViewTrackingStrategy#register)(sdkCore: SdkCore, context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html))

This method will register the tracking strategy to the current Context and SDK instance.

###### Parameters


| | |
|---|---|
| sdkCore | as SdkCore |
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |


### unregister

> open override fun [unregister](MixedViewTrackingStrategy#unregister)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)?)

This method will unregister the tracking strategy from the current Context.

###### Parameters


| | |
|---|---|
| context | as [Context](https://developer.android.com/reference/kotlin/android/content/Context.html) |

