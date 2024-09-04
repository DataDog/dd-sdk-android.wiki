
> interface [RumResourceAttributesProvider](RumResourceAttributesProvider)

Provider which listens for the OkHttp Request ->Response (or [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) chain and offers a possibility to add custom attributes to the RUM Resource event.

## Functions

### onProvideAttributes

abstract fun [onProvideAttributes](RumResourceAttributesProvider#onProvideAttributes)(request: Request, response: Response?, throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)?): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt;

Offers a possibility to create custom attributes collection which later will be attached to the RUM resource event associated with the request.

###### Parameters


| | |
|---|---|
| request | the intercepted Request |
| response | the Request response in case of any |
| throwable | in case an error occurred during the Request |

