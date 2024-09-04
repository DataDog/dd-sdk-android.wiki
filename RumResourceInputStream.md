
> class [RumResourceInputStream](RumResourceInputStream)@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)constructor(val delegate: [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html), val url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val sdkCore: SdkCore = Datadog.getInstance()) : [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html)

An [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html) wrapper that will report the stream read as a RUM Resource.

#### Parameters


| | |
|---|---|
| delegate | the actual [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html) to wrap |
| url | the URL associated with the underlying resource, as you want it displayed in Datadog |
| sdkCore | the SdkCore instance to report resources to. If not provided, default instance will be used. |

## Constructors

### RumResourceInputStream


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(delegate: [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html), url: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), sdkCore: SdkCore = Datadog.getInstance())

###### Parameters


| | |
|---|---|
| delegate | the actual [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html) to wrap |
| url | the URL associated with the underlying resource, as you want it displayed in Datadog |
| sdkCore | the SdkCore instance to report resources to. If not provided, default instance will be used. |

## Properties

### delegate

> val [delegate](RumResourceInputStream#delegate): [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html)

###### Parameters


| | |
|---|---|
| delegate | the actual [InputStream](https://developer.android.com/reference/kotlin/java/io/InputStream.html) to wrap |


### sdkCore

> val [sdkCore](RumResourceInputStream#sdkCore): SdkCore

###### Parameters


| | |
|---|---|
| sdkCore | the SdkCore instance to report resources to. If not provided, default instance will be used. |


### url

> val [url](RumResourceInputStream#url): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

###### Parameters


| | |
|---|---|
| url | the URL associated with the underlying resource, as you want it displayed in Datadog |

## Functions

### available

> open override fun [available](RumResourceInputStream#available)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### close

> open override fun [close](RumResourceInputStream#close)()


### mark

> open override fun [mark](RumResourceInputStream#mark)(readlimit: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))


### markSupported

> open override fun [markSupported](RumResourceInputStream#markSupported)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)


### read

> open override fun [read](RumResourceInputStream#read)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

> open override fun [read](RumResourceInputStream#read)(b: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

> open override fun [read](RumResourceInputStream#read)(b: [ByteArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html), off: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), len: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)


### reset

> open override fun [reset](RumResourceInputStream#reset)()


### skip

> open override fun [skip](RumResourceInputStream#skip)(n: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

