# CreateConversationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InboxId** | Pointer to **string** |  | [optional] 
**ContactId** | Pointer to **string** |  | [optional] 
**Message** | Pointer to [**CreateConversationRequestMessage**](CreateConversationRequestMessage.md) |  | [optional] 

## Methods

### NewCreateConversationRequest

`func NewCreateConversationRequest() *CreateConversationRequest`

NewCreateConversationRequest instantiates a new CreateConversationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateConversationRequestWithDefaults

`func NewCreateConversationRequestWithDefaults() *CreateConversationRequest`

NewCreateConversationRequestWithDefaults instantiates a new CreateConversationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInboxId

`func (o *CreateConversationRequest) GetInboxId() string`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *CreateConversationRequest) GetInboxIdOk() (*string, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *CreateConversationRequest) SetInboxId(v string)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *CreateConversationRequest) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetContactId

`func (o *CreateConversationRequest) GetContactId() string`

GetContactId returns the ContactId field if non-nil, zero value otherwise.

### GetContactIdOk

`func (o *CreateConversationRequest) GetContactIdOk() (*string, bool)`

GetContactIdOk returns a tuple with the ContactId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactId

`func (o *CreateConversationRequest) SetContactId(v string)`

SetContactId sets ContactId field to given value.

### HasContactId

`func (o *CreateConversationRequest) HasContactId() bool`

HasContactId returns a boolean if a field has been set.

### GetMessage

`func (o *CreateConversationRequest) GetMessage() CreateConversationRequestMessage`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *CreateConversationRequest) GetMessageOk() (*CreateConversationRequestMessage, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *CreateConversationRequest) SetMessage(v CreateConversationRequestMessage)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *CreateConversationRequest) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


