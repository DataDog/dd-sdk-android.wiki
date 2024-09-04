
> interface [ViewAttributesProvider](ViewAttributesProvider)

Provides the extra attributes for the  as Map<String,Any?>.

## Functions

### extractAttributes

abstract fun [extractAttributes](ViewAttributesProvider#extractAttributes)(view: [View](https://developer.android.com/reference/kotlin/android/view/View.html), attributes: [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;)

Add extra attributes to the default attributes Map.

###### Parameters


| | |
|---|---|
| view | the [View](https://developer.android.com/reference/kotlin/android/view/View.html). |
| attributes | the default attributes Map. Usually this contains some default attributes which are determined and added by the SDK. Please make sure you do not override any of these reserved attributes. |

###### See also

| |
|---|
| RumAttributes.TAG_TARGET_RESOURCE_ID |
| RumAttributes.TAG_TARGET_CLASS_NAME |

