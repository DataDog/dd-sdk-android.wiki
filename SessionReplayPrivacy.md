
> enum [SessionReplayPrivacy](SessionReplayPrivacy) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[SessionReplayPrivacy](SessionReplayPrivacy)&gt; 

Defines the Session Replay privacy policy when recording the sessions.

#### See also

| |
|---|
| SessionReplayPrivacy.ALLOW |
| SessionReplayPrivacy.MASK |
| SessionReplayPrivacy.MASK_USER_INPUT |

## Entries

### ALLOW

[ALLOW](SessionReplayPrivacy)

Does not apply any privacy rule on the recorded data with an exception for strong privacy sensitive EditTextViews. The EditTextViews which have email, password, postal address or phone number inputType will be masked no matter what the privacy option with space-preserving &quot;x&quot; mask (each char individually)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### MASK

[MASK](SessionReplayPrivacy)

Masks all the elements. All the characters in texts will be replaced by X, images will be replaced with just a placeholder and switch buttons, check boxes and radio buttons will also be masked. This is the default privacy rule.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### MASK_USER_INPUT

[MASK_USER_INPUT](SessionReplayPrivacy)

Masks most form fields such as inputs, checkboxes, radio buttons, switchers, sliders, etc. while recording all other text as is. Inputs are replaced with three asterisks (***).

#### Properties

| Name | Summary |
|---|---|
| [name](SessionReplayPrivacy) | [androidJvm]<br>val [name](SessionReplayPrivacy): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [ordinal](SessionReplayPrivacy) | [androidJvm]<br>val [ordinal](SessionReplayPrivacy): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

### valueOf

> fun [valueOf](SessionReplayPrivacy#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [SessionReplayPrivacy](SessionReplayPrivacy)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](SessionReplayPrivacy#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[SessionReplayPrivacy](SessionReplayPrivacy)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

