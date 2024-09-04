
> data class [MapperTypeWrapper](MapperTypeWrapper)&lt;[T](MapperTypeWrapper) : [View](https://developer.android.com/reference/kotlin/android/view/View.html)&gt;(type: [Class](https://developer.android.com/reference/kotlin/java/lang/Class.html)&lt;[T](MapperTypeWrapper)&gt;, mapper: WireframeMapper&lt;[T](MapperTypeWrapper)&gt;)

A wrapper holding a a WireframeMapper and the type it's associated with.

#### Parameters


| | |
|---|---|
| T | the type of [View](https://developer.android.com/reference/kotlin/android/view/View.html) the mapper can handle |
| type | the [Class](https://developer.android.com/reference/kotlin/java/lang/Class.html) representing the view type |
| mapper | the WireframeMapper |

## Constructors

### MapperTypeWrapper

constructor(type: [Class](https://developer.android.com/reference/kotlin/java/lang/Class.html)&lt;[T](MapperTypeWrapper)&gt;, mapper: WireframeMapper&lt;[T](MapperTypeWrapper)&gt;)

###### Parameters


| | |
|---|---|
| T | the type of [View](https://developer.android.com/reference/kotlin/android/view/View.html) the mapper can handle |
| type | the [Class](https://developer.android.com/reference/kotlin/java/lang/Class.html) representing the view type |
| mapper | the WireframeMapper |

## Functions

### getUnsafeMapper

> fun [getUnsafeMapper](MapperTypeWrapper#getUnsafeMapper)(): WireframeMapper&lt;[View](https://developer.android.com/reference/kotlin/android/view/View.html)&gt;

Returns the mapper unsafely casted to WireframeMapper<View>.


### supportsView

> fun [supportsView](MapperTypeWrapper#supportsView)(view: [View](https://developer.android.com/reference/kotlin/android/view/View.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Checks whether the underlying mapper would support mapping the given view.

###### Return

true if the mapper can take the view as an input

###### Parameters


| | |
|---|---|
| view | the view to map |

