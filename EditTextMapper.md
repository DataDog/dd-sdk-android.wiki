
> class [EditTextMapper](EditTextMapper)(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper) : TextViewMapper&lt;[EditText](https://developer.android.com/reference/kotlin/android/widget/EditText.html)&gt; 

A WireframeMapper implementation to map an [EditText](https://developer.android.com/reference/kotlin/android/widget/EditText.html) component. In this case any [EditText](https://developer.android.com/reference/kotlin/android/widget/EditText.html) for which the input type is considered sensible (password, email address, postal address, numeric password) will be masked with the static mask: ***. All the other text fields will not be masked.

## Types

[EditTextMapper.Companion](EditTextMapper.Companion)

## Constructors

### EditTextMapper

constructor(viewIdentifierResolver: ViewIdentifierResolver, colorStringFormatter: ColorStringFormatter, viewBoundsResolver: ViewBoundsResolver, drawableToColorMapper: DrawableToColorMapper)

