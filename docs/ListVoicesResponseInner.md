# ListVoicesResponseInner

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

### NewListVoicesResponseInner

`func NewListVoicesResponseInner() *ListVoicesResponseInner`

NewListVoicesResponseInner instantiates a new ListVoicesResponseInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListVoicesResponseInnerWithDefaults

`func NewListVoicesResponseInnerWithDefaults() *ListVoicesResponseInner`

NewListVoicesResponseInnerWithDefaults instantiates a new ListVoicesResponseInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUid

`func (o *ListVoicesResponseInner) GetUid() string`

GetUid returns the Uid field if non-nil, zero value otherwise.

### GetUidOk

`func (o *ListVoicesResponseInner) GetUidOk() (*string, bool)`

GetUidOk returns a tuple with the Uid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUid

`func (o *ListVoicesResponseInner) SetUid(v string)`

SetUid sets Uid field to given value.

### HasUid

`func (o *ListVoicesResponseInner) HasUid() bool`

HasUid returns a boolean if a field has been set.

### GetName

`func (o *ListVoicesResponseInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListVoicesResponseInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListVoicesResponseInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListVoicesResponseInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *ListVoicesResponseInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListVoicesResponseInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListVoicesResponseInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ListVoicesResponseInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetGender

`func (o *ListVoicesResponseInner) GetGender() string`

GetGender returns the Gender field if non-nil, zero value otherwise.

### GetGenderOk

`func (o *ListVoicesResponseInner) GetGenderOk() (*string, bool)`

GetGenderOk returns a tuple with the Gender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGender

`func (o *ListVoicesResponseInner) SetGender(v string)`

SetGender sets Gender field to given value.

### HasGender

`func (o *ListVoicesResponseInner) HasGender() bool`

HasGender returns a boolean if a field has been set.

### GetAge

`func (o *ListVoicesResponseInner) GetAge() string`

GetAge returns the Age field if non-nil, zero value otherwise.

### GetAgeOk

`func (o *ListVoicesResponseInner) GetAgeOk() (*string, bool)`

GetAgeOk returns a tuple with the Age field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAge

`func (o *ListVoicesResponseInner) SetAge(v string)`

SetAge sets Age field to given value.

### HasAge

`func (o *ListVoicesResponseInner) HasAge() bool`

HasAge returns a boolean if a field has been set.

### GetLanguage

`func (o *ListVoicesResponseInner) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *ListVoicesResponseInner) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *ListVoicesResponseInner) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *ListVoicesResponseInner) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### GetLocale

`func (o *ListVoicesResponseInner) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *ListVoicesResponseInner) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *ListVoicesResponseInner) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *ListVoicesResponseInner) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetRank

`func (o *ListVoicesResponseInner) GetRank() float32`

GetRank returns the Rank field if non-nil, zero value otherwise.

### GetRankOk

`func (o *ListVoicesResponseInner) GetRankOk() (*float32, bool)`

GetRankOk returns a tuple with the Rank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRank

`func (o *ListVoicesResponseInner) SetRank(v float32)`

SetRank sets Rank field to given value.

### HasRank

`func (o *ListVoicesResponseInner) HasRank() bool`

HasRank returns a boolean if a field has been set.

### GetIsCatalog

`func (o *ListVoicesResponseInner) GetIsCatalog() bool`

GetIsCatalog returns the IsCatalog field if non-nil, zero value otherwise.

### GetIsCatalogOk

`func (o *ListVoicesResponseInner) GetIsCatalogOk() (*bool, bool)`

GetIsCatalogOk returns a tuple with the IsCatalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCatalog

`func (o *ListVoicesResponseInner) SetIsCatalog(v bool)`

SetIsCatalog sets IsCatalog field to given value.

### HasIsCatalog

`func (o *ListVoicesResponseInner) HasIsCatalog() bool`

HasIsCatalog returns a boolean if a field has been set.

### GetTags

`func (o *ListVoicesResponseInner) GetTags() []ListVoicesResponseInnerTagsInner`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ListVoicesResponseInner) GetTagsOk() (*[]ListVoicesResponseInnerTagsInner, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ListVoicesResponseInner) SetTags(v []ListVoicesResponseInnerTagsInner)`

SetTags sets Tags field to given value.

### HasTags

`func (o *ListVoicesResponseInner) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetPreviewSamples

`func (o *ListVoicesResponseInner) GetPreviewSamples() []ListVoicesResponseInnerPreviewSamplesInner`

GetPreviewSamples returns the PreviewSamples field if non-nil, zero value otherwise.

### GetPreviewSamplesOk

`func (o *ListVoicesResponseInner) GetPreviewSamplesOk() (*[]ListVoicesResponseInnerPreviewSamplesInner, bool)`

GetPreviewSamplesOk returns a tuple with the PreviewSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewSamples

`func (o *ListVoicesResponseInner) SetPreviewSamples(v []ListVoicesResponseInnerPreviewSamplesInner)`

SetPreviewSamples sets PreviewSamples field to given value.

### HasPreviewSamples

`func (o *ListVoicesResponseInner) HasPreviewSamples() bool`

HasPreviewSamples returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


