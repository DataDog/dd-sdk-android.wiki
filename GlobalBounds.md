
> data class [GlobalBounds](GlobalBounds)(val x: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), val y: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), val width: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), val height: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))

Defines the dimension and positions in Global coordinates for a geometry. By Global we mean that the View position will not be relative to its parent but to the Device screen. These dimensions are already normalized according with the current device screen density. Example: if a device has a DPI = 2, the value of the dimension or position is divided by 2 to get a normalized value.

#### Parameters


| | |
|---|---|
| x | as the position on X axis |
| y | as the position on Y axis |
| width | as the width |
| height | as the height |

## Constructors

### GlobalBounds

constructor(x: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), y: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), width: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), height: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))

###### Parameters


| | |
|---|---|
| x | as the position on X axis |
| y | as the position on Y axis |
| width | as the width |
| height | as the height |

## Properties

### height

> val [height](GlobalBounds#height): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

###### Parameters


| | |
|---|---|
| height | as the height |


### width

> val [width](GlobalBounds#width): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

###### Parameters


| | |
|---|---|
| width | as the width |


### x

> val [x](GlobalBounds#x): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

###### Parameters


| | |
|---|---|
| x | as the position on X axis |


### y

> val [y](GlobalBounds#y): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

###### Parameters


| | |
|---|---|
| y | as the position on Y axis |

