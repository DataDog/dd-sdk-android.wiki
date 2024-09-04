
> enum [VitalsUpdateFrequency](VitalsUpdateFrequency) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[VitalsUpdateFrequency](VitalsUpdateFrequency)&gt; 

Defines the frequency at which mobile vitals monitor updates the data.

## Entries

### FREQUENT

[FREQUENT](VitalsUpdateFrequency)

Every 100 milliseconds.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### AVERAGE

[AVERAGE](VitalsUpdateFrequency)

Every 500 milliseconds. This is the default frequency.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### RARE

[RARE](VitalsUpdateFrequency)

Every 1000 milliseconds.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### NEVER

[NEVER](VitalsUpdateFrequency)

No data will be sent for mobile vitals.

#### Properties

| Name | Summary |
|---|---|
| [name](VitalsUpdateFrequency) | [androidJvm]<br>val [name](VitalsUpdateFrequency): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [ordinal](VitalsUpdateFrequency) | [androidJvm]<br>val [ordinal](VitalsUpdateFrequency): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

### valueOf

> fun [valueOf](VitalsUpdateFrequency#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [VitalsUpdateFrequency](VitalsUpdateFrequency)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](VitalsUpdateFrequency#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[VitalsUpdateFrequency](VitalsUpdateFrequency)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

