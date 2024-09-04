
> class [Builder](TraceConfiguration.Builder)

A Builder class for a [TraceConfiguration](TraceConfiguration).

## Constructors

### Builder

constructor()

## Functions

### build

> fun [build](TraceConfiguration.Builder#build)(): [TraceConfiguration](TraceConfiguration)

Builds a [TraceConfiguration](TraceConfiguration) based on the current state of this Builder.


### setEventMapper

> fun [setEventMapper](TraceConfiguration.Builder#setEventMapper)(eventMapper: [SpanEventMapper](SpanEventMapper)): [TraceConfiguration.Builder](TraceConfiguration.Builder)

Sets the [SpanEventMapper](SpanEventMapper) for the Trace com.datadog.android.trace.model.SpanEvent. You can use this interface implementation to modify the com.datadog.android.trace.model.SpanEvent attributes before serialisation.

###### Parameters


| | |
|---|---|
| eventMapper | the [SpanEventMapper](SpanEventMapper) implementation. |


### setNetworkInfoEnabled

> fun [setNetworkInfoEnabled](TraceConfiguration.Builder#setNetworkInfoEnabled)(enabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [TraceConfiguration.Builder](TraceConfiguration.Builder)

Enables network information to be automatically added in your logs.

###### Parameters


| | |
|---|---|
| enabled | true by default |


### useCustomEndpoint

> fun [useCustomEndpoint](TraceConfiguration.Builder#useCustomEndpoint)(endpoint: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [TraceConfiguration.Builder](TraceConfiguration.Builder)

Let the Tracing feature target a custom server.

