
> interface [ComponentPredicate](ComponentPredicate)&lt;[T](ComponentPredicate)&gt;

Used to decide which Android component of your application should be considered as a RUM View Event instance in a ViewTrackingStrategy.

#### See also

| |
|---|
| FragmentViewTrackingStrategy |
| [ActivityViewTrackingStrategy](ActivityViewTrackingStrategy) |

#### Inheritors

| |
|---|
| [AcceptAllActivities](AcceptAllActivities) |
| [AcceptAllDefaultFragment](AcceptAllDefaultFragment) |
| [AcceptAllNavDestinations](AcceptAllNavDestinations) |
| [AcceptAllSupportFragments](AcceptAllSupportFragments) |

## Functions

### accept

abstract fun [accept](ComponentPredicate#accept)(component: [T](ComponentPredicate)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Decides whether the provided component should be considered as a RUM View. Make sure you are consistent when you validate a component otherwise you may experience some weird behaviours (e.g. by returning true in a first interrogation for a component followed by false in a second interrogation we might alter the data in the in progress View event or we might close the current valid View prematurely).

###### Return

true if you want the component to be tracked as a View, false otherwise

###### Parameters


| | |
|---|---|
| component | a component whose state changed |


### getViewName

abstract fun [getViewName](ComponentPredicate#getViewName)(component: [T](ComponentPredicate)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

Sets a custom name for the tracked RUM View.

###### Return

the name to use for this view (if null or blank, the default will be used)

