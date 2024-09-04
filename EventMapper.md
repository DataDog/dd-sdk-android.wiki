
> fun interface [EventMapper](EventMapper)&lt;[T](EventMapper) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt;

An interface which can be implemented to modify the writable attributes inside an event [T](EventMapper).

#### Inheritors

| |
|---|
| NoOpEventMapper |

## Functions

### map

abstract fun [map](EventMapper#map)(event: [T](EventMapper)): [T](EventMapper)?

By implementing this method you can intercept and modify the writable attributes inside any event [T](EventMapper) before it gets serialised.

###### Return

the modified event [T](EventMapper) or NULL

Please note that if you return NULL from this method the event will be dropped and will not be serialised. If the object returned has a different reference than the object which was passed to the function, it will be dropped as well.

###### Parameters


| | |
|---|---|
| event | the event to be serialised |

