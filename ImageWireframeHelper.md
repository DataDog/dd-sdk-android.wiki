
> interface [ImageWireframeHelper](ImageWireframeHelper)

A Helper to handle capturing images in Session replay wireframes.

## Types

[ImageWireframeHelper.Companion](ImageWireframeHelper.Companion)

## Functions

### createCompoundDrawableWireframes


> @[UiThread](https://developer.android.com/reference/kotlin/androidx/annotation/UiThread.html)

abstract fun [createCompoundDrawableWireframes](ImageWireframeHelper#createCompoundDrawableWireframes)(textView: [TextView](https://developer.android.com/reference/kotlin/android/widget/TextView.html), mappingContext: [MappingContext](MappingContext), prevWireframeIndex: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), asyncJobStatusCallback: [AsyncJobStatusCallback](AsyncJobStatusCallback)): [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;MobileSegment.Wireframe&gt;

Creates the wireframes for the compound drawables in a [TextView](https://developer.android.com/reference/kotlin/android/widget/TextView.html).

###### Parameters


| |
|---|
|  |


### createImageWireframe

abstract fun [createImageWireframe](ImageWireframeHelper#createImageWireframe)(view: [View](https://developer.android.com/reference/kotlin/android/view/View.html), imagePrivacy: [ImagePrivacy](ImagePrivacy), currentWireframeIndex: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), x: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), y: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), width: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), height: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), usePIIPlaceholder: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), drawable: [Drawable](https://developer.android.com/reference/kotlin/android/graphics/drawable/Drawable.html), asyncJobStatusCallback: [AsyncJobStatusCallback](AsyncJobStatusCallback), clipping: MobileSegment.WireframeClip? = null, shapeStyle: MobileSegment.ShapeStyle? = null, border: MobileSegment.ShapeBorder? = null, prefix: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = DRAWABLE_CHILD_NAME): MobileSegment.Wireframe?

Asks the helper to create an image wireframe, and process the provided drawable in the background.

###### Parameters


| | |
|---|---|
| view | the view owning the drawable |
| imagePrivacy | defines which images should be hidden |
| currentWireframeIndex | the index of the wireframe in the list of wireframes for the view |
| x | the x position of the image |
| y | the y position of the image |
| width | the width of the image |
| height | the width of the image |
| usePIIPlaceholder | whether to replace the image content with a placeholder when we suspect it contains PII |
| drawable | the drawable to capture |
| asyncJobStatusCallback | the callback for the async capture process |
| clipping | the bounds of the image that are actually visible |
| shapeStyle | provides a custom shape (e.g. rounded corners) to the image wireframe |
| border | provides a custom border to the image wireframe |
| prefix | a prefix identifying the drawable in the parent view's context |

