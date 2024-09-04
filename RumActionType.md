
> enum [RumActionType](RumActionType) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[RumActionType](RumActionType)&gt; 

Describe the type of a RUM Action.

#### See also

| |
|---|
| RumMonitor |

## Entries

### TAP

[TAP](RumActionType)

User tapped on a widget.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### SCROLL

[SCROLL](RumActionType)

User scrolled a view.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### SWIPE

[SWIPE](RumActionType)

User swiped on a view.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### CLICK

[CLICK](RumActionType)

User clicked on a widget (not used on Mobile).

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### BACK

[BACK](RumActionType)

User navigated back.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### CUSTOM

[CUSTOM](RumActionType)

A custom action.

#### Properties

| Name | Summary |
|---|---|
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

### valueOf

> fun [valueOf](RumActionType#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [RumActionType](RumActionType)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](RumActionType#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[RumActionType](RumActionType)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

