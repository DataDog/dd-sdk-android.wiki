
> object [DefaultViewBoundsResolver](DefaultViewBoundsResolver) : ViewBoundsResolver

View utility methods needed in the Session Replay Wireframe Mappers. This class is meant for internal usage so please use it with careful as it might change in time.

## Functions

### resolveViewGlobalBounds

> open override fun [resolveViewGlobalBounds](DefaultViewBoundsResolver#resolveViewGlobalBounds)(view: [View](https://developer.android.com/reference/kotlin/android/view/View.html), screenDensity: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)): GlobalBounds

Resolves the View bounds in device space, and normalizes them based on the screen density. Example: if a device has a DPI = 2, the value of the dimension or position is divided by 2 to get a normalized value.

###### Return

the computed view bounds

###### Parameters


| | |
|---|---|
| view | the [View](https://developer.android.com/reference/kotlin/android/view/View.html) |
| screenDensity | the current device screen density |


### resolveViewPaddedBounds

> open override fun [resolveViewPaddedBounds](DefaultViewBoundsResolver#resolveViewPaddedBounds)(view: [View](https://developer.android.com/reference/kotlin/android/view/View.html), screenDensity: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)): GlobalBounds

Resolves the View bounds in device space excluding the padding, and normalizes them based on the screen density. Example: if a device has a DPI = 2, the value of the padding is divided by 2 to get a normalized value.

###### Return

the computed view padding

###### Parameters


| | |
|---|---|
| view | the [View](https://developer.android.com/reference/kotlin/android/view/View.html) |
| screenDensity | the current device screen density |

