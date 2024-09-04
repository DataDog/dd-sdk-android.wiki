
> enum [ImagePrivacy](ImagePrivacy) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[ImagePrivacy](ImagePrivacy)&gt; 

Defines the Session Replay privacy policy when recording images.

#### See also

| |
|---|
| ImagePrivacy.MASK_NONE |
| ImagePrivacy.MASK_LARGE_ONLY |
| ImagePrivacy.MASK_ALL |

## Entries

### MASK_NONE

[MASK_NONE](ImagePrivacy)

All images will be recorded, including those downloaded from the Internet during app runtime.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### MASK_LARGE_ONLY

[MASK_LARGE_ONLY](ImagePrivacy)

Mask images that we consider to be content images based on them being larger than 100x100 dp. In the replay such images will be replaced with placeholders with the label: Content Image.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### MASK_ALL

[MASK_ALL](ImagePrivacy)

No images will be recorded. In the replay images will be replaced with placeholders with the label: Image.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

### valueOf

> fun [valueOf](ImagePrivacy#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [ImagePrivacy](ImagePrivacy)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](ImagePrivacy#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[ImagePrivacy](ImagePrivacy)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

