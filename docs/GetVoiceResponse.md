# GetVoiceResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uid** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Gender** | Pointer to **string** |  | [optional] 
**Age** | Pointer to **string** |  | [optional] 
**Language** | Pointer to **string** |  | [optional] 
**Locale** | Pointer to **string** |  | [optional] 
**Rank** | Pointer to **float32** |  | [optional] 
**IsCatalog** | Pointer to **bool** |  | [optional] 
**Tags** | Pointer to [**[]ListVoicesResponseInnerTagsInner**](ListVoicesResponseInnerTagsInner.md) |  | [optional] 
**PreviewSamples** | Pointer to [**[]ListVoicesResponseInnerPreviewSamplesInner**](ListVoicesResponseInnerPreviewSamplesInner.md) |  | [optional] 

## Methods

### NewGetVoiceResponse

`func NewGetVoiceResponse() *GetVoiceResponse`

NewGetVoiceResponse instantiates a new GetVoiceResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetVoiceResponseWithDefaults

`func NewGetVoiceResponseWithDefaults() *GetVoiceResponse`

NewGetVoiceResponseWithDefaults instantiates a new GetVoiceResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUid

`func (o *GetVoiceResponse) GetUid() string`

GetUid returns the Uid field if non-nil, zero value otherwise.

### GetUidOk

`func (o *GetVoiceResponse) GetUidOk() (*string, bool)`

GetUidOk returns a tuple with the Uid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUid

`func (o *GetVoiceResponse) SetUid(v string)`

SetUid sets Uid field to given value.

### HasUid

`func (o *GetVoiceResponse) HasUid() bool`

HasUid returns a boolean if a field has been set.

### GetName

`func (o *GetVoiceResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetVoiceResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetVoiceResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetVoiceResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *GetVoiceResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetVoiceResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetVoiceResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetVoiceResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetGender

`func (o *GetVoiceResponse) GetGender() string`

GetGender returns the Gender field if non-nil, zero value otherwise.

### GetGenderOk

`func (o *GetVoiceResponse) GetGenderOk() (*string, bool)`

GetGenderOk returns a tuple with the Gender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGender

`func (o *GetVoiceResponse) SetGender(v string)`

SetGender sets Gender field to given value.

### HasGender

`func (o *GetVoiceResponse) HasGender() bool`

HasGender returns a boolean if a field has been set.

### GetAge

`func (o *GetVoiceResponse) GetAge() string`

GetAge returns the Age field if non-nil, zero value otherwise.

### GetAgeOk

`func (o *GetVoiceResponse) GetAgeOk() (*string, bool)`

GetAgeOk returns a tuple with the Age field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAge

`func (o *GetVoiceResponse) SetAge(v string)`

SetAge sets Age field to given value.

### HasAge

`func (o *GetVoiceResponse) HasAge() bool`

HasAge returns a boolean if a field has been set.

### GetLanguage

`func (o *GetVoiceResponse) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *GetVoiceResponse) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *GetVoiceResponse) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *GetVoiceResponse) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### GetLocale

`func (o *GetVoiceResponse) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *GetVoiceResponse) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *GetVoiceResponse) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *GetVoiceResponse) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetRank

`func (o *GetVoiceResponse) GetRank() float32`

GetRank returns the Rank field if non-nil, zero value otherwise.

### GetRankOk

`func (o *GetVoiceResponse) GetRankOk() (*float32, bool)`

GetRankOk returns a tuple with the Rank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRank

`func (o *GetVoiceResponse) SetRank(v float32)`

SetRank sets Rank field to given value.

### HasRank

`func (o *GetVoiceResponse) HasRank() bool`

HasRank returns a boolean if a field has been set.

### GetIsCatalog

`func (o *GetVoiceResponse) GetIsCatalog() bool`

GetIsCatalog returns the IsCatalog field if non-nil, zero value otherwise.

### GetIsCatalogOk

`func (o *GetVoiceResponse) GetIsCatalogOk() (*bool, bool)`

GetIsCatalogOk returns a tuple with the IsCatalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCatalog

`func (o *GetVoiceResponse) SetIsCatalog(v bool)`

SetIsCatalog sets IsCatalog field to given value.

### HasIsCatalog

`func (o *GetVoiceResponse) HasIsCatalog() bool`

HasIsCatalog returns a boolean if a field has been set.

### GetTags

`func (o *GetVoiceResponse) GetTags() []ListVoicesResponseInnerTagsInner`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *GetVoiceResponse) GetTagsOk() (*[]ListVoicesResponseInnerTagsInner, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *GetVoiceResponse) SetTags(v []ListVoicesResponseInnerTagsInner)`

SetTags sets Tags field to given value.

### HasTags

`func (o *GetVoiceResponse) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetPreviewSamples

`func (o *GetVoiceResponse) GetPreviewSamples() []ListVoicesResponseInnerPreviewSamplesInner`

GetPreviewSamples returns the PreviewSamples field if non-nil, zero value otherwise.

### GetPreviewSamplesOk

`func (o *GetVoiceResponse) GetPreviewSamplesOk() (*[]ListVoicesResponseInnerPreviewSamplesInner, bool)`

GetPreviewSamplesOk returns a tuple with the PreviewSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewSamples

`func (o *GetVoiceResponse) SetPreviewSamples(v []ListVoicesResponseInnerPreviewSamplesInner)`

SetPreviewSamples sets PreviewSamples field to given value.

### HasPreviewSamples

`func (o *GetVoiceResponse) HasPreviewSamples() bool`

HasPreviewSamples returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


