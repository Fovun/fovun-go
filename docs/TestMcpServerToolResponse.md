# TestMcpServerToolResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** |  | [optional] 
**ToolName** | Pointer to **string** |  | [optional] 
**Arguments** | Pointer to [**TestMcpServerToolRequestToolArgs**](TestMcpServerToolRequestToolArgs.md) |  | [optional] 
**Result** | Pointer to **string** |  | [optional] 

## Methods

### NewTestMcpServerToolResponse

`func NewTestMcpServerToolResponse() *TestMcpServerToolResponse`

NewTestMcpServerToolResponse instantiates a new TestMcpServerToolResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestMcpServerToolResponseWithDefaults

`func NewTestMcpServerToolResponseWithDefaults() *TestMcpServerToolResponse`

NewTestMcpServerToolResponseWithDefaults instantiates a new TestMcpServerToolResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *TestMcpServerToolResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *TestMcpServerToolResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *TestMcpServerToolResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *TestMcpServerToolResponse) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetToolName

`func (o *TestMcpServerToolResponse) GetToolName() string`

GetToolName returns the ToolName field if non-nil, zero value otherwise.

### GetToolNameOk

`func (o *TestMcpServerToolResponse) GetToolNameOk() (*string, bool)`

GetToolNameOk returns a tuple with the ToolName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolName

`func (o *TestMcpServerToolResponse) SetToolName(v string)`

SetToolName sets ToolName field to given value.

### HasToolName

`func (o *TestMcpServerToolResponse) HasToolName() bool`

HasToolName returns a boolean if a field has been set.

### GetArguments

`func (o *TestMcpServerToolResponse) GetArguments() TestMcpServerToolRequestToolArgs`

GetArguments returns the Arguments field if non-nil, zero value otherwise.

### GetArgumentsOk

`func (o *TestMcpServerToolResponse) GetArgumentsOk() (*TestMcpServerToolRequestToolArgs, bool)`

GetArgumentsOk returns a tuple with the Arguments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArguments

`func (o *TestMcpServerToolResponse) SetArguments(v TestMcpServerToolRequestToolArgs)`

SetArguments sets Arguments field to given value.

### HasArguments

`func (o *TestMcpServerToolResponse) HasArguments() bool`

HasArguments returns a boolean if a field has been set.

### GetResult

`func (o *TestMcpServerToolResponse) GetResult() string`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *TestMcpServerToolResponse) GetResultOk() (*string, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *TestMcpServerToolResponse) SetResult(v string)`

SetResult sets Result field to given value.

### HasResult

`func (o *TestMcpServerToolResponse) HasResult() bool`

HasResult returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


