
> open class [AcceptAllActivities](AcceptAllActivities) : ComponentPredicate&lt;[Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)&gt; 

A predefined ComponentPredicate which accepts all [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html) to be tracked as a RUM View event. This is the default behaviour for the ActivityViewTrackingStrategy.

## Constructors

### AcceptAllActivities

constructor()

## Functions

### accept

> open override fun [accept](AcceptAllActivities#accept)(component: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### equals

open operator override fun [equals](AcceptAllActivities#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### getViewName

> open override fun [getViewName](AcceptAllActivities#getViewName)(component: [Activity](https://developer.android.com/reference/kotlin/android/app/Activity.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?


### hashCode

> open override fun [hashCode](AcceptAllActivities#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

