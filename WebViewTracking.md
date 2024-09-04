
> object [WebViewTracking](WebViewTracking)

An entry point to Datadog WebView Tracking feature.

## Types

[WebViewTracking._InternalWebViewProxy](WebViewTracking._InternalWebViewProxy)

## Functions

### enable


> @[MainThread](https://developer.android.com/reference/kotlin/androidx/annotation/MainThread.html)

> @[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)

> @[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)

> fun [enable](WebViewTracking#enable)(webView: [WebView](https://developer.android.com/reference/kotlin/android/webkit/WebView.html), allowedHosts: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;, @[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)logsSampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) = 100.0f, sdkCore: SdkCore = Datadog.getInstance())

Attach the bridge to track events from the WebView as part of the same session. This method must be called from the Main Thread. Please note that:

- 
   you need to enable the JavaScript support in the WebView settings for this feature to be functional:

```kotlin
webView.settings.javaScriptEnabled = true
```

- 
   by default, navigation will happen outside of your application (in a browser or a different app). To prevent that and ensure Datadog can track the full WebView user journey, attach a [android.webkit.WebViewClient](https://developer.android.com/reference/kotlin/android/webkit/WebViewClient.html) to your WebView, as follow:

```kotlin
webView.webViewClient = WebViewClient()
```

The WebView events will not be tracked unless the web page's URL Host is part of the list of allowed hosts.

###### Parameters


| | |
|---|---|
| webView | the webView on which to attach the bridge. |
| allowedHosts | a list of all the hosts that you want to track when loaded in the WebView (e.g.: `listOf("example.com", "example.net")`). |
| logsSampleRate | the sample rate for logs coming from the WebView, in percent. A value of `30` means we'll send 30% of the logs. If value is `0`, no logs will be sent to Datadog. Default is 100.0 (ie: all logs are sent). |
| sdkCore | SDK instance on which to attach the bridge. [More here](https://developer.android.com/guide/webapps/webview#HandlingNavigation). |

