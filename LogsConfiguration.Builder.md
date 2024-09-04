
> class [Builder](LogsConfiguration.Builder)

A Builder class for a [LogsConfiguration](LogsConfiguration).

## Constructors

### Builder

constructor()

## Functions

### build

> fun [build](LogsConfiguration.Builder#build)(): [LogsConfiguration](LogsConfiguration)

Builds a [LogsConfiguration](LogsConfiguration) based on the current state of this Builder.


### setEventMapper

> fun [setEventMapper](LogsConfiguration.Builder#setEventMapper)(eventMapper: EventMapper&lt;LogEvent&gt;): [LogsConfiguration.Builder](LogsConfiguration.Builder)

Sets the EventMapper for the LogEvent. You can use this interface implementation to modify the LogEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the EventMapper implementation. |


### useCustomEndpoint

> fun [useCustomEndpoint](LogsConfiguration.Builder#useCustomEndpoint)(endpoint: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [LogsConfiguration.Builder](LogsConfiguration.Builder)

Let the Logs feature target a custom server.

