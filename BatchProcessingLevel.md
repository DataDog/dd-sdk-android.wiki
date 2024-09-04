
> enum [BatchProcessingLevel](BatchProcessingLevel) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[BatchProcessingLevel](BatchProcessingLevel)&gt; 

Defines the policy for sending the batches. High level will mean that more data will be sent in a single upload cycle but more CPU and memory will be used to process the data. Low level will mean that less data will be sent in a single upload cycle but less CPU and memory will be used to process the data.

#### Parameters


| | |
|---|---|
| maxBatchesPerUploadJob | the maximum number of batches that will be sent in a single upload cycle. |

## Entries

### LOW

[LOW](BatchProcessingLevel)

Only 1 batch will be sent in a single upload cycle.

#### Properties

| Name | Summary |
|---|---|
| [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob) | [androidJvm]<br>val [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### MEDIUM

[MEDIUM](BatchProcessingLevel)

10 batches will be sent in a single upload cycle.

#### Properties

| Name | Summary |
|---|---|
| [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob) | [androidJvm]<br>val [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### HIGH

[HIGH](BatchProcessingLevel)

100 batches will be sent in a single upload cycle.

#### Properties

| Name | Summary |
|---|---|
| [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob) | [androidJvm]<br>val [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Properties

### maxBatchesPerUploadJob

> val [maxBatchesPerUploadJob](BatchProcessingLevel#maxBatchesPerUploadJob): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

###### Parameters


| | |
|---|---|
| maxBatchesPerUploadJob | the maximum number of batches that will be sent in a single upload cycle. |

## Functions

### valueOf

> fun [valueOf](BatchProcessingLevel#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [BatchProcessingLevel](BatchProcessingLevel)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](BatchProcessingLevel#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[BatchProcessingLevel](BatchProcessingLevel)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

