# ConversationMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sender** | Pointer to [**ConversationMetaSender**](ConversationMetaSender.md) |  | [optional] 
**Channel** | Pointer to **string** |  | [optional] 
**HmacVerified** | Pointer to **bool** |  | [optional] 

## Methods

### NewConversationMeta

`func NewConversationMeta() *ConversationMeta`

NewConversationMeta instantiates a new ConversationMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConversationMetaWithDefaults

`func NewConversationMetaWithDefaults() *ConversationMeta`

NewConversationMetaWithDefaults instantiates a new ConversationMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSender

`func (o *ConversationMeta) GetSender() ConversationMetaSender`

GetSender returns the Sender field if non-nil, zero value otherwise.

### GetSenderOk

`func (o *ConversationMeta) GetSenderOk() (*ConversationMetaSender, bool)`

GetSenderOk returns a tuple with the Sender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSender

`func (o *ConversationMeta) SetSender(v ConversationMetaSender)`

SetSender sets Sender field to given value.

### HasSender

`func (o *ConversationMeta) HasSender() bool`

HasSender returns a boolean if a field has been set.

### GetChannel

`func (o *ConversationMeta) GetChannel() string`

GetChannel returns the Channel field if non-nil, zero value otherwise.

### GetChannelOk

`func (o *ConversationMeta) GetChannelOk() (*string, bool)`

GetChannelOk returns a tuple with the Channel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannel

`func (o *ConversationMeta) SetChannel(v string)`

SetChannel sets Channel field to given value.

### HasChannel

`func (o *ConversationMeta) HasChannel() bool`

HasChannel returns a boolean if a field has been set.

### GetHmacVerified

`func (o *ConversationMeta) GetHmacVerified() bool`

GetHmacVerified returns the HmacVerified field if non-nil, zero value otherwise.

### GetHmacVerifiedOk

`func (o *ConversationMeta) GetHmacVerifiedOk() (*bool, bool)`

GetHmacVerifiedOk returns a tuple with the HmacVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHmacVerified

`func (o *ConversationMeta) SetHmacVerified(v bool)`

SetHmacVerified sets HmacVerified field to given value.

### HasHmacVerified

`func (o *ConversationMeta) HasHmacVerified() bool`

HasHmacVerified returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


