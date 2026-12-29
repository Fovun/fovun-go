# ListCopilotMessagesResponsePayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Message** | Pointer to [**ListCopilotMessagesResponsePayloadInnerMessage**](ListCopilotMessagesResponsePayloadInnerMessage.md) |  | [optional] 
**MessageType** | Pointer to **string** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**CopilotThread** | Pointer to [**ListCopilotMessagesResponsePayloadInnerCopilotThread**](ListCopilotMessagesResponsePayloadInnerCopilotThread.md) |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Attachments** | Pointer to **[]interface{}** |  | [optional] 

## Methods

### NewListCopilotMessagesResponsePayloadInner

`func NewListCopilotMessagesResponsePayloadInner() *ListCopilotMessagesResponsePayloadInner`

NewListCopilotMessagesResponsePayloadInner instantiates a new ListCopilotMessagesResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListCopilotMessagesResponsePayloadInnerWithDefaults

`func NewListCopilotMessagesResponsePayloadInnerWithDefaults() *ListCopilotMessagesResponsePayloadInner`

NewListCopilotMessagesResponsePayloadInnerWithDefaults instantiates a new ListCopilotMessagesResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListCopilotMessagesResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListCopilotMessagesResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListCopilotMessagesResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMessage

`func (o *ListCopilotMessagesResponsePayloadInner) GetMessage() ListCopilotMessagesResponsePayloadInnerMessage`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetMessageOk() (*ListCopilotMessagesResponsePayloadInnerMessage, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ListCopilotMessagesResponsePayloadInner) SetMessage(v ListCopilotMessagesResponsePayloadInnerMessage)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ListCopilotMessagesResponsePayloadInner) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetMessageType

`func (o *ListCopilotMessagesResponsePayloadInner) GetMessageType() string`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetMessageTypeOk() (*string, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *ListCopilotMessagesResponsePayloadInner) SetMessageType(v string)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *ListCopilotMessagesResponsePayloadInner) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListCopilotMessagesResponsePayloadInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListCopilotMessagesResponsePayloadInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListCopilotMessagesResponsePayloadInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetCopilotThread

`func (o *ListCopilotMessagesResponsePayloadInner) GetCopilotThread() ListCopilotMessagesResponsePayloadInnerCopilotThread`

GetCopilotThread returns the CopilotThread field if non-nil, zero value otherwise.

### GetCopilotThreadOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetCopilotThreadOk() (*ListCopilotMessagesResponsePayloadInnerCopilotThread, bool)`

GetCopilotThreadOk returns a tuple with the CopilotThread field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopilotThread

`func (o *ListCopilotMessagesResponsePayloadInner) SetCopilotThread(v ListCopilotMessagesResponsePayloadInnerCopilotThread)`

SetCopilotThread sets CopilotThread field to given value.

### HasCopilotThread

`func (o *ListCopilotMessagesResponsePayloadInner) HasCopilotThread() bool`

HasCopilotThread returns a boolean if a field has been set.

### GetAccountId

`func (o *ListCopilotMessagesResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListCopilotMessagesResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListCopilotMessagesResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAttachments

`func (o *ListCopilotMessagesResponsePayloadInner) GetAttachments() []interface{}`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *ListCopilotMessagesResponsePayloadInner) GetAttachmentsOk() (*[]interface{}, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *ListCopilotMessagesResponsePayloadInner) SetAttachments(v []interface{})`

SetAttachments sets Attachments field to given value.

### HasAttachments

`func (o *ListCopilotMessagesResponsePayloadInner) HasAttachments() bool`

HasAttachments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


