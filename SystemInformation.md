
> data class [SystemInformation](SystemInformation)(val screenBounds: GlobalBounds, val screenOrientation: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) = Configuration.ORIENTATION_UNDEFINED, val screenDensity: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html), val themeColor: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null)

Provides information about the current system.

#### Parameters


| | |
|---|---|
| screenBounds | the screen bounds in Global coordinates |
| screenOrientation | the current screen orientation |
| screenDensity | current screen density |
| themeColor | application theme color |

## Constructors

### SystemInformation

constructor(screenBounds: GlobalBounds, screenOrientation: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) = Configuration.ORIENTATION_UNDEFINED, screenDensity: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html), themeColor: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null)

###### Parameters


| | |
|---|---|
| screenBounds | the screen bounds in Global coordinates |
| screenOrientation | the current screen orientation |
| screenDensity | current screen density |
| themeColor | application theme color |

## Properties

### screenBounds

> val [screenBounds](SystemInformation#screenBounds): GlobalBounds

###### Parameters


| | |
|---|---|
| screenBounds | the screen bounds in Global coordinates |


### screenDensity

> val [screenDensity](SystemInformation#screenDensity): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

###### Parameters


| | |
|---|---|
| screenDensity | current screen density |


### screenOrientation

> val [screenOrientation](SystemInformation#screenOrientation): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

###### Parameters


| | |
|---|---|
| screenOrientation | the current screen orientation |


### themeColor

> val [themeColor](SystemInformation#themeColor): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null

###### Parameters


| | |
|---|---|
| themeColor | application theme color |

