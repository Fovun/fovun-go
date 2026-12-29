# ListConversationsResponseDataPayloadInnerLastNonActivityMessage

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
**ContentAttributes** | Pointer to [**ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes**](ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes.md) |  | [optional] 
**SenderType** | Pointer to **NullableString** |  | [optional] 
**SenderId** | Pointer to **NullableString** |  | [optional] 
**ExternalSourceIds** | Pointer to **map[string]interface{}** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**ProcessedMessageContent** | Pointer to **string** |  | [optional] 
**Sentiment** | Pointer to **map[string]interface{}** |  | [optional] 
**Conversation** | Pointer to [**ListConversationsResponseDataPayloadInnerLastNonActivityMessageConversation**](ListConversationsResponseDataPayloadInnerLastNonActivityMessageConversation.md) |  | [optional] 

## Methods

### NewListConversationsResponseDataPayloadInnerLastNonActivityMessage

`func NewListConversationsResponseDataPayloadInnerLastNonActivityMessage() *ListConversationsResponseDataPayloadInnerLastNonActivityMessage`

NewListConversationsResponseDataPayloadInnerLastNonActivityMessage instantiates a new ListConversationsResponseDataPayloadInnerLastNonActivityMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListConversationsResponseDataPayloadInnerLastNonActivityMessageWithDefaults

`func NewListConversationsResponseDataPayloadInnerLastNonActivityMessageWithDefaults() *ListConversationsResponseDataPayloadInnerLastNonActivityMessage`

NewListConversationsResponseDataPayloadInnerLastNonActivityMessageWithDefaults instantiates a new ListConversationsResponseDataPayloadInnerLastNonActivityMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetAccountId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetInboxId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetConversationId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetMessageType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetMessageType() int32`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetMessageTypeOk() (*int32, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetMessageType(v int32)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetStatus

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.

### HasSourceId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasSourceId() bool`

HasSourceId returns a boolean if a field has been set.

### SetSourceIdNil

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSourceIdNil(b bool)`

 SetSourceIdNil sets the value for SourceId to be an explicit nil

### UnsetSourceId
`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) UnsetSourceId()`

UnsetSourceId ensures that no value is present for SourceId, not even an explicit nil
### GetContentType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContentAttributes() ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes`

GetContentAttributes returns the ContentAttributes field if non-nil, zero value otherwise.

### GetContentAttributesOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetContentAttributesOk() (*ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes, bool)`

GetContentAttributesOk returns a tuple with the ContentAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetContentAttributes(v ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes)`

SetContentAttributes sets ContentAttributes field to given value.

### HasContentAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasContentAttributes() bool`

HasContentAttributes returns a boolean if a field has been set.

### GetSenderType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSenderType() string`

GetSenderType returns the SenderType field if non-nil, zero value otherwise.

### GetSenderTypeOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSenderTypeOk() (*string, bool)`

GetSenderTypeOk returns a tuple with the SenderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSenderType(v string)`

SetSenderType sets SenderType field to given value.

### HasSenderType

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasSenderType() bool`

HasSenderType returns a boolean if a field has been set.

### SetSenderTypeNil

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSenderTypeNil(b bool)`

 SetSenderTypeNil sets the value for SenderType to be an explicit nil

### UnsetSenderType
`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) UnsetSenderType()`

UnsetSenderType ensures that no value is present for SenderType, not even an explicit nil
### GetSenderId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSenderId() string`

GetSenderId returns the SenderId field if non-nil, zero value otherwise.

### GetSenderIdOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSenderIdOk() (*string, bool)`

GetSenderIdOk returns a tuple with the SenderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSenderId(v string)`

SetSenderId sets SenderId field to given value.

### HasSenderId

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasSenderId() bool`

HasSenderId returns a boolean if a field has been set.

### SetSenderIdNil

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSenderIdNil(b bool)`

 SetSenderIdNil sets the value for SenderId to be an explicit nil

### UnsetSenderId
`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) UnsetSenderId()`

UnsetSenderId ensures that no value is present for SenderId, not even an explicit nil
### GetExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetExternalSourceIds() map[string]interface{}`

GetExternalSourceIds returns the ExternalSourceIds field if non-nil, zero value otherwise.

### GetExternalSourceIdsOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetExternalSourceIdsOk() (*map[string]interface{}, bool)`

GetExternalSourceIdsOk returns a tuple with the ExternalSourceIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetExternalSourceIds(v map[string]interface{})`

SetExternalSourceIds sets ExternalSourceIds field to given value.

### HasExternalSourceIds

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasExternalSourceIds() bool`

HasExternalSourceIds returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetProcessedMessageContent() string`

GetProcessedMessageContent returns the ProcessedMessageContent field if non-nil, zero value otherwise.

### GetProcessedMessageContentOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetProcessedMessageContentOk() (*string, bool)`

GetProcessedMessageContentOk returns a tuple with the ProcessedMessageContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetProcessedMessageContent(v string)`

SetProcessedMessageContent sets ProcessedMessageContent field to given value.

### HasProcessedMessageContent

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasProcessedMessageContent() bool`

HasProcessedMessageContent returns a boolean if a field has been set.

### GetSentiment

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSentiment() map[string]interface{}`

GetSentiment returns the Sentiment field if non-nil, zero value otherwise.

### GetSentimentOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetSentimentOk() (*map[string]interface{}, bool)`

GetSentimentOk returns a tuple with the Sentiment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSentiment

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetSentiment(v map[string]interface{})`

SetSentiment sets Sentiment field to given value.

### HasSentiment

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasSentiment() bool`

HasSentiment returns a boolean if a field has been set.

### GetConversation

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetConversation() ListConversationsResponseDataPayloadInnerLastNonActivityMessageConversation`

GetConversation returns the Conversation field if non-nil, zero value otherwise.

### GetConversationOk

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) GetConversationOk() (*ListConversationsResponseDataPayloadInnerLastNonActivityMessageConversation, bool)`

GetConversationOk returns a tuple with the Conversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversation

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) SetConversation(v ListConversationsResponseDataPayloadInnerLastNonActivityMessageConversation)`

SetConversation sets Conversation field to given value.

### HasConversation

`func (o *ListConversationsResponseDataPayloadInnerLastNonActivityMessage) HasConversation() bool`

HasConversation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


