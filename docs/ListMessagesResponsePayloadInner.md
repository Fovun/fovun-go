# ListMessagesResponsePayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**InboxId** | Pointer to **int32** |  | [optional] 
**ConversationId** | Pointer to **int32** |  | [optional] 
**MessageType** | Pointer to **int32** |  | [optional] 
**ContentType** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**ContentAttributes** | Pointer to [**ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes**](ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes.md) |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**SourceId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewListMessagesResponsePayloadInner

`func NewListMessagesResponsePayloadInner() *ListMessagesResponsePayloadInner`

NewListMessagesResponsePayloadInner instantiates a new ListMessagesResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListMessagesResponsePayloadInnerWithDefaults

`func NewListMessagesResponsePayloadInnerWithDefaults() *ListMessagesResponsePayloadInner`

NewListMessagesResponsePayloadInnerWithDefaults instantiates a new ListMessagesResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListMessagesResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListMessagesResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListMessagesResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListMessagesResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *ListMessagesResponsePayloadInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListMessagesResponsePayloadInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListMessagesResponsePayloadInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListMessagesResponsePayloadInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetInboxId

`func (o *ListMessagesResponsePayloadInner) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *ListMessagesResponsePayloadInner) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *ListMessagesResponsePayloadInner) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *ListMessagesResponsePayloadInner) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetConversationId

`func (o *ListMessagesResponsePayloadInner) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *ListMessagesResponsePayloadInner) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *ListMessagesResponsePayloadInner) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *ListMessagesResponsePayloadInner) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetMessageType

`func (o *ListMessagesResponsePayloadInner) GetMessageType() int32`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *ListMessagesResponsePayloadInner) GetMessageTypeOk() (*int32, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *ListMessagesResponsePayloadInner) SetMessageType(v int32)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *ListMessagesResponsePayloadInner) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetContentType

`func (o *ListMessagesResponsePayloadInner) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ListMessagesResponsePayloadInner) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ListMessagesResponsePayloadInner) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ListMessagesResponsePayloadInner) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetStatus

`func (o *ListMessagesResponsePayloadInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListMessagesResponsePayloadInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListMessagesResponsePayloadInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListMessagesResponsePayloadInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetContentAttributes

`func (o *ListMessagesResponsePayloadInner) GetContentAttributes() ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes`

GetContentAttributes returns the ContentAttributes field if non-nil, zero value otherwise.

### GetContentAttributesOk

`func (o *ListMessagesResponsePayloadInner) GetContentAttributesOk() (*ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes, bool)`

GetContentAttributesOk returns a tuple with the ContentAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAttributes

`func (o *ListMessagesResponsePayloadInner) SetContentAttributes(v ListConversationsResponseDataPayloadInnerLastNonActivityMessageContentAttributes)`

SetContentAttributes sets ContentAttributes field to given value.

### HasContentAttributes

`func (o *ListMessagesResponsePayloadInner) HasContentAttributes() bool`

HasContentAttributes returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ListMessagesResponsePayloadInner) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListMessagesResponsePayloadInner) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListMessagesResponsePayloadInner) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListMessagesResponsePayloadInner) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListMessagesResponsePayloadInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListMessagesResponsePayloadInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListMessagesResponsePayloadInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListMessagesResponsePayloadInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *ListMessagesResponsePayloadInner) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *ListMessagesResponsePayloadInner) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *ListMessagesResponsePayloadInner) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *ListMessagesResponsePayloadInner) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetSourceId

`func (o *ListMessagesResponsePayloadInner) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *ListMessagesResponsePayloadInner) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *ListMessagesResponsePayloadInner) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.

### HasSourceId

`func (o *ListMessagesResponsePayloadInner) HasSourceId() bool`

HasSourceId returns a boolean if a field has been set.

### SetSourceIdNil

`func (o *ListMessagesResponsePayloadInner) SetSourceIdNil(b bool)`

 SetSourceIdNil sets the value for SourceId to be an explicit nil

### UnsetSourceId
`func (o *ListMessagesResponsePayloadInner) UnsetSourceId()`

UnsetSourceId ensures that no value is present for SourceId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


