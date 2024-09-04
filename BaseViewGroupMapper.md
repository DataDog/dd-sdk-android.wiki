
> open class [BaseViewGroupMapper](BaseViewGroupMapper)&lt;[T](BaseViewGroupMapper) : [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html)&gt;(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper) : [BaseAsyncBackgroundWireframeMapper](BaseAsyncBackgroundWireframeMapper)&lt;[T](BaseViewGroupMapper)&gt; , TraverseAllChildrenMapper&lt;[T](BaseViewGroupMapper)&gt; 

A basic abstract WireframeMapper to extend when mapping [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) implementations.

This class extends both [BaseAsyncBackgroundWireframeMapper](BaseAsyncBackgroundWireframeMapper) and TraverseAllChildrenMapper, ensuring that all children of the [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) will be mapped by the relevant mappers.

#### Parameters


| | |
|---|---|
| T | the type of the [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) to map |
| viewIdentifierResolver | the ViewIdentifierResolver (to resolve a view or children stable id) |
| colorStringFormatter | the ColorStringFormatter to transform Color into HTML hex strings |
| viewBoundsResolver | the ViewBoundsResolver to get a view boundaries in density independent units |
| drawableToColorMapper | the DrawableToColorMapper to convert a background drawable into a solid color |

## Constructors

### BaseViewGroupMapper

constructor(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper)

###### Parameters


| | |
|---|---|
| T | the type of the [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) to map |
| viewIdentifierResolver | the ViewIdentifierResolver (to resolve a view or children stable id) |
| colorStringFormatter | the ColorStringFormatter to transform Color into HTML hex strings |
| viewBoundsResolver | the ViewBoundsResolver to get a view boundaries in density independent units |
| drawableToColorMapper | the DrawableToColorMapper to convert a background drawable into a solid color |

