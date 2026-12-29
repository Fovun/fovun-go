# AskAssistantRequestAssistant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessageContent** | Pointer to **string** |  | [optional] 
**MessageHistory** | Pointer to [**[]AskAssistantRequestAssistantMessageHistoryInner**](AskAssistantRequestAssistantMessageHistoryInner.md) |  | [optional] 

## Methods

### NewAskAssistantRequestAssistant

`func NewAskAssistantRequestAssistant() *AskAssistantRequestAssistant`

NewAskAssistantRequestAssistant instantiates a new AskAssistantRequestAssistant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAskAssistantRequestAssistantWithDefaults

`func NewAskAssistantRequestAssistantWithDefaults() *AskAssistantRequestAssistant`

NewAskAssistantRequestAssistantWithDefaults instantiates a new AskAssistantRequestAssistant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessageContent

`func (o *AskAssistantRequestAssistant) GetMessageContent() string`

GetMessageContent returns the MessageContent field if non-nil, zero value otherwise.

### GetMessageContentOk

`func (o *AskAssistantRequestAssistant) GetMessageContentOk() (*string, bool)`

GetMessageContentOk returns a tuple with the MessageContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageContent

`func (o *AskAssistantRequestAssistant) SetMessageContent(v string)`

SetMessageContent sets MessageContent field to given value.

### HasMessageContent

`func (o *AskAssistantRequestAssistant) HasMessageContent() bool`

HasMessageContent returns a boolean if a field has been set.

### GetMessageHistory

`func (o *AskAssistantRequestAssistant) GetMessageHistory() []AskAssistantRequestAssistantMessageHistoryInner`

GetMessageHistory returns the MessageHistory field if non-nil, zero value otherwise.

### GetMessageHistoryOk

`func (o *AskAssistantRequestAssistant) GetMessageHistoryOk() (*[]AskAssistantRequestAssistantMessageHistoryInner, bool)`

GetMessageHistoryOk returns a tuple with the MessageHistory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageHistory

`func (o *AskAssistantRequestAssistant) SetMessageHistory(v []AskAssistantRequestAssistantMessageHistoryInner)`

SetMessageHistory sets MessageHistory field to given value.

### HasMessageHistory

`func (o *AskAssistantRequestAssistant) HasMessageHistory() bool`

HasMessageHistory returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


