# ListScenariosResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]ListScenariosResponsePayloadInner**](ListScenariosResponsePayloadInner.md) |  | [optional] 
**Meta** | Pointer to [**ListAssistantsResponseMeta**](ListAssistantsResponseMeta.md) |  | [optional] 

## Methods

### NewListScenariosResponse

`func NewListScenariosResponse() *ListScenariosResponse`

NewListScenariosResponse instantiates a new ListScenariosResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListScenariosResponseWithDefaults

`func NewListScenariosResponseWithDefaults() *ListScenariosResponse`

NewListScenariosResponseWithDefaults instantiates a new ListScenariosResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListScenariosResponse) GetPayload() []ListScenariosResponsePayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListScenariosResponse) GetPayloadOk() (*[]ListScenariosResponsePayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListScenariosResponse) SetPayload(v []ListScenariosResponsePayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListScenariosResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListScenariosResponse) GetMeta() ListAssistantsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListScenariosResponse) GetMetaOk() (*ListAssistantsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListScenariosResponse) SetMeta(v ListAssistantsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListScenariosResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


