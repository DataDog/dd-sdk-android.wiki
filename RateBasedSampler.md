
> class [RateBasedSampler](RateBasedSampler)(sampleRateProvider: () -&gt; [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)) : Sampler

Sampler with the given sample rate which can be fixed or dynamic.

#### Parameters


| | |
|---|---|
| sampleRateProvider | Provider for the sample rate value which will be called each time the sampling decision needs to be made. All the values should be on the scale 0;100. |

## Constructors

### RateBasedSampler

constructor(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html))

constructor(@[FloatRange](https://developer.android.com/reference/kotlin/androidx/annotation/FloatRange.html)(from = 0.0, to = 100.0)sampleRate: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html))

Creates a new instance of [RateBasedSampler](RateBasedSampler) with the given sample rate.

###### Parameters


| | |
|---|---|
| sampleRate | Sample rate to use. |

constructor(sampleRateProvider: () -&gt; [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html))

###### Parameters


| | |
|---|---|
| sampleRateProvider | Provider for the sample rate value which will be called each time the sampling decision needs to be made. All the values should be on the scale 0;100. |

## Functions

### getSampleRate

> open override fun [getSampleRate](RateBasedSampler#getSampleRate)(): [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)


### sample

> open override fun [sample](RateBasedSampler#sample)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

