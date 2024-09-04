
> interface [ExtensionSupport](ExtensionSupport)

In case you need to provide different configuration for a specific Android UI framework that is not supported by our SR instrumentation layer (e.g Material elements) you can implement this class.

#### See also

| |
|---|
| [SessionReplayConfiguration.Builder.addExtensionSupport](ExtensionSupport#addExtensionSupport) |

## Functions

### getCustomViewMappers

abstract fun [getCustomViewMappers](ExtensionSupport#getCustomViewMappers)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;MapperTypeWrapper&lt;*&gt;&gt;

Use this method if you want to apply a custom WireframeMapper for a specific [View](https://developer.android.com/reference/kotlin/android/view/View.html).

###### Return

the list of MapperTypeWrapper


### getOptionSelectorDetectors

abstract fun [getOptionSelectorDetectors](ExtensionSupport#getOptionSelectorDetectors)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;OptionSelectorDetector&gt;

Implement this method if you need to return some specific implementations for the OptionSelectorDetector.

###### Return

a list of custom OptionSelectorDetector.

