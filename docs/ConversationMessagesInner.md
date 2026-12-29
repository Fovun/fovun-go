# ConversationMessagesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**InboxId** | Pointer to **int32** |  | [optional] 
**ConversationId** | Pointer to **int32** |  | [optional] 
**MessageType** | Pointer to **int32** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**SourceId** | Pointer to **NullableString** |  | [optional] 
**ContentType** | Pointer to **string** |  | [optional] 
**ContentAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**SenderType** | Pointer to **NullableString** |  | [optional] 
**SenderId** | Pointer to **NullableString** |  | [optional] 
**ExternalSourceIds** | Pointer to **map[string]interface{}** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**ProcessedMessageContent** | Pointer to **string** |  | [optional] 
**Sentiment** | Pointer to **map[string]interface{}** |  | [optional] 
**Conversation** | Pointer to [**ConversationMessagesInnerConversation**](ConversationMessagesInnerConversation.md) |  | [optional] 

## Methods

### NewConversationMessagesInner

`func NewConversationMessagesInner() *ConversationMessagesInner`

NewConversationMessagesInner instantiates a new ConversationMessagesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConversationMessagesInnerWithDefaults

`func NewConversationMessagesInnerWithDefaults() *ConversationMessagesInner`

NewConversationMessagesInnerWithDefaults instantiates a new ConversationMessagesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ConversationMessagesInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ConversationMessagesInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ConversationMessagesInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ConversationMessagesInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *ConversationMessagesInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ConversationMessagesInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ConversationMessagesInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ConversationMessagesInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetAccountId

`func (o *ConversationMessagesInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ConversationMessagesInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ConversationMessagesInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ConversationMessagesInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetInboxId

`func (o *ConversationMessagesInner) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *ConversationMessagesInner) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *ConversationMessagesInner) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *ConversationMessagesInner) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetConversationId

`func (o *ConversationMessagesInner) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *ConversationMessagesInner) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *ConversationMessagesInner) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *ConversationMessagesInner) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetMessageType

`func (o *ConversationMessagesInner) GetMessageType() int32`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *ConversationMessagesInner) GetMessageTypeOk() (*int32, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *ConversationMessagesInner) SetMessageType(v int32)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *ConversationMessagesInner) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ConversationMessagesInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ConversationMessagesInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ConversationMessagesInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ConversationMessagesInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ConversationMessagesInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ConversationMessagesInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ConversationMessagesInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ConversationMessagesInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *ConversationMessagesInner) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *ConversationMessagesInner) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *ConversationMessagesInner) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *ConversationMessagesInner) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetStatus

`func (o *ConversationMessagesInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ConversationMessagesInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ConversationMessagesInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ConversationMessagesInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceId

`func (o *ConversationMessagesInner) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *ConversationMessagesInner) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *ConversationMessagesInner) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.

### HasSourceId

`func (o *ConversationMessagesInner) HasSourceId() bool`

HasSourceId returns a boolean if a field has been set.

### SetSourceIdNil

`func (o *ConversationMessagesInner) SetSourceIdNil(b bool)`

 SetSourceIdNil sets the value for SourceId to be an explicit nil

### UnsetSourceId
`func (o *ConversationMessagesInner) UnsetSourceId()`

UnsetSourceId ensures that no value is present for SourceId, not even an explicit nil
### GetContentType

`func (o *ConversationMessagesInner) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ConversationMessagesInner) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ConversationMessagesInner) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ConversationMessagesInner) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetContentAttributes

`func (o *ConversationMessagesInner) GetContentAttributes() map[string]interface{}`

GetContentAttributes returns the ContentAttributes field if non-nil, zero value otherwise.

### GetContentAttributesOk

`func (o *ConversationMessagesInner) GetContentAttributesOk() (*map[string]interface{}, bool)`

GetContentAttributesOk returns a tuple with the ContentAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAttributes

`func (o *ConversationMessagesInner) SetContentAttributes(v map[string]interface{})`

SetContentAttributes sets ContentAttributes field to given value.

### HasContentAttributes

`func (o *ConversationMessagesInner) HasContentAttributes() bool`

HasContentAttributes returns a boolean if a field has been set.

### GetSenderType

`func (o *ConversationMessagesInner) GetSenderType() string`

GetSenderType returns the SenderType field if non-nil, zero value otherwise.

### GetSenderTypeOk

`func (o *ConversationMessagesInner) GetSenderTypeOk() (*string, bool)`

GetSenderTypeOk returns a tuple with the SenderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderType

`func (o *ConversationMessagesInner) SetSenderType(v string)`

SetSenderType sets SenderType field to given value.

### HasSenderType

`func (o *ConversationMessagesInner) HasSenderType() bool`

HasSenderType returns a boolean if a field has been set.

### SetSenderTypeNil

`func (o *ConversationMessagesInner) SetSenderTypeNil(b bool)`

 SetSenderTypeNil sets the value for SenderType to be an explicit nil

### UnsetSenderType
`func (o *ConversationMessagesInner) UnsetSenderType()`

UnsetSenderType ensures that no value is present for SenderType, not even an explicit nil
### GetSenderId

`func (o *ConversationMessagesInner) GetSenderId() string`

GetSenderId returns the SenderId field if non-nil, zero value otherwise.

### GetSenderIdOk

`func (o *ConversationMessagesInner) GetSenderIdOk() (*string, bool)`

GetSenderIdOk returns a tuple with the SenderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderId

`func (o *ConversationMessagesInner) SetSenderId(v string)`

SetSenderId sets SenderId field to given value.

### HasSenderId

`func (o *ConversationMessagesInner) HasSenderId() bool`

HasSenderId returns a boolean if a field has been set.

### SetSenderIdNil

`func (o *ConversationMessagesInner) SetSenderIdNil(b bool)`

 SetSenderIdNil sets the value for SenderId to be an explicit nil

### UnsetSenderId
`func (o *ConversationMessagesInner) UnsetSenderId()`

UnsetSenderId ensures that no value is present for SenderId, not even an explicit nil
### GetExternalSourceIds

`func (o *ConversationMessagesInner) GetExternalSourceIds() map[string]interface{}`

GetExternalSourceIds returns the ExternalSourceIds field if non-nil, zero value otherwise.

### GetExternalSourceIdsOk

`func (o *ConversationMessagesInner) GetExternalSourceIdsOk() (*map[string]interface{}, bool)`

GetExternalSourceIdsOk returns a tuple with the ExternalSourceIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalSourceIds

`func (o *ConversationMessagesInner) SetExternalSourceIds(v map[string]interface{})`

SetExternalSourceIds sets ExternalSourceIds field to given value.

### HasExternalSourceIds

`func (o *ConversationMessagesInner) HasExternalSourceIds() bool`

HasExternalSourceIds returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ConversationMessagesInner) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ConversationMessagesInner) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ConversationMessagesInner) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ConversationMessagesInner) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetProcessedMessageContent

`func (o *ConversationMessagesInner) GetProcessedMessageContent() string`

GetProcessedMessageContent returns the ProcessedMessageContent field if non-nil, zero value otherwise.

### GetProcessedMessageContentOk

`func (o *ConversationMessagesInner) GetProcessedMessageContentOk() (*string, bool)`

GetProcessedMessageContentOk returns a tuple with the ProcessedMessageContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessedMessageContent

`func (o *ConversationMessagesInner) SetProcessedMessageContent(v string)`

SetProcessedMessageContent sets ProcessedMessageContent field to given value.

### HasProcessedMessageContent

`func (o *ConversationMessagesInner) HasProcessedMessageContent() bool`

HasProcessedMessageContent returns a boolean if a field has been set.

### GetSentiment

`func (o *ConversationMessagesInner) GetSentiment() map[string]interface{}`

GetSentiment returns the Sentiment field if non-nil, zero value otherwise.

### GetSentimentOk

`func (o *ConversationMessagesInner) GetSentimentOk() (*map[string]interface{}, bool)`

GetSentimentOk returns a tuple with the Sentiment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSentiment

`func (o *ConversationMessagesInner) SetSentiment(v map[string]interface{})`

SetSentiment sets Sentiment field to given value.

### HasSentiment

`func (o *ConversationMessagesInner) HasSentiment() bool`

HasSentiment returns a boolean if a field has been set.

### GetConversation

`func (o *ConversationMessagesInner) GetConversation() ConversationMessagesInnerConversation`

GetConversation returns the Conversation field if non-nil, zero value otherwise.

### GetConversationOk

`func (o *ConversationMessagesInner) GetConversationOk() (*ConversationMessagesInnerConversation, bool)`

GetConversationOk returns a tuple with the Conversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversation

`func (o *ConversationMessagesInner) SetConversation(v ConversationMessagesInnerConversation)`

SetConversation sets Conversation field to given value.

### HasConversation

`func (o *ConversationMessagesInner) HasConversation() bool`

HasConversation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


