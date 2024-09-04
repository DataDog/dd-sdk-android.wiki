
> open class [LegacyDrawableToColorMapper](LegacyDrawableToColorMapper) : [DrawableToColorMapper](DrawableToColorMapper)

Drawable utility object needed in the Session Replay Wireframe Mappers. This class is meant for internal usage so please use it carefully as it might change in time.

#### Inheritors

| |
|---|
| [AndroidMDrawableToColorMapper](AndroidMDrawableToColorMapper) |

## Types

[LegacyDrawableToColorMapper.Companion](LegacyDrawableToColorMapper.Companion)

## Constructors

### LegacyDrawableToColorMapper

constructor()

## Functions

### mapDrawableToColor

> open override fun [mapDrawableToColor](LegacyDrawableToColorMapper#mapDrawableToColor)(drawable: [Drawable](https://developer.android.com/reference/kotlin/android/graphics/drawable/Drawable.html), internalLogger: InternalLogger): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?

Maps the drawable to its meaningful color, or null if the drawable is mostly invisible.

###### Return

the color as an Int (in 0xAARRGGBB order), or null if the drawable is mostly invisible

###### Parameters


| | |
|---|---|
| drawable | the drawable to convert |
| internalLogger | the internalLogger to report warnings |

