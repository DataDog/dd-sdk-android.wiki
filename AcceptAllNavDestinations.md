
> open class [AcceptAllNavDestinations](AcceptAllNavDestinations) : ComponentPredicate&lt;[NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)&gt; 

A predefined ComponentPredicate which accepts all [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html) to be tracked as a RUM View event. This is the default behaviour for the NavigationViewTrackingStrategy.

## Constructors

### AcceptAllNavDestinations

constructor()

## Functions

### accept

> open override fun [accept](AcceptAllNavDestinations#accept)(component: [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### equals

open operator override fun [equals](AcceptAllNavDestinations#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### getViewName

> open override fun [getViewName](AcceptAllNavDestinations#getViewName)(component: [NavDestination](https://developer.android.com/reference/kotlin/androidx/navigation/NavDestination.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?


### hashCode

> open override fun [hashCode](AcceptAllNavDestinations#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

