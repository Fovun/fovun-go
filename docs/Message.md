# Message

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
**ContentAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**SourceId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewMessage

`func NewMessage() *Message`

NewMessage instantiates a new Message object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMessageWithDefaults

`func NewMessageWithDefaults() *Message`

NewMessageWithDefaults instantiates a new Message object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Message) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Message) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Message) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *Message) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *Message) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *Message) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *Message) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *Message) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetInboxId

`func (o *Message) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *Message) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *Message) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *Message) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetConversationId

`func (o *Message) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *Message) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *Message) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *Message) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetMessageType

`func (o *Message) GetMessageType() int32`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *Message) GetMessageTypeOk() (*int32, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *Message) SetMessageType(v int32)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *Message) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetContentType

`func (o *Message) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *Message) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *Message) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *Message) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetStatus

`func (o *Message) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Message) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Message) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *Message) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetContentAttributes

`func (o *Message) GetContentAttributes() map[string]interface{}`

GetContentAttributes returns the ContentAttributes field if non-nil, zero value otherwise.

### GetContentAttributesOk

`func (o *Message) GetContentAttributesOk() (*map[string]interface{}, bool)`

GetContentAttributesOk returns a tuple with the ContentAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAttributes

`func (o *Message) SetContentAttributes(v map[string]interface{})`

SetContentAttributes sets ContentAttributes field to given value.

### HasContentAttributes

`func (o *Message) HasContentAttributes() bool`

HasContentAttributes returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *Message) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *Message) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *Message) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *Message) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetCreatedAt

`func (o *Message) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Message) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Message) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *Message) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *Message) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *Message) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *Message) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *Message) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetSourceId

`func (o *Message) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *Message) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *Message) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.

### HasSourceId

`func (o *Message) HasSourceId() bool`

HasSourceId returns a boolean if a field has been set.

### SetSourceIdNil

`func (o *Message) SetSourceIdNil(b bool)`

 SetSourceIdNil sets the value for SourceId to be an explicit nil

### UnsetSourceId
`func (o *Message) UnsetSourceId()`

UnsetSourceId ensures that no value is present for SourceId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


