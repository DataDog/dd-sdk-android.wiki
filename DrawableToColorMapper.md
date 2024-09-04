
> fun interface [DrawableToColorMapper](DrawableToColorMapper)

A utility interface to convert a [Drawable](https://developer.android.com/reference/kotlin/android/graphics/drawable/Drawable.html) to a meaningful color. This interface is meant for internal usage, please use it carefully.

#### Inheritors

| |
|---|
| LegacyDrawableToColorMapper |

## Types

[DrawableToColorMapper.Companion](DrawableToColorMapper.Companion)

## Functions

### mapDrawableToColor

abstract fun [mapDrawableToColor](DrawableToColorMapper#mapDrawableToColor)(drawable: [Drawable](https://developer.android.com/reference/kotlin/android/graphics/drawable/Drawable.html), internalLogger: InternalLogger): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?

Maps the drawable to its meaningful color, or null if the drawable is mostly invisible.

###### Return

the color as an Int (in 0xAARRGGBB order), or null if the drawable is mostly invisible

###### Parameters


| | |
|---|---|
| drawable | the drawable to convert |
| internalLogger | the internalLogger to report warnings |

