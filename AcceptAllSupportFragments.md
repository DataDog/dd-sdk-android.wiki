
> open class [AcceptAllSupportFragments](AcceptAllSupportFragments) : ComponentPredicate&lt;[Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)&gt; 

A predefined ComponentPredicate which accepts all [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html) to be tracked as RUM View event. This is the default behaviour of the FragmentViewTrackingStrategy.

## Constructors

### AcceptAllSupportFragments

constructor()

## Functions

### accept

> open override fun [accept](AcceptAllSupportFragments#accept)(component: [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### equals

open operator override fun [equals](AcceptAllSupportFragments#equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### getViewName

> open override fun [getViewName](AcceptAllSupportFragments#getViewName)(component: [Fragment](https://developer.android.com/reference/kotlin/androidx/fragment/app/Fragment.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?


### hashCode

> open override fun [hashCode](AcceptAllSupportFragments#hashCode)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

