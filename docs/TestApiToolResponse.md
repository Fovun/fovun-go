# TestApiToolResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** |  | [optional] 
**Result** | Pointer to [**TestApiToolResponseResult**](TestApiToolResponseResult.md) |  | [optional] 

## Methods

### NewTestApiToolResponse

`func NewTestApiToolResponse() *TestApiToolResponse`

NewTestApiToolResponse instantiates a new TestApiToolResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestApiToolResponseWithDefaults

`func NewTestApiToolResponseWithDefaults() *TestApiToolResponse`

NewTestApiToolResponseWithDefaults instantiates a new TestApiToolResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *TestApiToolResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *TestApiToolResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *TestApiToolResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *TestApiToolResponse) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetResult

`func (o *TestApiToolResponse) GetResult() TestApiToolResponseResult`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *TestApiToolResponse) GetResultOk() (*TestApiToolResponseResult, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *TestApiToolResponse) SetResult(v TestApiToolResponseResult)`

SetResult sets Result field to given value.

### HasResult

`func (o *TestApiToolResponse) HasResult() bool`

HasResult returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


