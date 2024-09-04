
> class [Logger](Logger)

A class enabling Datadog logging features.

It allows you to create a specific context (automatic information, custom attributes, tags) that will be embedded in all logs sent through this logger.

You can have multiple loggers configured in your application, each with their own settings.

## Types

[Logger.Builder](Logger.Builder)

## Functions

### addAttribute

> fun [addAttribute](Logger#addAttribute)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?)

Add a custom attribute to all future logs sent by this logger.

Values can be nested up to 10 levels deep. Keys using more than 10 levels will be sanitized by SDK.

###### Parameters


| | |
|---|---|
| key | the key for this attribute |
| value | the attribute value |


### addTag

> fun [addTag](Logger#addTag)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Add a tag to all future logs sent by this logger. The tag will take the form &quot;key:value&quot;.

Tags must start with a letter and after that may contain the following characters: Alphanumerics, Underscores, Minuses, Colons, Periods, Slashes. Other special characters are converted to underscores. Tags must be lowercase, and can be at most 200 characters. If the tag you provide is longer, only the first 200 characters will be used.

###### Parameters


| | |
|---|---|
| key | the key for this tag |
| value | the (non null) value of this tag |

###### See also

| | |
|---|---|
| documentation | (https://docs.datadoghq.com/tagging/#defining-tags) |

> fun [addTag](Logger#addTag)(tag: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Add a tag to all future logs sent by this logger.

Tags must start with a letter and after that may contain the following characters: Alphanumerics, Underscores, Minuses, Colons, Periods, Slashes. Other special characters are converted to underscores. Tags must be lowercase, and can be at most 200 characters. If the tag you provide is longer, only the first 200 characters will be used.

###### Parameters


| | |
|---|---|
| tag | the (non null) tag |

###### See also

| | |
|---|---|
| documentation | (https://docs.datadoghq.com/tagging/#defining-tags) |


### d


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [d](Logger#d)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends a Debug log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### e


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [e](Logger#e)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends an Error log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### i


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [i](Logger#i)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends an Info log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### log


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [log](Logger#log)(priority: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends a log message.

###### Parameters


| | |
|---|---|
| priority | the priority level (must be one of the Android Log.* constants) |
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [log](Logger#log)(priority: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), errorKind: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, errorMessage: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, errorStacktrace: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends a log message with strings for error information.

This method is meant for non-native or cross platform frameworks (such as React Native or Flutter) to send error information to Datadog. Although it can be used directly, it is recommended to use other methods declared on `Logger`.

###### Parameters


| | |
|---|---|
| priority | the priority level (must be one of the Android Log.* constants) |
| message | the message to be logged |
| errorKind | the kind of error to be logged with the message |
| errorMessage | the message from the error to be logged with this message |
| errorStacktrace | the stack trace from the error to be logged with this message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### removeAttribute

> fun [removeAttribute](Logger#removeAttribute)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Remove a custom attribute from all future logs sent by this logger. Previous logs won't lose the attribute value associated with this key if they were created prior to this call.

###### Parameters


| | |
|---|---|
| key | the key of the attribute to remove |


### removeTag

> fun [removeTag](Logger#removeTag)(tag: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Remove a tag from all future logs sent by this logger. Previous logs won't lose the this tag if they were created prior to this call.

###### Parameters


| | |
|---|---|
| tag | the tag to remove |


### removeTagsWithKey

> fun [removeTagsWithKey](Logger#removeTagsWithKey)(key: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))

Remove all tags with the given key from all future logs sent by this logger. Previous logs won't lose the this tag if they were created prior to this call.

###### Parameters


| | |
|---|---|
| key | the key of the tags to remove |


### v


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [v](Logger#v)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends a VERBOSE log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### w


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [w](Logger#w)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends a Warning log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |


### wtf


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> fun [wtf](Logger#wtf)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), throwable: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? = null, attributes: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; = emptyMap())

Sends an Assert log message.

###### Parameters


| | |
|---|---|
| message | the message to be logged |
| throwable | a (nullable) throwable to be logged with the message |
| attributes | a map of attributes to include only for this message. If an attribute with the same key already exist in this logger, it will be overridden (just for this message) |

