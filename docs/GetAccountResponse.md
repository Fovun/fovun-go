# GetAccountResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Settings** | Pointer to **map[string]interface{}** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**CustomAttributes** | Pointer to [**GetAccountResponseCustomAttributes**](GetAccountResponseCustomAttributes.md) |  | [optional] 
**Domain** | Pointer to **NullableString** |  | [optional] 
**Features** | Pointer to [**GetAccountResponseFeatures**](GetAccountResponseFeatures.md) |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**Locale** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**SupportEmail** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**CacheKeys** | Pointer to [**GetAccountResponseCacheKeys**](GetAccountResponseCacheKeys.md) |  | [optional] 
**LatestChatwootVersion** | Pointer to **NullableString** |  | [optional] 
**SubscribedFeatures** | Pointer to **[]interface{}** |  | [optional] 

## Methods

### NewGetAccountResponse

`func NewGetAccountResponse() *GetAccountResponse`

NewGetAccountResponse instantiates a new GetAccountResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAccountResponseWithDefaults

`func NewGetAccountResponseWithDefaults() *GetAccountResponse`

NewGetAccountResponseWithDefaults instantiates a new GetAccountResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSettings

`func (o *GetAccountResponse) GetSettings() map[string]interface{}`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *GetAccountResponse) GetSettingsOk() (*map[string]interface{}, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *GetAccountResponse) SetSettings(v map[string]interface{})`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *GetAccountResponse) HasSettings() bool`

HasSettings returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetAccountResponse) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetAccountResponse) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetAccountResponse) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetAccountResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetCustomAttributes

`func (o *GetAccountResponse) GetCustomAttributes() GetAccountResponseCustomAttributes`

GetCustomAttributes returns the CustomAttributes field if non-nil, zero value otherwise.

### GetCustomAttributesOk

`func (o *GetAccountResponse) GetCustomAttributesOk() (*GetAccountResponseCustomAttributes, bool)`

GetCustomAttributesOk returns a tuple with the CustomAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomAttributes

`func (o *GetAccountResponse) SetCustomAttributes(v GetAccountResponseCustomAttributes)`

SetCustomAttributes sets CustomAttributes field to given value.

### HasCustomAttributes

`func (o *GetAccountResponse) HasCustomAttributes() bool`

HasCustomAttributes returns a boolean if a field has been set.

### GetDomain

`func (o *GetAccountResponse) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *GetAccountResponse) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *GetAccountResponse) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *GetAccountResponse) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### SetDomainNil

`func (o *GetAccountResponse) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *GetAccountResponse) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetFeatures

`func (o *GetAccountResponse) GetFeatures() GetAccountResponseFeatures`

GetFeatures returns the Features field if non-nil, zero value otherwise.

### GetFeaturesOk

`func (o *GetAccountResponse) GetFeaturesOk() (*GetAccountResponseFeatures, bool)`

GetFeaturesOk returns a tuple with the Features field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatures

`func (o *GetAccountResponse) SetFeatures(v GetAccountResponseFeatures)`

SetFeatures sets Features field to given value.

### HasFeatures

`func (o *GetAccountResponse) HasFeatures() bool`

HasFeatures returns a boolean if a field has been set.

### GetId

`func (o *GetAccountResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetAccountResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetAccountResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetAccountResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetLocale

`func (o *GetAccountResponse) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *GetAccountResponse) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *GetAccountResponse) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *GetAccountResponse) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetName

`func (o *GetAccountResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetAccountResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetAccountResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetAccountResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSupportEmail

`func (o *GetAccountResponse) GetSupportEmail() string`

GetSupportEmail returns the SupportEmail field if non-nil, zero value otherwise.

### GetSupportEmailOk

`func (o *GetAccountResponse) GetSupportEmailOk() (*string, bool)`

GetSupportEmailOk returns a tuple with the SupportEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportEmail

`func (o *GetAccountResponse) SetSupportEmail(v string)`

SetSupportEmail sets SupportEmail field to given value.

### HasSupportEmail

`func (o *GetAccountResponse) HasSupportEmail() bool`

HasSupportEmail returns a boolean if a field has been set.

### GetStatus

`func (o *GetAccountResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GetAccountResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GetAccountResponse) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *GetAccountResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetCacheKeys

`func (o *GetAccountResponse) GetCacheKeys() GetAccountResponseCacheKeys`

GetCacheKeys returns the CacheKeys field if non-nil, zero value otherwise.

### GetCacheKeysOk

`func (o *GetAccountResponse) GetCacheKeysOk() (*GetAccountResponseCacheKeys, bool)`

GetCacheKeysOk returns a tuple with the CacheKeys field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCacheKeys

`func (o *GetAccountResponse) SetCacheKeys(v GetAccountResponseCacheKeys)`

SetCacheKeys sets CacheKeys field to given value.

### HasCacheKeys

`func (o *GetAccountResponse) HasCacheKeys() bool`

HasCacheKeys returns a boolean if a field has been set.

### GetLatestChatwootVersion

`func (o *GetAccountResponse) GetLatestChatwootVersion() string`

GetLatestChatwootVersion returns the LatestChatwootVersion field if non-nil, zero value otherwise.

### GetLatestChatwootVersionOk

`func (o *GetAccountResponse) GetLatestChatwootVersionOk() (*string, bool)`

GetLatestChatwootVersionOk returns a tuple with the LatestChatwootVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestChatwootVersion

`func (o *GetAccountResponse) SetLatestChatwootVersion(v string)`

SetLatestChatwootVersion sets LatestChatwootVersion field to given value.

### HasLatestChatwootVersion

`func (o *GetAccountResponse) HasLatestChatwootVersion() bool`

HasLatestChatwootVersion returns a boolean if a field has been set.

### SetLatestChatwootVersionNil

`func (o *GetAccountResponse) SetLatestChatwootVersionNil(b bool)`

 SetLatestChatwootVersionNil sets the value for LatestChatwootVersion to be an explicit nil

### UnsetLatestChatwootVersion
`func (o *GetAccountResponse) UnsetLatestChatwootVersion()`

UnsetLatestChatwootVersion ensures that no value is present for LatestChatwootVersion, not even an explicit nil
### GetSubscribedFeatures

`func (o *GetAccountResponse) GetSubscribedFeatures() []interface{}`

GetSubscribedFeatures returns the SubscribedFeatures field if non-nil, zero value otherwise.

### GetSubscribedFeaturesOk

`func (o *GetAccountResponse) GetSubscribedFeaturesOk() (*[]interface{}, bool)`

GetSubscribedFeaturesOk returns a tuple with the SubscribedFeatures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscribedFeatures

`func (o *GetAccountResponse) SetSubscribedFeatures(v []interface{})`

SetSubscribedFeatures sets SubscribedFeatures field to given value.

### HasSubscribedFeatures

`func (o *GetAccountResponse) HasSubscribedFeatures() bool`

HasSubscribedFeatures returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


