# CreateLabelRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Label** | Pointer to [**CreateLabelRequestLabel**](CreateLabelRequestLabel.md) |  | [optional] 

## Methods

### NewCreateLabelRequest

`func NewCreateLabelRequest() *CreateLabelRequest`

NewCreateLabelRequest instantiates a new CreateLabelRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateLabelRequestWithDefaults

`func NewCreateLabelRequestWithDefaults() *CreateLabelRequest`

NewCreateLabelRequestWithDefaults instantiates a new CreateLabelRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLabel

`func (o *CreateLabelRequest) GetLabel() CreateLabelRequestLabel`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *CreateLabelRequest) GetLabelOk() (*CreateLabelRequestLabel, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *CreateLabelRequest) SetLabel(v CreateLabelRequestLabel)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *CreateLabelRequest) HasLabel() bool`

HasLabel returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


