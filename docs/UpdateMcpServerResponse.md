# UpdateMcpServerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Assistants** | Pointer to [**[]CreateAssistantResponseResponseAssistant**](CreateAssistantResponseResponseAssistant.md) |  | [optional] 
**AssistantId** | Pointer to **int32** |  | [optional] 
**Assistant** | Pointer to [**CreateAssistantResponseResponseAssistant**](CreateAssistantResponseResponseAssistant.md) |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Icon** | Pointer to **NullableString** |  | [optional] 
**TransportType** | Pointer to **string** |  | [optional] 
**Config** | Pointer to [**TestMcpServerConnectionRequestMcpServerConfig**](TestMcpServerConnectionRequestMcpServerConfig.md) |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**UsesOauth** | Pointer to **bool** |  | [optional] 
**Authorized** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewUpdateMcpServerResponse

`func NewUpdateMcpServerResponse() *UpdateMcpServerResponse`

NewUpdateMcpServerResponse instantiates a new UpdateMcpServerResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateMcpServerResponseWithDefaults

`func NewUpdateMcpServerResponseWithDefaults() *UpdateMcpServerResponse`

NewUpdateMcpServerResponseWithDefaults instantiates a new UpdateMcpServerResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdateMcpServerResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateMcpServerResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateMcpServerResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *UpdateMcpServerResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *UpdateMcpServerResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *UpdateMcpServerResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *UpdateMcpServerResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *UpdateMcpServerResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAssistants

`func (o *UpdateMcpServerResponse) GetAssistants() []CreateAssistantResponseResponseAssistant`

GetAssistants returns the Assistants field if non-nil, zero value otherwise.

### GetAssistantsOk

`func (o *UpdateMcpServerResponse) GetAssistantsOk() (*[]CreateAssistantResponseResponseAssistant, bool)`

GetAssistantsOk returns a tuple with the Assistants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistants

`func (o *UpdateMcpServerResponse) SetAssistants(v []CreateAssistantResponseResponseAssistant)`

SetAssistants sets Assistants field to given value.

### HasAssistants

`func (o *UpdateMcpServerResponse) HasAssistants() bool`

HasAssistants returns a boolean if a field has been set.

### GetAssistantId

`func (o *UpdateMcpServerResponse) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *UpdateMcpServerResponse) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *UpdateMcpServerResponse) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *UpdateMcpServerResponse) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAssistant

`func (o *UpdateMcpServerResponse) GetAssistant() CreateAssistantResponseResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *UpdateMcpServerResponse) GetAssistantOk() (*CreateAssistantResponseResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *UpdateMcpServerResponse) SetAssistant(v CreateAssistantResponseResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *UpdateMcpServerResponse) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.

### GetName

`func (o *UpdateMcpServerResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateMcpServerResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateMcpServerResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateMcpServerResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *UpdateMcpServerResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *UpdateMcpServerResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *UpdateMcpServerResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *UpdateMcpServerResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateMcpServerResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateMcpServerResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateMcpServerResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateMcpServerResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetIcon

`func (o *UpdateMcpServerResponse) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *UpdateMcpServerResponse) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *UpdateMcpServerResponse) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *UpdateMcpServerResponse) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### SetIconNil

`func (o *UpdateMcpServerResponse) SetIconNil(b bool)`

 SetIconNil sets the value for Icon to be an explicit nil

### UnsetIcon
`func (o *UpdateMcpServerResponse) UnsetIcon()`

UnsetIcon ensures that no value is present for Icon, not even an explicit nil
### GetTransportType

`func (o *UpdateMcpServerResponse) GetTransportType() string`

GetTransportType returns the TransportType field if non-nil, zero value otherwise.

### GetTransportTypeOk

`func (o *UpdateMcpServerResponse) GetTransportTypeOk() (*string, bool)`

GetTransportTypeOk returns a tuple with the TransportType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransportType

`func (o *UpdateMcpServerResponse) SetTransportType(v string)`

SetTransportType sets TransportType field to given value.

### HasTransportType

`func (o *UpdateMcpServerResponse) HasTransportType() bool`

HasTransportType returns a boolean if a field has been set.

### GetConfig

`func (o *UpdateMcpServerResponse) GetConfig() TestMcpServerConnectionRequestMcpServerConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *UpdateMcpServerResponse) GetConfigOk() (*TestMcpServerConnectionRequestMcpServerConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *UpdateMcpServerResponse) SetConfig(v TestMcpServerConnectionRequestMcpServerConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *UpdateMcpServerResponse) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetEnabled

`func (o *UpdateMcpServerResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UpdateMcpServerResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UpdateMcpServerResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *UpdateMcpServerResponse) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetUsesOauth

`func (o *UpdateMcpServerResponse) GetUsesOauth() bool`

GetUsesOauth returns the UsesOauth field if non-nil, zero value otherwise.

### GetUsesOauthOk

`func (o *UpdateMcpServerResponse) GetUsesOauthOk() (*bool, bool)`

GetUsesOauthOk returns a tuple with the UsesOauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsesOauth

`func (o *UpdateMcpServerResponse) SetUsesOauth(v bool)`

SetUsesOauth sets UsesOauth field to given value.

### HasUsesOauth

`func (o *UpdateMcpServerResponse) HasUsesOauth() bool`

HasUsesOauth returns a boolean if a field has been set.

### GetAuthorized

`func (o *UpdateMcpServerResponse) GetAuthorized() bool`

GetAuthorized returns the Authorized field if non-nil, zero value otherwise.

### GetAuthorizedOk

`func (o *UpdateMcpServerResponse) GetAuthorizedOk() (*bool, bool)`

GetAuthorizedOk returns a tuple with the Authorized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorized

`func (o *UpdateMcpServerResponse) SetAuthorized(v bool)`

SetAuthorized sets Authorized field to given value.

### HasAuthorized

`func (o *UpdateMcpServerResponse) HasAuthorized() bool`

HasAuthorized returns a boolean if a field has been set.

### GetCreatedAt

`func (o *UpdateMcpServerResponse) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *UpdateMcpServerResponse) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *UpdateMcpServerResponse) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *UpdateMcpServerResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *UpdateMcpServerResponse) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *UpdateMcpServerResponse) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *UpdateMcpServerResponse) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *UpdateMcpServerResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


