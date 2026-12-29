# AskAssistantResponseToolCallMessagesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessageType** | Pointer to **string** |  | [optional] 
**Message** | Pointer to [**CreateConversationRequestMessage**](CreateConversationRequestMessage.md) |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewAskAssistantResponseToolCallMessagesInner

`func NewAskAssistantResponseToolCallMessagesInner() *AskAssistantResponseToolCallMessagesInner`

NewAskAssistantResponseToolCallMessagesInner instantiates a new AskAssistantResponseToolCallMessagesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAskAssistantResponseToolCallMessagesInnerWithDefaults

`func NewAskAssistantResponseToolCallMessagesInnerWithDefaults() *AskAssistantResponseToolCallMessagesInner`

NewAskAssistantResponseToolCallMessagesInnerWithDefaults instantiates a new AskAssistantResponseToolCallMessagesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessageType

`func (o *AskAssistantResponseToolCallMessagesInner) GetMessageType() string`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *AskAssistantResponseToolCallMessagesInner) GetMessageTypeOk() (*string, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *AskAssistantResponseToolCallMessagesInner) SetMessageType(v string)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *AskAssistantResponseToolCallMessagesInner) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetMessage

`func (o *AskAssistantResponseToolCallMessagesInner) GetMessage() CreateConversationRequestMessage`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AskAssistantResponseToolCallMessagesInner) GetMessageOk() (*CreateConversationRequestMessage, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AskAssistantResponseToolCallMessagesInner) SetMessage(v CreateConversationRequestMessage)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AskAssistantResponseToolCallMessagesInner) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetCreatedAt

`func (o *AskAssistantResponseToolCallMessagesInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AskAssistantResponseToolCallMessagesInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AskAssistantResponseToolCallMessagesInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *AskAssistantResponseToolCallMessagesInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


