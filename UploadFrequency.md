
> enum [UploadFrequency](UploadFrequency) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[UploadFrequency](UploadFrequency)&gt; 

Defines the frequency at which batch upload are tried.

## Entries

### FREQUENT

[FREQUENT](UploadFrequency)

Try to upload batch data frequently.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### AVERAGE

[AVERAGE](UploadFrequency)

Try to upload batch data with a medium frequency.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### RARE

[RARE](UploadFrequency)

Try to upload batch data rarely.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

### valueOf

> fun [valueOf](UploadFrequency#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [UploadFrequency](UploadFrequency)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](UploadFrequency#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[UploadFrequency](UploadFrequency)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

