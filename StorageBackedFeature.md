
> interface [StorageBackedFeature](StorageBackedFeature) : [Feature](Feature)

Interface to be implemented by the feature, which requires storage, to be registered with SdkCore.

## Properties

### requestFactory

abstract val [requestFactory](StorageBackedFeature#requestFactory): RequestFactory

Provides an instance of RequestFactory for the given feature. Will be called before [Feature.onInitialize](Feature).


### storageConfiguration

abstract val [storageConfiguration](StorageBackedFeature#storageConfiguration): FeatureStorageConfiguration

Provides storage configuration for the given feature. Will be called before [Feature.onInitialize](Feature).

