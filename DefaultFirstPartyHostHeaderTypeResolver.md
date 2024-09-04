
> class [DefaultFirstPartyHostHeaderTypeResolver](DefaultFirstPartyHostHeaderTypeResolver)(hosts: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;&gt;) : FirstPartyHostHeaderTypeResolver

Default implementation of FirstPartyHostHeaderTypeResolver.

#### Parameters


| | |
|---|---|
| hosts | [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html) of hosts and associated tracing header types to initialize instance with. |

## Constructors

### DefaultFirstPartyHostHeaderTypeResolver

constructor(hosts: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;&gt;)

###### Parameters


| | |
|---|---|
| hosts | [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html) of hosts and associated tracing header types to initialize instance with. |

## Functions

### getAllHeaderTypes

> open override fun [getAllHeaderTypes](DefaultFirstPartyHostHeaderTypeResolver#getAllHeaderTypes)(): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;


### headerTypesForUrl

> open override fun [headerTypesForUrl](DefaultFirstPartyHostHeaderTypeResolver#headerTypesForUrl)(url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;

> open override fun [headerTypesForUrl](DefaultFirstPartyHostHeaderTypeResolver#headerTypesForUrl)(url: HttpUrl): [Set](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)&lt;TracingHeaderType&gt;


### isEmpty

> open override fun [isEmpty](DefaultFirstPartyHostHeaderTypeResolver#isEmpty)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### isFirstPartyUrl

> open override fun [isFirstPartyUrl](DefaultFirstPartyHostHeaderTypeResolver#isFirstPartyUrl)(url: HttpUrl): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

> open override fun [isFirstPartyUrl](DefaultFirstPartyHostHeaderTypeResolver#isFirstPartyUrl)(url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

