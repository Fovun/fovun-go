# ListConversationsResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**ListConversationsResponseDataMeta**](ListConversationsResponseDataMeta.md) |  | [optional] 
**Payload** | Pointer to [**[]ListConversationsResponseDataPayloadInner**](ListConversationsResponseDataPayloadInner.md) |  | [optional] 

## Methods

### NewListConversationsResponseData

`func NewListConversationsResponseData() *ListConversationsResponseData`

NewListConversationsResponseData instantiates a new ListConversationsResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListConversationsResponseDataWithDefaults

`func NewListConversationsResponseDataWithDefaults() *ListConversationsResponseData`

NewListConversationsResponseDataWithDefaults instantiates a new ListConversationsResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *ListConversationsResponseData) GetMeta() ListConversationsResponseDataMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListConversationsResponseData) GetMetaOk() (*ListConversationsResponseDataMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListConversationsResponseData) SetMeta(v ListConversationsResponseDataMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListConversationsResponseData) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetPayload

`func (o *ListConversationsResponseData) GetPayload() []ListConversationsResponseDataPayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListConversationsResponseData) GetPayloadOk() (*[]ListConversationsResponseDataPayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListConversationsResponseData) SetPayload(v []ListConversationsResponseDataPayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListConversationsResponseData) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


