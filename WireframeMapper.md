
> interface [WireframeMapper](WireframeMapper)&lt;in [T](WireframeMapper) : [View](https://developer.android.com/reference/kotlin/android/view/View.html)&gt;

Maps a View to a [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html) of MobileSegment.Wireframe. This is mainly used internally by the SDK but if you want to provide a different Session Replay representation for a specific View type you can implement this on your end.

#### Inheritors

| |
|---|
| [BaseWireframeMapper](BaseWireframeMapper) |
| [TraverseAllChildrenMapper](TraverseAllChildrenMapper) |

## Functions

### map


> @[UiThread](https://developer.android.com/reference/kotlin/androidx/annotation/UiThread.html)

abstract fun [map](WireframeMapper#map)(view: [T](WireframeMapper), mappingContext: [MappingContext](MappingContext), asyncJobStatusCallback: AsyncJobStatusCallback, internalLogger: InternalLogger): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;MobileSegment.Wireframe&gt;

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
| [SystemInformation](SystemInformation) |

