
> abstract class [BaseAsyncBackgroundWireframeMapper](BaseAsyncBackgroundWireframeMapper)&lt;in [T](BaseAsyncBackgroundWireframeMapper) : [View](https://developer.android.com/reference/kotlin/android/view/View.html)&gt; : BaseWireframeMapper&lt;[T](BaseAsyncBackgroundWireframeMapper)&gt; 

A basic abstract WireframeMapper that provides some helpful utilities to resolve the background drawable of the [View](https://developer.android.com/reference/kotlin/android/view/View.html) on a background thread, allowing tracking actual images.

#### Parameters


| | |
|---|---|
| T | the type of the [View](https://developer.android.com/reference/kotlin/android/view/View.html) to map |
| viewIdentifierResolver | the ViewIdentifierResolver (to resolve a view or children stable id) |
| colorStringFormatter | the ColorStringFormatter to transform Color into HTML hex strings |
| viewBoundsResolver | the ViewBoundsResolver to get a view boundaries in density independent units |
| drawableToColorMapper | the DrawableToColorMapper to convert a background drawable into a solid color |

#### Inheritors

| |
|---|
| BaseViewGroupMapper |
| TextViewMapper |

## Types

[BaseAsyncBackgroundWireframeMapper.Companion](BaseAsyncBackgroundWireframeMapper.Companion)

## Functions

### map


> @[UiThread](https://developer.android.com/reference/kotlin/androidx/annotation/UiThread.html)

> open override fun [map](BaseAsyncBackgroundWireframeMapper#map)(view: [T](BaseAsyncBackgroundWireframeMapper), mappingContext: [MappingContext](MappingContext), asyncJobStatusCallback: AsyncJobStatusCallback, internalLogger: InternalLogger): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;MobileSegment.Wireframe&gt;

Maps a [View](https://developer.android.com/reference/kotlin/android/view/View.html) to a List<Wireframe> in order to be rendered in the Session Replay player.

###### Parameters


| | |
|---|---|
| view | as the [View](https://developer.android.com/reference/kotlin/android/view/View.html) instance that will be mapped |
| mappingContext | in which we provide useful information regarding the current |
| asyncJobStatusCallback | a callback that can be called when the mapper starts or finishes processing an async job. By calling this whenever a job started (in the caller thread) and finished (in the background thread) will make sure that the `List<Wireframe>` will not be consumed until all the wireframes are updated by the async jobs. It can be used to offload heavy work from the calling thread (main) to a background thread while mapping some view properties. |
| internalLogger | the logger to log internal warnings |

###### See also

| |
|---|
| MobileSegment.Wireframe |
| SystemInformation |

