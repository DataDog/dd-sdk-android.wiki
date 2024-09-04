
> data class [ResourceTiming](ResourceTiming)(val dnsStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val dnsDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val connectStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val connectDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val sslStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val sslDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val firstByteStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val firstByteDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val downloadStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, val downloadDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0)

Timings for the resource connection.

FOR INTERNAL USAGE ONLY.

## Constructors

### ResourceTiming

constructor(dnsStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, dnsDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, connectStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, connectDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, sslStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, sslDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, firstByteStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, firstByteDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, downloadStart: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0, downloadDuration: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0)

## Properties

### connectDuration

> val [connectDuration](ResourceTiming#connectDuration): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Duration (in nanoseconds) of the connection.


### connectStart

> val [connectStart](ResourceTiming#connectStart): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Timestamp (in nanoseconds) of the connection start.


### dnsDuration

> val [dnsDuration](ResourceTiming#dnsDuration): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Duration (in nanoseconds) of DNS lookup.


### dnsStart

> val [dnsStart](ResourceTiming#dnsStart): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Timestamp (in nanoseconds) of DNS lookup start.


### downloadDuration

> val [downloadDuration](ResourceTiming#downloadDuration): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Duration (in nanoseconds) of body download.


### downloadStart

> val [downloadStart](ResourceTiming#downloadStart): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Timestamp (in nanoseconds) of body download start.


### firstByteDuration

> val [firstByteDuration](ResourceTiming#firstByteDuration): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Duration (in nanoseconds) of headers fetch.


### firstByteStart

> val [firstByteStart](ResourceTiming#firstByteStart): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Timestamp (in nanoseconds) of headers fetch start.


### sslDuration

> val [sslDuration](ResourceTiming#sslDuration): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Duration (in nanoseconds) of SSL handshake.


### sslStart

> val [sslStart](ResourceTiming#sslStart): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0

Timestamp (in nanoseconds) of SSL handshake start.

