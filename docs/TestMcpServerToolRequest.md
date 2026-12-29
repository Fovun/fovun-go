# TestMcpServerToolRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ToolName** | Pointer to **string** |  | [optional] 
**ToolArgs** | Pointer to [**TestMcpServerToolRequestToolArgs**](TestMcpServerToolRequestToolArgs.md) |  | [optional] 

## Methods

### NewTestMcpServerToolRequest

`func NewTestMcpServerToolRequest() *TestMcpServerToolRequest`

NewTestMcpServerToolRequest instantiates a new TestMcpServerToolRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTestMcpServerToolRequestWithDefaults

`func NewTestMcpServerToolRequestWithDefaults() *TestMcpServerToolRequest`

NewTestMcpServerToolRequestWithDefaults instantiates a new TestMcpServerToolRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetToolName

`func (o *TestMcpServerToolRequest) GetToolName() string`

GetToolName returns the ToolName field if non-nil, zero value otherwise.

### GetToolNameOk

`func (o *TestMcpServerToolRequest) GetToolNameOk() (*string, bool)`

GetToolNameOk returns a tuple with the ToolName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolName

`func (o *TestMcpServerToolRequest) SetToolName(v string)`

SetToolName sets ToolName field to given value.

### HasToolName

`func (o *TestMcpServerToolRequest) HasToolName() bool`

HasToolName returns a boolean if a field has been set.

### GetToolArgs

`func (o *TestMcpServerToolRequest) GetToolArgs() TestMcpServerToolRequestToolArgs`

GetToolArgs returns the ToolArgs field if non-nil, zero value otherwise.

### GetToolArgsOk

`func (o *TestMcpServerToolRequest) GetToolArgsOk() (*TestMcpServerToolRequestToolArgs, bool)`

GetToolArgsOk returns a tuple with the ToolArgs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToolArgs

`func (o *TestMcpServerToolRequest) SetToolArgs(v TestMcpServerToolRequestToolArgs)`

SetToolArgs sets ToolArgs field to given value.

### HasToolArgs

`func (o *TestMcpServerToolRequest) HasToolArgs() bool`

HasToolArgs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


