
> class [_RumInternalProxy](_RumInternalProxy)

This class exposes internal methods that are used by other Datadog modules and cross platform frameworks. It is not meant for public use.

DO NOT USE this class or its methods if you are not working on the internals of the Datadog SDK or one of the cross platform frameworks.

Methods, members, and functionality of this class  are subject to change without notice, as they are not considered part of the public interface of the Datadog SDK.

## Types

[_RumInternalProxy.Companion](_RumInternalProxy.Companion)

## Functions

### addLongTask

> fun [addLongTask](_RumInternalProxy#addLongTask)(durationNs: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), target: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))


### setSyntheticsAttribute

> fun [setSyntheticsAttribute](_RumInternalProxy#setSyntheticsAttribute)(testId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, resultId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?)


### updatePerformanceMetric

> fun [updatePerformanceMetric](_RumInternalProxy#updatePerformanceMetric)(metric: [RumPerformanceMetric](RumPerformanceMetric), value: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html))

