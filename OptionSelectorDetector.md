
> interface [OptionSelectorDetector](OptionSelectorDetector)

Detects if a [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) is a parent of selectable UI elements (e.g. TextView, CheckBoxes, etc.). This interface is meant for internal usage but feel free to provide an implementation through the [com.datadog.android.sessionreplay.ExtensionSupport](ExtensionSupport) if you need it.

## Functions

### isOptionSelector

abstract fun [isOptionSelector](OptionSelectorDetector#isOptionSelector)(view: [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Checks and returns true if this [ViewGroup](https://developer.android.com/reference/kotlin/android/view/ViewGroup.html) is considered as a container of selectable UI elements, otherwise returns false.

