
> enum [DatadogSite](DatadogSite) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[DatadogSite](DatadogSite)&gt; 

Defines the Datadog sites you can send tracked data to.

#### Parameters


| | |
|---|---|
| siteName | Explicit site name property introduced in order to have a consistent SDK instance ID (because this value is used there) in case if enum values are renamed. |
| intakeHostName | the host name for the given site. |

## Entries

### US1

[US1](DatadogSite)

The US1 site: [app.datadoghq.com](https://app.datadoghq.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### US3

[US3](DatadogSite)

The US3 site: [us3.datadoghq.com](https://us3.datadoghq.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### US5

[US5](DatadogSite)

The US5 site: [us5.datadoghq.com](https://us5.datadoghq.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### EU1

[EU1](DatadogSite)

The EU1 site: [app.datadoghq.eu](https://app.datadoghq.eu).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### AP1

[AP1](DatadogSite)

The AP1 site: [ap1.datadoghq.com](https://ap1.datadoghq.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### US1_FED

[US1_FED](DatadogSite)

The US1_FED site (FedRAMP compatible): [app.ddog-gov.com](https://app.ddog-gov.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |


### STAGING

[STAGING](DatadogSite)

The STAGING site (internal usage only): [app.datad0g.com](https://app.datad0g.com).

#### Properties

| Name | Summary |
|---|---|
| [intakeEndpoint](DatadogSite#intakeEndpoint) | [androidJvm]<br>val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>The intake endpoint url. |
| name | [androidJvm]<br>val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| ordinal | [androidJvm]<br>val ordinal: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Properties

### intakeEndpoint

> val [intakeEndpoint](DatadogSite#intakeEndpoint): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The intake endpoint url.

## Functions

### valueOf

> fun [valueOf](DatadogSite#valueOf)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [DatadogSite](DatadogSite)

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

###### Throws

| | |
|---|---|
| [IllegalArgumentException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/index.html) | if this enum type has no constant with the specified name |


### values

> fun [values](DatadogSite#values)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[DatadogSite](DatadogSite)&gt;

Returns an array containing the constants of this enum type, in the order they're declared.

This method may be used to iterate over the constants.

