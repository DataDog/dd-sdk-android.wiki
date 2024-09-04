
> interface [InteractionPredicate](InteractionPredicate)

Provides custom attributes for the events produced by the user action tracking strategy.

## Functions

### getTargetName

abstract fun [getTargetName](InteractionPredicate#getTargetName)(target: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

Sets a custom name for the intercepted touch target.

###### Return

the name to use for this touch target (if null or blank, the default will be used)

