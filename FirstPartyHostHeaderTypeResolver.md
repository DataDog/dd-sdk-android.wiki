
> interface [FirstPartyHostHeaderTypeResolver](FirstPartyHostHeaderTypeResolver)

Interface to be implemented by the class which wants to check if the given url is first party and if there is any tracing header types associated with it.

#### Inheritors

| |
|---|
| [DefaultFirstPartyHostHeaderTypeResolver](DefaultFirstPartyHostHeaderTypeResolver) |

## Functions

### getAllHeaderTypes

abstract fun [getAllHeaderTypes](FirstPartyHostHeaderTypeResolver#getAllHeaderTypes)(): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;

Returns all tracing header types registered.


### headerTypesForUrl

abstract fun [headerTypesForUrl](FirstPartyHostHeaderTypeResolver#headerTypesForUrl)(url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;

abstract fun [headerTypesForUrl](FirstPartyHostHeaderTypeResolver#headerTypesForUrl)(url: HttpUrl): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;

Returns the set of tracing header types associated with given URL.

###### Parameters


| | |
|---|---|
| url | URL to check. |


### isEmpty

abstract fun [isEmpty](FirstPartyHostHeaderTypeResolver#isEmpty)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Shows if resolver has any first party URLs registered or not.


### isFirstPartyUrl

abstract fun [isFirstPartyUrl](FirstPartyHostHeaderTypeResolver#isFirstPartyUrl)(url: HttpUrl): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

abstract fun [isFirstPartyUrl](FirstPartyHostHeaderTypeResolver#isFirstPartyUrl)(url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Check if given URL is first party.

###### Parameters


| | |
|---|---|
| url | URL to check. |

