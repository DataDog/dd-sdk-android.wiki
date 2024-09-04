
> enum [MethodCallSamplingRate](MethodCallSamplingRate) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[MethodCallSamplingRate](MethodCallSamplingRate)&gt; 

Sampling rates for Method Call telemetry.

#### Parameters


| | |
|---|---|
| rate | the rate to sample at (between 0 and 100). |

## Entries

### ALL

[ALL](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |


### HIGH

[HIGH](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |


### MEDIUM

[MEDIUM](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |


### LOW

[LOW](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |


### REDUCED

[REDUCED](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |


### RARE

[RARE](MethodCallSamplingRate)

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rate](MethodCallSamplingRate#rate) | [androidJvm]<br>val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |

## Properties

### rate

> val [rate](MethodCallSamplingRate#rate): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

###### Parameters


| | |
|---|---|
| rate | the rate to sample at (between 0 and 100). |

## Functions

### valueOf

> fun [valueOf](MethodCallSamplingRate#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [MethodCallSamplingRate](MethodCallSamplingRate)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](MethodCallSamplingRate#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[MethodCallSamplingRate](MethodCallSamplingRate)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

