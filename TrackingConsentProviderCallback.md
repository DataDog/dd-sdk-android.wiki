
> interface [TrackingConsentProviderCallback](TrackingConsentProviderCallback)

A TrackingConsentProvider callback. It is going to be called whenever the tracking consent was changed.

#### See also

| |
|---|
| [TrackingConsent.PENDING](TrackingConsent) |
| [TrackingConsent.GRANTED](TrackingConsent) |
| [TrackingConsent.NOT_GRANTED](TrackingConsent) |

## Functions

### onConsentUpdated

abstract fun [onConsentUpdated](TrackingConsentProviderCallback#onConsentUpdated)(previousConsent: [TrackingConsent](TrackingConsent), newConsent: [TrackingConsent](TrackingConsent))

Notifies whenever the [TrackingConsent](TrackingConsent) was changed.

###### Parameters


| | |
|---|---|
| previousConsent | the previous value of the [TrackingConsent](TrackingConsent) |
| newConsent | the new value of the [TrackingConsent](TrackingConsent) |

###### See also

| |
|---|
| [TrackingConsent.PENDING](TrackingConsent) |
| [TrackingConsent.GRANTED](TrackingConsent) |
| [TrackingConsent.NOT_GRANTED](TrackingConsent) |

