# ListConversationsResponseDataPayloadInnerMessagesInner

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
**Conversation** | Pointer to [**ListConversationsResponseDataPayloadInnerMessagesInnerConversation**](ListConversationsResponseDataPayloadInnerMessagesInnerConversation.md) |  | [optional] 

## Methods

### NewListConversationsResponseDataPayloadInnerMessagesInner

`func NewListConversationsResponseDataPayloadInnerMessagesInner() *ListConversationsResponseDataPayloadInnerMessagesInner`

NewListConversationsResponseDataPayloadInnerMessagesInner instantiates a new ListConversationsResponseDataPayloadInnerMessagesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListConversationsResponseDataPayloadInnerMessagesInnerWithDefaults

`func NewListConversationsResponseDataPayloadInnerMessagesInnerWithDefaults() *ListConversationsResponseDataPayloadInnerMessagesInner`

NewListConversationsResponseDataPayloadInnerMessagesInnerWithDefaults instantiates a new ListConversationsResponseDataPayloadInnerMessagesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetAccountId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetInboxId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetConversationId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetMessageType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetMessageType() int32`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetMessageTypeOk() (*int32, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetMessageType(v int32)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetStatus

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.

### HasSourceId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasSourceId() bool`

HasSourceId returns a boolean if a field has been set.

### SetSourceIdNil

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSourceIdNil(b bool)`

 SetSourceIdNil sets the value for SourceId to be an explicit nil

### UnsetSourceId
`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) UnsetSourceId()`

UnsetSourceId ensures that no value is present for SourceId, not even an explicit nil
### GetContentType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContentAttributes() map[string]interface{}`

GetContentAttributes returns the ContentAttributes field if non-nil, zero value otherwise.

### GetContentAttributesOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetContentAttributesOk() (*map[string]interface{}, bool)`

GetContentAttributesOk returns a tuple with the ContentAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetContentAttributes(v map[string]interface{})`

SetContentAttributes sets ContentAttributes field to given value.

### HasContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasContentAttributes() bool`

HasContentAttributes returns a boolean if a field has been set.

### GetSenderType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSenderType() string`

GetSenderType returns the SenderType field if non-nil, zero value otherwise.

### GetSenderTypeOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSenderTypeOk() (*string, bool)`

GetSenderTypeOk returns a tuple with the SenderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSenderType(v string)`

SetSenderType sets SenderType field to given value.

### HasSenderType

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasSenderType() bool`

HasSenderType returns a boolean if a field has been set.

### SetSenderTypeNil

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSenderTypeNil(b bool)`

 SetSenderTypeNil sets the value for SenderType to be an explicit nil

### UnsetSenderType
`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) UnsetSenderType()`

UnsetSenderType ensures that no value is present for SenderType, not even an explicit nil
### GetSenderId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSenderId() string`

GetSenderId returns the SenderId field if non-nil, zero value otherwise.

### GetSenderIdOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSenderIdOk() (*string, bool)`

GetSenderIdOk returns a tuple with the SenderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSenderId(v string)`

SetSenderId sets SenderId field to given value.

### HasSenderId

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasSenderId() bool`

HasSenderId returns a boolean if a field has been set.

### SetSenderIdNil

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSenderIdNil(b bool)`

 SetSenderIdNil sets the value for SenderId to be an explicit nil

### UnsetSenderId
`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) UnsetSenderId()`

UnsetSenderId ensures that no value is present for SenderId, not even an explicit nil
### GetExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetExternalSourceIds() map[string]interface{}`

GetExternalSourceIds returns the ExternalSourceIds field if non-nil, zero value otherwise.

### GetExternalSourceIdsOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetExternalSourceIdsOk() (*map[string]interface{}, bool)`

GetExternalSourceIdsOk returns a tuple with the ExternalSourceIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetExternalSourceIds(v map[string]interface{})`

SetExternalSourceIds sets ExternalSourceIds field to given value.

### HasExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasExternalSourceIds() bool`

HasExternalSourceIds returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetProcessedMessageContent() string`

GetProcessedMessageContent returns the ProcessedMessageContent field if non-nil, zero value otherwise.

### GetProcessedMessageContentOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetProcessedMessageContentOk() (*string, bool)`

GetProcessedMessageContentOk returns a tuple with the ProcessedMessageContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetProcessedMessageContent(v string)`

SetProcessedMessageContent sets ProcessedMessageContent field to given value.

### HasProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasProcessedMessageContent() bool`

HasProcessedMessageContent returns a boolean if a field has been set.

### GetSentiment

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSentiment() map[string]interface{}`

GetSentiment returns the Sentiment field if non-nil, zero value otherwise.

### GetSentimentOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetSentimentOk() (*map[string]interface{}, bool)`

GetSentimentOk returns a tuple with the Sentiment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSentiment

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetSentiment(v map[string]interface{})`

SetSentiment sets Sentiment field to given value.

### HasSentiment

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasSentiment() bool`

HasSentiment returns a boolean if a field has been set.

### GetConversation

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetConversation() ListConversationsResponseDataPayloadInnerMessagesInnerConversation`

GetConversation returns the Conversation field if non-nil, zero value otherwise.

### GetConversationOk

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) GetConversationOk() (*ListConversationsResponseDataPayloadInnerMessagesInnerConversation, bool)`

GetConversationOk returns a tuple with the Conversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversation

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) SetConversation(v ListConversationsResponseDataPayloadInnerMessagesInnerConversation)`

SetConversation sets Conversation field to given value.

### HasConversation

`func (o *ListConversationsResponseDataPayloadInnerMessagesInner) HasConversation() bool`

HasConversation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


