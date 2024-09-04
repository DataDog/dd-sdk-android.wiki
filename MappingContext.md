
> data class [MappingContext](MappingContext)(val systemInformation: SystemInformation, val imageWireframeHelper: ImageWireframeHelper, val privacy: [SessionReplayPrivacy](SessionReplayPrivacy), val imagePrivacy: [ImagePrivacy](ImagePrivacy), val hasOptionSelectorParent: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false)

Contains the context information which will be passed from parent to its children when traversing the tree view for masking, as well as utilities and helpers that allow generating the wireframes expected by Datadog.

#### Parameters


| | |
|---|---|
| systemInformation | as SystemInformation |
| imageWireframeHelper | a helper tool to capture images within a View |
| privacy | the masking configuration to use when building the wireframes |
| imagePrivacy | the image recording configuration to use when building the wireframes |
| hasOptionSelectorParent | tells if one of the parents of the current [android.view.View](https://developer.android.com/reference/kotlin/android/view/View.html) is an option selector type (e.g. time picker, date picker, drop - down list) |

## Constructors

### MappingContext

constructor(systemInformation: SystemInformation, imageWireframeHelper: ImageWireframeHelper, privacy: [SessionReplayPrivacy](SessionReplayPrivacy), imagePrivacy: [ImagePrivacy](ImagePrivacy), hasOptionSelectorParent: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false)

###### Parameters


| | |
|---|---|
| systemInformation | as SystemInformation |
| imageWireframeHelper | a helper tool to capture images within a View |
| privacy | the masking configuration to use when building the wireframes |
| imagePrivacy | the image recording configuration to use when building the wireframes |
| hasOptionSelectorParent | tells if one of the parents of the current [android.view.View](https://developer.android.com/reference/kotlin/android/view/View.html) is an option selector type (e.g. time picker, date picker, drop - down list) |

## Properties

### hasOptionSelectorParent

> val [hasOptionSelectorParent](MappingContext#hasOptionSelectorParent): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false

###### Parameters


| | |
|---|---|
| hasOptionSelectorParent | tells if one of the parents of the current [android.view.View](https://developer.android.com/reference/kotlin/android/view/View.html) is an option selector type (e.g. time picker, date picker, drop - down list) |


### imagePrivacy

> val [imagePrivacy](MappingContext#imagePrivacy): [ImagePrivacy](ImagePrivacy)

###### Parameters


| | |
|---|---|
| imagePrivacy | the image recording configuration to use when building the wireframes |


### imageWireframeHelper

> val [imageWireframeHelper](MappingContext#imageWireframeHelper): ImageWireframeHelper

###### Parameters


| | |
|---|---|
| imageWireframeHelper | a helper tool to capture images within a View |


### privacy

> val [privacy](MappingContext#privacy): [SessionReplayPrivacy](SessionReplayPrivacy)

###### Parameters


| | |
|---|---|
| privacy | the masking configuration to use when building the wireframes |


### systemInformation

> val [systemInformation](MappingContext#systemInformation): SystemInformation

###### Parameters


| | |
|---|---|
| systemInformation | as SystemInformation |

