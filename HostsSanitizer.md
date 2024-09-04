
> class [HostsSanitizer](HostsSanitizer)

Utility class with the goal to perform host sanitization. Not intended for the public use.

## Constructors

### HostsSanitizer

constructor()

## Functions

### sanitizeHosts

> fun [sanitizeHosts](HostsSanitizer#sanitizeHosts)(hosts: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;, feature: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;

Performs hosts sanitization by comparing them with patterns from pre-defined set.

###### Parameters


| | |
|---|---|
| hosts | Hosts to sanitize. |
| feature | SDK feature requesting the sanitization. |

