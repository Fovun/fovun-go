# ListMessagesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**ListMessagesResponseMeta**](ListMessagesResponseMeta.md) |  | [optional] 
**Payload** | Pointer to [**[]ListMessagesResponsePayloadInner**](ListMessagesResponsePayloadInner.md) |  | [optional] 

## Methods

### NewListMessagesResponse

`func NewListMessagesResponse() *ListMessagesResponse`

NewListMessagesResponse instantiates a new ListMessagesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListMessagesResponseWithDefaults

`func NewListMessagesResponseWithDefaults() *ListMessagesResponse`

NewListMessagesResponseWithDefaults instantiates a new ListMessagesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *ListMessagesResponse) GetMeta() ListMessagesResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListMessagesResponse) GetMetaOk() (*ListMessagesResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListMessagesResponse) SetMeta(v ListMessagesResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListMessagesResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetPayload

`func (o *ListMessagesResponse) GetPayload() []ListMessagesResponsePayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListMessagesResponse) GetPayloadOk() (*[]ListMessagesResponsePayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListMessagesResponse) SetPayload(v []ListMessagesResponsePayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListMessagesResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


