# AskAssistantResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Response** | Pointer to **string** |  | [optional] 
**Reasoning** | Pointer to **string** |  | [optional] 
**ToolCallMessages** | Pointer to [**[]AskAssistantResponseToolCallMessagesInner**](AskAssistantResponseToolCallMessagesInner.md) |  | [optional] 
**PlaygroundSessionId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewAskAssistantResponse

`func NewAskAssistantResponse() *AskAssistantResponse`

NewAskAssistantResponse instantiates a new AskAssistantResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAskAssistantResponseWithDefaults

`func NewAskAssistantResponseWithDefaults() *AskAssistantResponse`

NewAskAssistantResponseWithDefaults instantiates a new AskAssistantResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResponse

`func (o *AskAssistantResponse) GetResponse() string`

GetResponse returns the Response field if non-nil, zero value otherwise.

### GetResponseOk

`func (o *AskAssistantResponse) GetResponseOk() (*string, bool)`

GetResponseOk returns a tuple with the Response field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponse

`func (o *AskAssistantResponse) SetResponse(v string)`

SetResponse sets Response field to given value.

### HasResponse

`func (o *AskAssistantResponse) HasResponse() bool`

HasResponse returns a boolean if a field has been set.

### GetReasoning

`func (o *AskAssistantResponse) GetReasoning() string`

GetReasoning returns the Reasoning field if non-nil, zero value otherwise.

### GetReasoningOk

`func (o *AskAssistantResponse) GetReasoningOk() (*string, bool)`

GetReasoningOk returns a tuple with the Reasoning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasoning

`func (o *AskAssistantResponse) SetReasoning(v string)`

SetReasoning sets Reasoning field to given value.

### HasReasoning

`func (o *AskAssistantResponse) HasReasoning() bool`

HasReasoning returns a boolean if a field has been set.

### GetToolCallMessages

`func (o *AskAssistantResponse) GetToolCallMessages() []AskAssistantResponseToolCallMessagesInner`

GetToolCallMessages returns the ToolCallMessages field if non-nil, zero value otherwise.

### GetToolCallMessagesOk

`func (o *AskAssistantResponse) GetToolCallMessagesOk() (*[]AskAssistantResponseToolCallMessagesInner, bool)`

GetToolCallMessagesOk returns a tuple with the ToolCallMessages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolCallMessages

`func (o *AskAssistantResponse) SetToolCallMessages(v []AskAssistantResponseToolCallMessagesInner)`

SetToolCallMessages sets ToolCallMessages field to given value.

### HasToolCallMessages

`func (o *AskAssistantResponse) HasToolCallMessages() bool`

HasToolCallMessages returns a boolean if a field has been set.

### GetPlaygroundSessionId

`func (o *AskAssistantResponse) GetPlaygroundSessionId() string`

GetPlaygroundSessionId returns the PlaygroundSessionId field if non-nil, zero value otherwise.

### GetPlaygroundSessionIdOk

`func (o *AskAssistantResponse) GetPlaygroundSessionIdOk() (*string, bool)`

GetPlaygroundSessionIdOk returns a tuple with the PlaygroundSessionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaygroundSessionId

`func (o *AskAssistantResponse) SetPlaygroundSessionId(v string)`

SetPlaygroundSessionId sets PlaygroundSessionId field to given value.

### HasPlaygroundSessionId

`func (o *AskAssistantResponse) HasPlaygroundSessionId() bool`

HasPlaygroundSessionId returns a boolean if a field has been set.

### SetPlaygroundSessionIdNil

`func (o *AskAssistantResponse) SetPlaygroundSessionIdNil(b bool)`

 SetPlaygroundSessionIdNil sets the value for PlaygroundSessionId to be an explicit nil

### UnsetPlaygroundSessionId
`func (o *AskAssistantResponse) UnsetPlaygroundSessionId()`

UnsetPlaygroundSessionId ensures that no value is present for PlaygroundSessionId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


