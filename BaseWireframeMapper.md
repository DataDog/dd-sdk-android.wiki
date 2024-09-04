
> abstract class [BaseWireframeMapper](BaseWireframeMapper)&lt;in [T](BaseWireframeMapper) : [View](https://developer.android.com/reference/kotlin/android/view/View.html)&gt;(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper) : WireframeMapper&lt;[T](BaseWireframeMapper)&gt; 

A basic abstract WireframeMapper that provides some helpful utilities.

It provides functions to:

- 
   resolve a stable id for any [View](https://developer.android.com/reference/kotlin/android/view/View.html)
- 
   converts a [Drawable](https://developer.android.com/reference/kotlin/android/graphics/drawable/Drawable.html) into a MobileSegment.ShapeStyle

#### Parameters


| | |
|---|---|
| T | the type of the [View](https://developer.android.com/reference/kotlin/android/view/View.html) to map |

#### Inheritors

| |
|---|
| [BaseAsyncBackgroundWireframeMapper](BaseAsyncBackgroundWireframeMapper) |

## Constructors

### BaseWireframeMapper

constructor(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper)

###### Parameters


| | |
|---|---|
| T | the type of the [View](https://developer.android.com/reference/kotlin/android/view/View.html) to map |

