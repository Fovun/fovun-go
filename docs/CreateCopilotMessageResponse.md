# CreateCopilotMessageResponse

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

### NewCreateCopilotMessageResponse

`func NewCreateCopilotMessageResponse() *CreateCopilotMessageResponse`

NewCreateCopilotMessageResponse instantiates a new CreateCopilotMessageResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCopilotMessageResponseWithDefaults

`func NewCreateCopilotMessageResponseWithDefaults() *CreateCopilotMessageResponse`

NewCreateCopilotMessageResponseWithDefaults instantiates a new CreateCopilotMessageResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateCopilotMessageResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateCopilotMessageResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateCopilotMessageResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateCopilotMessageResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMessage

`func (o *CreateCopilotMessageResponse) GetMessage() ListCopilotMessagesResponsePayloadInnerMessage`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *CreateCopilotMessageResponse) GetMessageOk() (*ListCopilotMessagesResponsePayloadInnerMessage, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *CreateCopilotMessageResponse) SetMessage(v ListCopilotMessagesResponsePayloadInnerMessage)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *CreateCopilotMessageResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetMessageType

`func (o *CreateCopilotMessageResponse) GetMessageType() string`

GetMessageType returns the MessageType field if non-nil, zero value otherwise.

### GetMessageTypeOk

`func (o *CreateCopilotMessageResponse) GetMessageTypeOk() (*string, bool)`

GetMessageTypeOk returns a tuple with the MessageType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageType

`func (o *CreateCopilotMessageResponse) SetMessageType(v string)`

SetMessageType sets MessageType field to given value.

### HasMessageType

`func (o *CreateCopilotMessageResponse) HasMessageType() bool`

HasMessageType returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateCopilotMessageResponse) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateCopilotMessageResponse) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateCopilotMessageResponse) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateCopilotMessageResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetCopilotThread

`func (o *CreateCopilotMessageResponse) GetCopilotThread() ListCopilotMessagesResponsePayloadInnerCopilotThread`

GetCopilotThread returns the CopilotThread field if non-nil, zero value otherwise.

### GetCopilotThreadOk

`func (o *CreateCopilotMessageResponse) GetCopilotThreadOk() (*ListCopilotMessagesResponsePayloadInnerCopilotThread, bool)`

GetCopilotThreadOk returns a tuple with the CopilotThread field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopilotThread

`func (o *CreateCopilotMessageResponse) SetCopilotThread(v ListCopilotMessagesResponsePayloadInnerCopilotThread)`

SetCopilotThread sets CopilotThread field to given value.

### HasCopilotThread

`func (o *CreateCopilotMessageResponse) HasCopilotThread() bool`

HasCopilotThread returns a boolean if a field has been set.

### GetAccountId

`func (o *CreateCopilotMessageResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateCopilotMessageResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateCopilotMessageResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateCopilotMessageResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAttachments

`func (o *CreateCopilotMessageResponse) GetAttachments() []interface{}`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *CreateCopilotMessageResponse) GetAttachmentsOk() (*[]interface{}, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *CreateCopilotMessageResponse) SetAttachments(v []interface{})`

SetAttachments sets Attachments field to given value.

### HasAttachments

`func (o *CreateCopilotMessageResponse) HasAttachments() bool`

HasAttachments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


