
> class [DatadogDatabaseErrorHandler](DatadogDatabaseErrorHandler)(sdkInstanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, defaultErrorHandler: [DatabaseErrorHandler](https://developer.android.com/reference/kotlin/android/database/DatabaseErrorHandler.html) = DefaultDatabaseErrorHandler()) : [DatabaseErrorHandler](https://developer.android.com/reference/kotlin/android/database/DatabaseErrorHandler.html)

Provides an implementation of [DatadogDatabaseErrorHandler](DatadogDatabaseErrorHandler) already set up to send relevant information to Datadog.

It will automatically send RUM Error events whenever a Database corruption was signaled. For more information https://www.sqlite.org/howtocorrupt.html

#### Parameters


| | |
|---|---|
| sdkInstanceName | the SDK instance name to bind to, or null to check the default instance. Instrumentation won't be working until SDK instance is ready. |
| defaultErrorHandler | the corruption error handler, by default it is [DefaultDatabaseErrorHandler](https://developer.android.com/reference/kotlin/android/database/DefaultDatabaseErrorHandler.html). |

## Constructors

### DatadogDatabaseErrorHandler

constructor(sdkInstanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, defaultErrorHandler: [DatabaseErrorHandler](https://developer.android.com/reference/kotlin/android/database/DatabaseErrorHandler.html) = DefaultDatabaseErrorHandler())

###### Parameters


| | |
|---|---|
| sdkInstanceName | the SDK instance name to bind to, or null to check the default instance. Instrumentation won't be working until SDK instance is ready. |
| defaultErrorHandler | the corruption error handler, by default it is [DefaultDatabaseErrorHandler](https://developer.android.com/reference/kotlin/android/database/DefaultDatabaseErrorHandler.html). |

## Functions

### onCorruption

> open override fun [onCorruption](DatadogDatabaseErrorHandler#onCorruption)(dbObj: [SQLiteDatabase](https://developer.android.com/reference/kotlin/android/database/sqlite/SQLiteDatabase.html))

