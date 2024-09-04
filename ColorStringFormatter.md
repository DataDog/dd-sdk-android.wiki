
> interface [ColorStringFormatter](ColorStringFormatter)

A utility interface to convert Android/JVM colors to web hexadecimal strings. This interface is meant for internal usage, please use it carefully.

#### Inheritors

| |
|---|
| DefaultColorStringFormatter |

## Functions

### formatColorAndAlphaAsHexString

abstract fun [formatColorAndAlphaAsHexString](ColorStringFormatter#formatColorAndAlphaAsHexString)(color: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), alpha: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Converts a color as an int to a standard web hexadecimal representation, as RGBA (e.g.: #A538AFFF). If also overrides the color's alpha channel

###### Return

new color value as a HTML formatted hexadecimal String

###### Parameters


| | |
|---|---|
| color | the color value (with or without alpha in the first 8 bits) |
| alpha | the override alpha in a O…255 range |


### formatColorAsHexString

abstract fun [formatColorAsHexString](ColorStringFormatter#formatColorAsHexString)(color: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Converts a color as an int to a standard web hexadecimal representation, as RGBA (e.g.: #A538AFFF).

###### Return

new color value as a HTML formatted hexadecimal String

###### Parameters


| | |
|---|---|
| color | the color value (with or without alpha in the first 8 bits) |

