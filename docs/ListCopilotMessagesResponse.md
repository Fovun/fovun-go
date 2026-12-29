# ListCopilotMessagesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]ListCopilotMessagesResponsePayloadInner**](ListCopilotMessagesResponsePayloadInner.md) |  | [optional] 
**Meta** | Pointer to [**ListAssistantsResponseMeta**](ListAssistantsResponseMeta.md) |  | [optional] 

## Methods

### NewListCopilotMessagesResponse

`func NewListCopilotMessagesResponse() *ListCopilotMessagesResponse`

NewListCopilotMessagesResponse instantiates a new ListCopilotMessagesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListCopilotMessagesResponseWithDefaults

`func NewListCopilotMessagesResponseWithDefaults() *ListCopilotMessagesResponse`

NewListCopilotMessagesResponseWithDefaults instantiates a new ListCopilotMessagesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListCopilotMessagesResponse) GetPayload() []ListCopilotMessagesResponsePayloadInner`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListCopilotMessagesResponse) GetPayloadOk() (*[]ListCopilotMessagesResponsePayloadInner, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListCopilotMessagesResponse) SetPayload(v []ListCopilotMessagesResponsePayloadInner)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListCopilotMessagesResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListCopilotMessagesResponse) GetMeta() ListAssistantsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListCopilotMessagesResponse) GetMetaOk() (*ListAssistantsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListCopilotMessagesResponse) SetMeta(v ListAssistantsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListCopilotMessagesResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


