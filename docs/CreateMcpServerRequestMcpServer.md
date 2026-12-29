# CreateMcpServerRequestMcpServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TransportType** | Pointer to **string** |  | [optional] 
**Config** | Pointer to [**TestMcpServerConnectionRequestMcpServerConfig**](TestMcpServerConnectionRequestMcpServerConfig.md) |  | [optional] 
**AssistantIds** | Pointer to **[]string** |  | [optional] 

## Methods

### NewCreateMcpServerRequestMcpServer

`func NewCreateMcpServerRequestMcpServer() *CreateMcpServerRequestMcpServer`

NewCreateMcpServerRequestMcpServer instantiates a new CreateMcpServerRequestMcpServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateMcpServerRequestMcpServerWithDefaults

`func NewCreateMcpServerRequestMcpServerWithDefaults() *CreateMcpServerRequestMcpServer`

NewCreateMcpServerRequestMcpServerWithDefaults instantiates a new CreateMcpServerRequestMcpServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTransportType

`func (o *CreateMcpServerRequestMcpServer) GetTransportType() string`

GetTransportType returns the TransportType field if non-nil, zero value otherwise.

### GetTransportTypeOk

`func (o *CreateMcpServerRequestMcpServer) GetTransportTypeOk() (*string, bool)`

GetTransportTypeOk returns a tuple with the TransportType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransportType

`func (o *CreateMcpServerRequestMcpServer) SetTransportType(v string)`

SetTransportType sets TransportType field to given value.

### HasTransportType

`func (o *CreateMcpServerRequestMcpServer) HasTransportType() bool`

HasTransportType returns a boolean if a field has been set.

### GetConfig

`func (o *CreateMcpServerRequestMcpServer) GetConfig() TestMcpServerConnectionRequestMcpServerConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *CreateMcpServerRequestMcpServer) GetConfigOk() (*TestMcpServerConnectionRequestMcpServerConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *CreateMcpServerRequestMcpServer) SetConfig(v TestMcpServerConnectionRequestMcpServerConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *CreateMcpServerRequestMcpServer) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetAssistantIds

`func (o *CreateMcpServerRequestMcpServer) GetAssistantIds() []string`

GetAssistantIds returns the AssistantIds field if non-nil, zero value otherwise.

### GetAssistantIdsOk

`func (o *CreateMcpServerRequestMcpServer) GetAssistantIdsOk() (*[]string, bool)`

GetAssistantIdsOk returns a tuple with the AssistantIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantIds

`func (o *CreateMcpServerRequestMcpServer) SetAssistantIds(v []string)`

SetAssistantIds sets AssistantIds field to given value.

### HasAssistantIds

`func (o *CreateMcpServerRequestMcpServer) HasAssistantIds() bool`

HasAssistantIds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


