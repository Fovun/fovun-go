# CreateSlaPolicyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SlaPolicy** | Pointer to [**CreateSlaPolicyRequestSlaPolicy**](CreateSlaPolicyRequestSlaPolicy.md) |  | [optional] 

## Methods

### NewCreateSlaPolicyRequest

`func NewCreateSlaPolicyRequest() *CreateSlaPolicyRequest`

NewCreateSlaPolicyRequest instantiates a new CreateSlaPolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSlaPolicyRequestWithDefaults

`func NewCreateSlaPolicyRequestWithDefaults() *CreateSlaPolicyRequest`

NewCreateSlaPolicyRequestWithDefaults instantiates a new CreateSlaPolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSlaPolicy

`func (o *CreateSlaPolicyRequest) GetSlaPolicy() CreateSlaPolicyRequestSlaPolicy`

GetSlaPolicy returns the SlaPolicy field if non-nil, zero value otherwise.

### GetSlaPolicyOk

`func (o *CreateSlaPolicyRequest) GetSlaPolicyOk() (*CreateSlaPolicyRequestSlaPolicy, bool)`

GetSlaPolicyOk returns a tuple with the SlaPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlaPolicy

`func (o *CreateSlaPolicyRequest) SetSlaPolicy(v CreateSlaPolicyRequestSlaPolicy)`

SetSlaPolicy sets SlaPolicy field to given value.

### HasSlaPolicy

`func (o *CreateSlaPolicyRequest) HasSlaPolicy() bool`

HasSlaPolicy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


