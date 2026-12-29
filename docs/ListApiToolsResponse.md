# ListApiToolsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]ListApiToolsResponsePayloadInner**](ListApiToolsResponsePayloadInner.md) |  | [optional] 
**Meta** | Pointer to [**ListAssistantsResponseMeta**](ListAssistantsResponseMeta.md) |  | [optional] 

## Methods

### NewListApiToolsResponse

`func NewListApiToolsResponse() *ListApiToolsResponse`

NewListApiToolsResponse instantiates a new ListApiToolsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListApiToolsResponseWithDefaults

`func NewListApiToolsResponseWithDefaults() *ListApiToolsResponse`

NewListApiToolsResponseWithDefaults instantiates a new ListApiToolsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListApiToolsResponse) GetPayload() []ListApiToolsResponsePayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListApiToolsResponse) GetPayloadOk() (*[]ListApiToolsResponsePayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListApiToolsResponse) SetPayload(v []ListApiToolsResponsePayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListApiToolsResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListApiToolsResponse) GetMeta() ListAssistantsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListApiToolsResponse) GetMetaOk() (*ListAssistantsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListApiToolsResponse) SetMeta(v ListAssistantsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListApiToolsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


