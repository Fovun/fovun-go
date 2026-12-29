# TestMcpServerConnectionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 

## Methods

### NewTestMcpServerConnectionResponse

`func NewTestMcpServerConnectionResponse() *TestMcpServerConnectionResponse`

NewTestMcpServerConnectionResponse instantiates a new TestMcpServerConnectionResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestMcpServerConnectionResponseWithDefaults

`func NewTestMcpServerConnectionResponseWithDefaults() *TestMcpServerConnectionResponse`

NewTestMcpServerConnectionResponseWithDefaults instantiates a new TestMcpServerConnectionResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *TestMcpServerConnectionResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *TestMcpServerConnectionResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *TestMcpServerConnectionResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *TestMcpServerConnectionResponse) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetError

`func (o *TestMcpServerConnectionResponse) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *TestMcpServerConnectionResponse) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *TestMcpServerConnectionResponse) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *TestMcpServerConnectionResponse) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


