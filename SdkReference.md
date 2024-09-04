
> class [SdkReference](SdkReference)@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)constructor(sdkInstanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, onSdkInstanceCaptured: ([SdkCore](SdkCore)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) = {})

Class establishing the reference to the particular SDK instance by using its name.

Once SDK instance with given name is available (during the [SdkReference.get](SdkReference#get) call), it will be kept in this class and callback onSdkInstanceCaptured will be fired.

Once SDK instance with given name becomes inactive (it is stopped), reference will be automatically cleaned up.

#### Parameters


| | |
|---|---|
| sdkInstanceName | Name of the SDK instance to capture. If no name is provided, default SDK instance will be checked. |
| onSdkInstanceCaptured | Callback which will be fired once SDK instance is acquired. |

## Constructors

### SdkReference


> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

constructor(sdkInstanceName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, onSdkInstanceCaptured: ([SdkCore](SdkCore)) -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) = {})

###### Parameters


| | |
|---|---|
| sdkInstanceName | Name of the SDK instance to capture. If no name is provided, default SDK instance will be checked. |
| onSdkInstanceCaptured | Callback which will be fired once SDK instance is acquired. |

## Functions

### get

> fun [get](SdkReference#get)(): [SdkCore](SdkCore)?

Returns SDK instance if it is acquired, null otherwise.

