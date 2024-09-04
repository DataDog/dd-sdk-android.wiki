
> object [LogAttributes](LogAttributes)

This class holds constant log attribute keys.

You can find more information on Datadog's log attributes at https://docs.datadoghq.com/logs/processing/attributes_naming_convention/ .

## Properties

### APPLICATION_PACKAGE

const val [APPLICATION_PACKAGE](LogAttributes#APPLICATION_PACKAGE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The package name of the application. (String) This value is extracted from your application's manifest and filled automatically by the Logger.


### APPLICATION_VERSION

const val [APPLICATION_VERSION](LogAttributes#APPLICATION_VERSION): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The human readable version of the application. (String) This value is extracted from your application's manifest and filled automatically by the Logger.


### DATE

const val [DATE](LogAttributes#DATE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The date when the log is fired as an ISO-8601 String. (String) This value is filled automatically by the Logger.


### DB_INSTANCE

const val [DB_INSTANCE](LogAttributes#DB_INSTANCE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Database instance name. (String)


### DB_OPERATION

const val [DB_OPERATION](LogAttributes#DB_OPERATION): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The operation that was performed (“query”, “update”, “delete”,…). (String)


### DB_STATEMENT

const val [DB_STATEMENT](LogAttributes#DB_STATEMENT): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

A database statement for the given database type. (String) E.g., for mySQL: &quot;SELECT * FROM wuser_table&quot;;


### DB_USER

const val [DB_USER](LogAttributes#DB_USER): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

User that performs the operation. (String)


### DD_SPAN_ID

const val [DD_SPAN_ID](LogAttributes#DD_SPAN_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The id of the active Span. (String) This lets the Trace and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithTraceEnabled |


### DD_TRACE_ID

const val [DD_TRACE_ID](LogAttributes#DD_TRACE_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The id of the active Trace. (String) This lets the Trace and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithTraceEnabled |


### DURATION

const val [DURATION](LogAttributes#DURATION): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

A duration of any kind in nanoseconds. (Number) E.g.: HTTP response time, database query time, latency, etc.


### ENV

const val [ENV](LogAttributes#ENV): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The custom environment name. (Number) This value is filled automatically by the Logger.


### ERROR_FINGERPRINT

const val [ERROR_FINGERPRINT](LogAttributes#ERROR_FINGERPRINT): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Specifies a custom error fingerprint for the supplied log. (String)


### ERROR_KIND

const val [ERROR_KIND](LogAttributes#ERROR_KIND): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The error type or kind (or code is some cases). (String) This value is filled automatically by the Logger when you pass in a [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html).


### ERROR_MESSAGE

const val [ERROR_MESSAGE](LogAttributes#ERROR_MESSAGE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

A concise, human-readable, one-line message explaining the event (String) This value is filled automatically by the Logger when you pass in a [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html).


### ERROR_SOURCE_TYPE

const val [ERROR_SOURCE_TYPE](LogAttributes#ERROR_SOURCE_TYPE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The source type of the error. This value is used to indicate the language or platform that the error originates from, such as Flutter, React Native, or the NDK. (String)


### ERROR_STACK

const val [ERROR_STACK](LogAttributes#ERROR_STACK): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The stack trace or the complementary information about the error (String) This value is filled automatically by the Logger when you pass in a [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html).


### HOST

const val [HOST](LogAttributes#HOST): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The name of the originating host as defined in metrics. (String) This value is automatically filled by the Datadog framework.


### HTTP_METHOD

const val [HTTP_METHOD](LogAttributes#HTTP_METHOD): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Indicates the desired action to be performed for a given resource. (String)


### HTTP_REFERRER

const val [HTTP_REFERRER](LogAttributes#HTTP_REFERRER): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

HTTP header field that identifies the address of the web page that linked to the resource being requested. (String)


### HTTP_REQUEST_ID

const val [HTTP_REQUEST_ID](LogAttributes#HTTP_REQUEST_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The ID of the HTTP request. (String)


### HTTP_STATUS_CODE

const val [HTTP_STATUS_CODE](LogAttributes#HTTP_STATUS_CODE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The HTTP response status code. (Number)


### HTTP_URL

const val [HTTP_URL](LogAttributes#HTTP_URL): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The URL of the HTTP request. (String)


### HTTP_USERAGENT

const val [HTTP_USERAGENT](LogAttributes#HTTP_USERAGENT): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The User-Agent as it is sent (raw format). (String) This value is automatically filled by the Datadog framework, using the System's &quot;http.agent&quot; property.


### HTTP_VERSION

const val [HTTP_VERSION](LogAttributes#HTTP_VERSION): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The version of HTTP used for the request. (String)


### LOGGER_METHOD_NAME

const val [LOGGER_METHOD_NAME](LogAttributes#LOGGER_METHOD_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The class method name. (String)


### LOGGER_NAME

const val [LOGGER_NAME](LogAttributes#LOGGER_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The name of the logger. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setName |


### LOGGER_THREAD_NAME

const val [LOGGER_THREAD_NAME](LogAttributes#LOGGER_THREAD_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The name of the current thread when the log is fired. (String) This value is filled automatically by the Logger.


### LOGGER_VERSION

const val [LOGGER_VERSION](LogAttributes#LOGGER_VERSION): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The version of the logger. (String) This value is filled automatically by the Logger.


### MESSAGE

const val [MESSAGE](LogAttributes#MESSAGE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The body of the log entry. (String) This value is filled automatically by the Logger.


### NETWORK_CARRIER_ID

const val [NETWORK_CARRIER_ID](LogAttributes#NETWORK_CARRIER_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The unique id of the Carrier attached to the SIM card. (Number) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### NETWORK_CARRIER_NAME

const val [NETWORK_CARRIER_NAME](LogAttributes#NETWORK_CARRIER_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The name of the Carrier attached to the SIM card. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### NETWORK_CLIENT_IP

const val [NETWORK_CLIENT_IP](LogAttributes#NETWORK_CLIENT_IP): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The IP address of the client that initiated the TCP connection. (String) This value is automatically filled by the Datadog framework.


### NETWORK_CLIENT_PORT

const val [NETWORK_CLIENT_PORT](LogAttributes#NETWORK_CLIENT_PORT): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The port of the client that initiated the connection. (Number)


### NETWORK_CONNECTIVITY

const val [NETWORK_CONNECTIVITY](LogAttributes#NETWORK_CONNECTIVITY): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The connectivity status of the device. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### NETWORK_DOWN_KBPS

const val [NETWORK_DOWN_KBPS](LogAttributes#NETWORK_DOWN_KBPS): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The downstream bandwidth for the current network in Kbps. (Number) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### NETWORK_SIGNAL_STRENGTH

const val [NETWORK_SIGNAL_STRENGTH](LogAttributes#NETWORK_SIGNAL_STRENGTH): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The bearer specific signal strength. (Number) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### NETWORK_UP_KBPS

const val [NETWORK_UP_KBPS](LogAttributes#NETWORK_UP_KBPS): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The upstream bandwidth for the current network in Kbps. (Number) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.setNetworkInfoEnabled |


### RUM_ACTION_ID

const val [RUM_ACTION_ID](LogAttributes#RUM_ACTION_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The id of the active RUM Action. (String) This lets the RUM and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithRumEnabled |


### RUM_APPLICATION_ID

const val [RUM_APPLICATION_ID](LogAttributes#RUM_APPLICATION_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The RUM Application ID. (String) This lets the RUM and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithRumEnabled |


### RUM_SESSION_ID

const val [RUM_SESSION_ID](LogAttributes#RUM_SESSION_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The id of the active RUM session. (String) This lets the RUM and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithRumEnabled |


### RUM_VIEW_ID

const val [RUM_VIEW_ID](LogAttributes#RUM_VIEW_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The id of the active RUM View. (String) This lets the RUM and Logs features to be linked. This value is filled automatically by the Logger.

###### See also

| |
|---|
| Logger.Builder.bundleWithRumEnabled |


### SERVICE_NAME

const val [SERVICE_NAME](LogAttributes#SERVICE_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The name of the application or service generating the log events. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| Configuration.Builder.service |
| Logger.Builder.setService |


### SOURCE

const val [SOURCE](LogAttributes#SOURCE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The technology from which the log originated. (String) This value is filled automatically by the Logger.


### SOURCE_TYPE

const val [SOURCE_TYPE](LogAttributes#SOURCE_TYPE): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The source type of an error. Used by cross platform tools to indicate the language or platform that the error originates from, such as Flutter or React Native (String).


### STATUS

const val [STATUS](LogAttributes#STATUS): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The level/severity of a log. (String) This value is filled automatically by the Logger.


### USR_ATTRIBUTES_GROUP

const val [USR_ATTRIBUTES_GROUP](LogAttributes#USR_ATTRIBUTES_GROUP): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Group containing user properties.

###### See also

| |
|---|
| [LogAttributes.USR_EMAIL](LogAttributes#USR_EMAIL) |
| [LogAttributes.USR_ID](LogAttributes#USR_ID) |
| [LogAttributes.USR_NAME](LogAttributes#USR_NAME) |


### USR_EMAIL

const val [USR_EMAIL](LogAttributes#USR_EMAIL): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The user email. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| [SdkCore.setUserInfo](SdkCore) |


### USR_ID

const val [USR_ID](LogAttributes#USR_ID): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The user identifier. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| [SdkCore.setUserInfo](SdkCore) |


### USR_NAME

const val [USR_NAME](LogAttributes#USR_NAME): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The user friendly name. (String) This value is filled automatically by the Logger.

###### See also

| |
|---|
| [SdkCore.setUserInfo](SdkCore) |


### VARIANT

const val [VARIANT](LogAttributes#VARIANT): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

The application variant. (String) This value is filled automatically by the Logger.

