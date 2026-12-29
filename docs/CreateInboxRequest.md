# CreateInboxRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Channel** | Pointer to [**CreateInboxRequestChannel**](CreateInboxRequestChannel.md) |  | [optional] 

## Methods

### NewCreateInboxRequest

`func NewCreateInboxRequest() *CreateInboxRequest`

NewCreateInboxRequest instantiates a new CreateInboxRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateInboxRequestWithDefaults

`func NewCreateInboxRequestWithDefaults() *CreateInboxRequest`

NewCreateInboxRequestWithDefaults instantiates a new CreateInboxRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateInboxRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateInboxRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateInboxRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateInboxRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetChannel

`func (o *CreateInboxRequest) GetChannel() CreateInboxRequestChannel`

GetChannel returns the Channel field if non-nil, zero value otherwise.

### GetChannelOk

`func (o *CreateInboxRequest) GetChannelOk() (*CreateInboxRequestChannel, bool)`

GetChannelOk returns a tuple with the Channel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannel

`func (o *CreateInboxRequest) SetChannel(v CreateInboxRequestChannel)`

SetChannel sets Channel field to given value.

### HasChannel

`func (o *CreateInboxRequest) HasChannel() bool`

HasChannel returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


