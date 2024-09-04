
> data class [ThreadDump](ThreadDump)(val name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val state: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val stack: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val crashed: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html))

Thread information to be propagated on the message bus to the features doing crash reporting. Is not a part of official API.

## Constructors

### ThreadDump

constructor(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), state: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), stack: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), crashed: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html))

## Properties

### crashed

> val [crashed](ThreadDump#crashed): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### name

> val [name](ThreadDump#name): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### stack

> val [stack](ThreadDump#stack): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)


### state

> val [state](ThreadDump#state): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

