# ListPlaygroundSessionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]ListPlaygroundSessionsResponsePayloadInner**](ListPlaygroundSessionsResponsePayloadInner.md) |  | [optional] 
**Meta** | Pointer to [**ListAssistantsResponseMeta**](ListAssistantsResponseMeta.md) |  | [optional] 

## Methods

### NewListPlaygroundSessionsResponse

`func NewListPlaygroundSessionsResponse() *ListPlaygroundSessionsResponse`

NewListPlaygroundSessionsResponse instantiates a new ListPlaygroundSessionsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPlaygroundSessionsResponseWithDefaults

`func NewListPlaygroundSessionsResponseWithDefaults() *ListPlaygroundSessionsResponse`

NewListPlaygroundSessionsResponseWithDefaults instantiates a new ListPlaygroundSessionsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListPlaygroundSessionsResponse) GetPayload() []ListPlaygroundSessionsResponsePayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListPlaygroundSessionsResponse) GetPayloadOk() (*[]ListPlaygroundSessionsResponsePayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListPlaygroundSessionsResponse) SetPayload(v []ListPlaygroundSessionsResponsePayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListPlaygroundSessionsResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListPlaygroundSessionsResponse) GetMeta() ListAssistantsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListPlaygroundSessionsResponse) GetMetaOk() (*ListAssistantsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListPlaygroundSessionsResponse) SetMeta(v ListAssistantsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListPlaygroundSessionsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


