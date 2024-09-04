
> class [OtelTracerProvider](OtelTracerProvider) : TracerProvider

A class enabling Datadog OpenTelemetry features.

It allows you to create TracerProvider.

You can have multiple TracerProviders configured in your application, each with their own settings.

## Types

[OtelTracerProvider.Builder](OtelTracerProvider.Builder)

## Functions

### get

open operator override fun [get](OtelTracerProvider#get)(instrumentationName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): Tracer

open operator override fun [get](OtelTracerProvider#get)(instrumentationName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), instrumentationVersion: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): Tracer


### toString

> open override fun [toString](OtelTracerProvider#toString)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### tracerBuilder

> open override fun [tracerBuilder](OtelTracerProvider#tracerBuilder)(instrumentationScopeName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): TracerBuilder

