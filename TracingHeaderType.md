
> enum [TracingHeaderType](TracingHeaderType) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[TracingHeaderType](TracingHeaderType)&gt; 

Defines the list of tracing header types that can be injected into http requests.

## Entries

### DATADOG

[DATADOG](TracingHeaderType)

Datadog's [`x-datadog-*` header](https://docs.datadoghq.com/real_user_monitoring/connect_rum_and_traces/?tab=browserrum#how-are-rum-resources-linked-to-traces).

#### Properties

| Name | Summary |
|---|---|
| [headerType](TracingHeaderType#headerType) | [androidJvm]<br>val [headerType](TracingHeaderType#headerType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>Explicit header type property introduced in order to have a consistent value in case if enum values are renamed. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### B3

[B3](TracingHeaderType)

Open Telemetry B3 [Single header](https://github.com/openzipkin/b3-propagation#single-header).

#### Properties

| Name | Summary |
|---|---|
| [headerType](TracingHeaderType#headerType) | [androidJvm]<br>val [headerType](TracingHeaderType#headerType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>Explicit header type property introduced in order to have a consistent value in case if enum values are renamed. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### B3MULTI

[B3MULTI](TracingHeaderType)

Open Telemetry B3 [Multiple headers](https://github.com/openzipkin/b3-propagation#multiple-headers).

#### Properties

| Name | Summary |
|---|---|
| [headerType](TracingHeaderType#headerType) | [androidJvm]<br>val [headerType](TracingHeaderType#headerType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>Explicit header type property introduced in order to have a consistent value in case if enum values are renamed. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### TRACECONTEXT

[TRACECONTEXT](TracingHeaderType)

W3C [Trace Context header](https://www.w3.org/TR/trace-context/#tracestate-header).

#### Properties

| Name | Summary |
|---|---|
| [headerType](TracingHeaderType#headerType) | [androidJvm]<br>val [headerType](TracingHeaderType#headerType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>Explicit header type property introduced in order to have a consistent value in case if enum values are renamed. |
| [name](TracingHeaderType) | [androidJvm]<br>val [name](TracingHeaderType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [ordinal](TracingHeaderType) | [androidJvm]<br>val [ordinal](TracingHeaderType): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Properties

### headerType

> val [headerType](TracingHeaderType#headerType): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

## Functions

### valueOf

> fun [valueOf](TracingHeaderType#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [TracingHeaderType](TracingHeaderType)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](TracingHeaderType#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[TracingHeaderType](TracingHeaderType)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

