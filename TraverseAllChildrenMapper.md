
> interface [TraverseAllChildrenMapper](TraverseAllChildrenMapper)&lt;in [T](TraverseAllChildrenMapper) : [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html)&gt; : WireframeMapper&lt;[T](TraverseAllChildrenMapper)&gt; 

Maps a View to a [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html) of MobileSegment.Wireframe. This is mainly used internally by the SDK but if you want to provide a different Session Replay representation for a specific View type you can implement this on your end. Note that mappers using this interface also traverse all the children of the view instead of just the immediate one. This means that you will need to have mappers for all child views of the view the mapper is traversing.

#### Inheritors

| |
|---|
| [BaseViewGroupMapper](BaseViewGroupMapper) |

