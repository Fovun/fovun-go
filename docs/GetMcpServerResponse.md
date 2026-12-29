# GetMcpServerResponse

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

### NewGetMcpServerResponse

`func NewGetMcpServerResponse() *GetMcpServerResponse`

NewGetMcpServerResponse instantiates a new GetMcpServerResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetMcpServerResponseWithDefaults

`func NewGetMcpServerResponseWithDefaults() *GetMcpServerResponse`

NewGetMcpServerResponseWithDefaults instantiates a new GetMcpServerResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetMcpServerResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetMcpServerResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetMcpServerResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetMcpServerResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *GetMcpServerResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *GetMcpServerResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *GetMcpServerResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *GetMcpServerResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAssistants

`func (o *GetMcpServerResponse) GetAssistants() []CreateAssistantResponseResponseAssistant`

GetAssistants returns the Assistants field if non-nil, zero value otherwise.

### GetAssistantsOk

`func (o *GetMcpServerResponse) GetAssistantsOk() (*[]CreateAssistantResponseResponseAssistant, bool)`

GetAssistantsOk returns a tuple with the Assistants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistants

`func (o *GetMcpServerResponse) SetAssistants(v []CreateAssistantResponseResponseAssistant)`

SetAssistants sets Assistants field to given value.

### HasAssistants

`func (o *GetMcpServerResponse) HasAssistants() bool`

HasAssistants returns a boolean if a field has been set.

### GetAssistantId

`func (o *GetMcpServerResponse) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *GetMcpServerResponse) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *GetMcpServerResponse) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *GetMcpServerResponse) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAssistant

`func (o *GetMcpServerResponse) GetAssistant() CreateAssistantResponseResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *GetMcpServerResponse) GetAssistantOk() (*CreateAssistantResponseResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *GetMcpServerResponse) SetAssistant(v CreateAssistantResponseResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *GetMcpServerResponse) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.

### GetName

`func (o *GetMcpServerResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetMcpServerResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetMcpServerResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetMcpServerResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *GetMcpServerResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *GetMcpServerResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *GetMcpServerResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *GetMcpServerResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *GetMcpServerResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetMcpServerResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetMcpServerResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetMcpServerResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetIcon

`func (o *GetMcpServerResponse) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *GetMcpServerResponse) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *GetMcpServerResponse) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *GetMcpServerResponse) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### SetIconNil

`func (o *GetMcpServerResponse) SetIconNil(b bool)`

 SetIconNil sets the value for Icon to be an explicit nil

### UnsetIcon
`func (o *GetMcpServerResponse) UnsetIcon()`

UnsetIcon ensures that no value is present for Icon, not even an explicit nil
### GetTransportType

`func (o *GetMcpServerResponse) GetTransportType() string`

GetTransportType returns the TransportType field if non-nil, zero value otherwise.

### GetTransportTypeOk

`func (o *GetMcpServerResponse) GetTransportTypeOk() (*string, bool)`

GetTransportTypeOk returns a tuple with the TransportType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransportType

`func (o *GetMcpServerResponse) SetTransportType(v string)`

SetTransportType sets TransportType field to given value.

### HasTransportType

`func (o *GetMcpServerResponse) HasTransportType() bool`

HasTransportType returns a boolean if a field has been set.

### GetConfig

`func (o *GetMcpServerResponse) GetConfig() TestMcpServerConnectionRequestMcpServerConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *GetMcpServerResponse) GetConfigOk() (*TestMcpServerConnectionRequestMcpServerConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *GetMcpServerResponse) SetConfig(v TestMcpServerConnectionRequestMcpServerConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *GetMcpServerResponse) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetEnabled

`func (o *GetMcpServerResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *GetMcpServerResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *GetMcpServerResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *GetMcpServerResponse) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetUsesOauth

`func (o *GetMcpServerResponse) GetUsesOauth() bool`

GetUsesOauth returns the UsesOauth field if non-nil, zero value otherwise.

### GetUsesOauthOk

`func (o *GetMcpServerResponse) GetUsesOauthOk() (*bool, bool)`

GetUsesOauthOk returns a tuple with the UsesOauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsesOauth

`func (o *GetMcpServerResponse) SetUsesOauth(v bool)`

SetUsesOauth sets UsesOauth field to given value.

### HasUsesOauth

`func (o *GetMcpServerResponse) HasUsesOauth() bool`

HasUsesOauth returns a boolean if a field has been set.

### GetAuthorized

`func (o *GetMcpServerResponse) GetAuthorized() bool`

GetAuthorized returns the Authorized field if non-nil, zero value otherwise.

### GetAuthorizedOk

`func (o *GetMcpServerResponse) GetAuthorizedOk() (*bool, bool)`

GetAuthorizedOk returns a tuple with the Authorized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorized

`func (o *GetMcpServerResponse) SetAuthorized(v bool)`

SetAuthorized sets Authorized field to given value.

### HasAuthorized

`func (o *GetMcpServerResponse) HasAuthorized() bool`

HasAuthorized returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetMcpServerResponse) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetMcpServerResponse) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetMcpServerResponse) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetMcpServerResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetMcpServerResponse) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetMcpServerResponse) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetMcpServerResponse) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetMcpServerResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


