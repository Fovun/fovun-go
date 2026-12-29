# CreateChannelConnectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChannelType** | Pointer to **string** | The channel to connect. Ignored when inbox_id is given, because a reconnect takes its channel from the inbox. | [optional] 
**ReturnTo** | **string** | Where the person lands afterwards. Must be inside the calling app&#39;s allowed return targets, set in Settings &gt; Developers. | 
**InboxId** | Pointer to **string** | Reconnect this inbox instead of creating one. Must belong to this account. | [optional] 
**ClientId** | Pointer to **string** | Names the developer app when the caller used a personal API key, which belongs to no app. Not needed on an OAuth token. | [optional] 

## Methods

### NewCreateChannelConnectRequest

`func NewCreateChannelConnectRequest(returnTo string, ) *CreateChannelConnectRequest`

NewCreateChannelConnectRequest instantiates a new CreateChannelConnectRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateChannelConnectRequestWithDefaults

`func NewCreateChannelConnectRequestWithDefaults() *CreateChannelConnectRequest`

NewCreateChannelConnectRequestWithDefaults instantiates a new CreateChannelConnectRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChannelType

`func (o *CreateChannelConnectRequest) GetChannelType() string`

GetChannelType returns the ChannelType field if non-nil, zero value otherwise.

### GetChannelTypeOk

`func (o *CreateChannelConnectRequest) GetChannelTypeOk() (*string, bool)`

GetChannelTypeOk returns a tuple with the ChannelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelType

`func (o *CreateChannelConnectRequest) SetChannelType(v string)`

SetChannelType sets ChannelType field to given value.

### HasChannelType

`func (o *CreateChannelConnectRequest) HasChannelType() bool`

HasChannelType returns a boolean if a field has been set.

### GetReturnTo

`func (o *CreateChannelConnectRequest) GetReturnTo() string`

GetReturnTo returns the ReturnTo field if non-nil, zero value otherwise.

### GetReturnToOk

`func (o *CreateChannelConnectRequest) GetReturnToOk() (*string, bool)`

GetReturnToOk returns a tuple with the ReturnTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnTo

`func (o *CreateChannelConnectRequest) SetReturnTo(v string)`

SetReturnTo sets ReturnTo field to given value.


### GetInboxId

`func (o *CreateChannelConnectRequest) GetInboxId() string`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *CreateChannelConnectRequest) GetInboxIdOk() (*string, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *CreateChannelConnectRequest) SetInboxId(v string)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *CreateChannelConnectRequest) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetClientId

`func (o *CreateChannelConnectRequest) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *CreateChannelConnectRequest) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *CreateChannelConnectRequest) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *CreateChannelConnectRequest) HasClientId() bool`

HasClientId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


