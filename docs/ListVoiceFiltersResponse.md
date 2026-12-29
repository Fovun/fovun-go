# ListVoiceFiltersResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | Pointer to **int32** |  | [optional] 
**Languages** | Pointer to [**[]ListVoiceFiltersResponseLanguagesInner**](ListVoiceFiltersResponseLanguagesInner.md) |  | [optional] 
**Genders** | Pointer to [**[]ListVoiceFiltersResponseGendersInner**](ListVoiceFiltersResponseGendersInner.md) |  | [optional] 
**UseCases** | Pointer to [**[]ListVoiceFiltersResponseGendersInner**](ListVoiceFiltersResponseGendersInner.md) |  | [optional] 
**TelephonyCount** | Pointer to **int32** |  | [optional] 

## Methods

### NewListVoiceFiltersResponse

`func NewListVoiceFiltersResponse() *ListVoiceFiltersResponse`

NewListVoiceFiltersResponse instantiates a new ListVoiceFiltersResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListVoiceFiltersResponseWithDefaults

`func NewListVoiceFiltersResponseWithDefaults() *ListVoiceFiltersResponse`

NewListVoiceFiltersResponseWithDefaults instantiates a new ListVoiceFiltersResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotal

`func (o *ListVoiceFiltersResponse) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ListVoiceFiltersResponse) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ListVoiceFiltersResponse) SetTotal(v int32)`

SetTotal sets Total field to given value.

### HasTotal

`func (o *ListVoiceFiltersResponse) HasTotal() bool`

HasTotal returns a boolean if a field has been set.

### GetLanguages

`func (o *ListVoiceFiltersResponse) GetLanguages() []ListVoiceFiltersResponseLanguagesInner`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *ListVoiceFiltersResponse) GetLanguagesOk() (*[]ListVoiceFiltersResponseLanguagesInner, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *ListVoiceFiltersResponse) SetLanguages(v []ListVoiceFiltersResponseLanguagesInner)`

SetLanguages sets Languages field to given value.

### HasLanguages

`func (o *ListVoiceFiltersResponse) HasLanguages() bool`

HasLanguages returns a boolean if a field has been set.

### GetGenders

`func (o *ListVoiceFiltersResponse) GetGenders() []ListVoiceFiltersResponseGendersInner`

GetGenders returns the Genders field if non-nil, zero value otherwise.

### GetGendersOk

`func (o *ListVoiceFiltersResponse) GetGendersOk() (*[]ListVoiceFiltersResponseGendersInner, bool)`

GetGendersOk returns a tuple with the Genders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenders

`func (o *ListVoiceFiltersResponse) SetGenders(v []ListVoiceFiltersResponseGendersInner)`

SetGenders sets Genders field to given value.

### HasGenders

`func (o *ListVoiceFiltersResponse) HasGenders() bool`

HasGenders returns a boolean if a field has been set.

### GetUseCases

`func (o *ListVoiceFiltersResponse) GetUseCases() []ListVoiceFiltersResponseGendersInner`

GetUseCases returns the UseCases field if non-nil, zero value otherwise.

### GetUseCasesOk

`func (o *ListVoiceFiltersResponse) GetUseCasesOk() (*[]ListVoiceFiltersResponseGendersInner, bool)`

GetUseCasesOk returns a tuple with the UseCases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseCases

`func (o *ListVoiceFiltersResponse) SetUseCases(v []ListVoiceFiltersResponseGendersInner)`

SetUseCases sets UseCases field to given value.

### HasUseCases

`func (o *ListVoiceFiltersResponse) HasUseCases() bool`

HasUseCases returns a boolean if a field has been set.

### GetTelephonyCount

`func (o *ListVoiceFiltersResponse) GetTelephonyCount() int32`

GetTelephonyCount returns the TelephonyCount field if non-nil, zero value otherwise.

### GetTelephonyCountOk

`func (o *ListVoiceFiltersResponse) GetTelephonyCountOk() (*int32, bool)`

GetTelephonyCountOk returns a tuple with the TelephonyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTelephonyCount

`func (o *ListVoiceFiltersResponse) SetTelephonyCount(v int32)`

SetTelephonyCount sets TelephonyCount field to given value.

### HasTelephonyCount

`func (o *ListVoiceFiltersResponse) HasTelephonyCount() bool`

HasTelephonyCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


