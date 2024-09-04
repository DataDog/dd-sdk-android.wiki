
> object [Companion](AndroidTracer.Companion)

## Functions

### logErrorMessage


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [logErrorMessage](AndroidTracer.Companion#logErrorMessage)(span: Span, message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Helper method to attach an error message to a specific Span. The error message will be added to the provided Span as a standard Error Tag.

###### Parameters


| | |
|---|---|
| span | the active Span |
| message | the error message you want to attach |


### logThrowable


> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [logThrowable](AndroidTracer.Companion#logThrowable)(span: Span, throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html))

Helper method to attach a Throwable to a specific Span. The Throwable information (class name, message and stacktrace) will be added to the provided Span as standard Error Tags.

###### Parameters


| | |
|---|---|
| span | the active Span |
| throwable | the Throwable you wan to log |

