
> class [AndroidTracer](AndroidTracer) : DDTracer

A class enabling Datadog tracing features.

It allows you to create DDSpan and send them to Datadog servers.

You can have multiple tracers configured in your application, each with their own settings.

## Types

[AndroidTracer.Builder](AndroidTracer.Builder)

[AndroidTracer.Companion](AndroidTracer.Companion)

## Functions

### buildSpan

> open override fun [buildSpan](AndroidTracer#buildSpan)(operationName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): DDTracer.DDSpanBuilder


### toString

> open override fun [toString](AndroidTracer#toString)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

