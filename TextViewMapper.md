
> open class [TextViewMapper](TextViewMapper)&lt;in [T](TextViewMapper) : [TextView](https://developer.android.com/reference/kotlin/android/widget/TextView.html)&gt;(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper) : [BaseAsyncBackgroundWireframeMapper](BaseAsyncBackgroundWireframeMapper)&lt;[T](TextViewMapper)&gt; 

A WireframeMapper implementation to map a [TextView](https://developer.android.com/reference/kotlin/android/widget/TextView.html) component.

#### Inheritors

| |
|---|
| [EditTextMapper](EditTextMapper) |

## Constructors

### TextViewMapper

constructor(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper)

## Functions

### map


> @[UiThread](https://developer.android.com/reference/kotlin/androidx/annotation/UiThread.html)

> open override fun [map](TextViewMapper#map)(view: [T](TextViewMapper), mappingContext: [MappingContext](MappingContext), asyncJobStatusCallback: AsyncJobStatusCallback, internalLogger: InternalLogger): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;MobileSegment.Wireframe&gt;

Maps a View to a List<Wireframe> in order to be rendered in the Session Replay player.

###### Parameters


| | |
|---|---|
| view | as the View instance that will be mapped |
| mappingContext | in which we provide useful information regarding the current |
| asyncJobStatusCallback | a callback that can be called when the mapper starts or finishes processing an async job. By calling this whenever a job started (in the caller thread) and finished (in the background thread) will make sure that the `List<Wireframe>` will not be consumed until all the wireframes are updated by the async jobs. It can be used to offload heavy work from the calling thread (main) to a background thread while mapping some view properties. |
| internalLogger | the logger to log internal warnings |

###### See also

| |
|---|
| MobileSegment.Wireframe |
| SystemInformation |

