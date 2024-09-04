
> interface [BuildSdkVersionProvider](BuildSdkVersionProvider)

Wrapper around [Build.VERSION.SDK_INT](https://developer.android.com/reference/kotlin/android/os/Build.VERSION.html#sdk_int) in order to simplify mocking in tests.

FOR INTERNAL USAGE ONLY. THIS INTERFACE CONTENT MAY CHANGE WITHOUT NOTICE.

## Types

[BuildSdkVersionProvider.Companion](BuildSdkVersionProvider.Companion)

## Properties

### version

abstract val [version](BuildSdkVersionProvider#version): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

Value of [Build.VERSION.SDK_INT](https://developer.android.com/reference/kotlin/android/os/Build.VERSION.html#sdk_int).

