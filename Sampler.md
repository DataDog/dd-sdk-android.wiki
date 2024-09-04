
> interface [Sampler](Sampler)

Interface representing the sampling.

#### Inheritors

| |
|---|
| [RateBasedSampler](RateBasedSampler) |

## Functions

### getSampleRate


> @[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)

abstract fun [getSampleRate](Sampler#getSampleRate)(): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)?

###### Return

the sample rate if applicable, as a float between 0 and 100, or null if not applicable


### sample

abstract fun [sample](Sampler#sample)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Sampling method.

###### Return

true if you want to keep the value, false otherwise.

