# UpdateScenarioResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Instruction** | Pointer to **string** |  | [optional] 
**Tools** | Pointer to **NullableString** |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**AssistantId** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Assistant** | Pointer to [**CreateScenarioResponseAssistant**](CreateScenarioResponseAssistant.md) |  | [optional] 

## Methods

### NewUpdateScenarioResponse

`func NewUpdateScenarioResponse() *UpdateScenarioResponse`

NewUpdateScenarioResponse instantiates a new UpdateScenarioResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateScenarioResponseWithDefaults

`func NewUpdateScenarioResponseWithDefaults() *UpdateScenarioResponse`

NewUpdateScenarioResponseWithDefaults instantiates a new UpdateScenarioResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdateScenarioResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateScenarioResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateScenarioResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *UpdateScenarioResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *UpdateScenarioResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *UpdateScenarioResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *UpdateScenarioResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *UpdateScenarioResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateScenarioResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateScenarioResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateScenarioResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateScenarioResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetInstruction

`func (o *UpdateScenarioResponse) GetInstruction() string`

GetInstruction returns the Instruction field if non-nil, zero value otherwise.

### GetInstructionOk

`func (o *UpdateScenarioResponse) GetInstructionOk() (*string, bool)`

GetInstructionOk returns a tuple with the Instruction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstruction

`func (o *UpdateScenarioResponse) SetInstruction(v string)`

SetInstruction sets Instruction field to given value.

### HasInstruction

`func (o *UpdateScenarioResponse) HasInstruction() bool`

HasInstruction returns a boolean if a field has been set.

### GetTools

`func (o *UpdateScenarioResponse) GetTools() string`

GetTools returns the Tools field if non-nil, zero value otherwise.

### GetToolsOk

`func (o *UpdateScenarioResponse) GetToolsOk() (*string, bool)`

GetToolsOk returns a tuple with the Tools field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTools

`func (o *UpdateScenarioResponse) SetTools(v string)`

SetTools sets Tools field to given value.

### HasTools

`func (o *UpdateScenarioResponse) HasTools() bool`

HasTools returns a boolean if a field has been set.

### SetToolsNil

`func (o *UpdateScenarioResponse) SetToolsNil(b bool)`

 SetToolsNil sets the value for Tools to be an explicit nil

### UnsetTools
`func (o *UpdateScenarioResponse) UnsetTools()`

UnsetTools ensures that no value is present for Tools, not even an explicit nil
### GetEnabled

`func (o *UpdateScenarioResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UpdateScenarioResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UpdateScenarioResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *UpdateScenarioResponse) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetAssistantId

`func (o *UpdateScenarioResponse) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *UpdateScenarioResponse) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *UpdateScenarioResponse) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *UpdateScenarioResponse) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAccountId

`func (o *UpdateScenarioResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *UpdateScenarioResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *UpdateScenarioResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *UpdateScenarioResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *UpdateScenarioResponse) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *UpdateScenarioResponse) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *UpdateScenarioResponse) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *UpdateScenarioResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *UpdateScenarioResponse) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *UpdateScenarioResponse) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *UpdateScenarioResponse) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *UpdateScenarioResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetAssistant

`func (o *UpdateScenarioResponse) GetAssistant() CreateScenarioResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *UpdateScenarioResponse) GetAssistantOk() (*CreateScenarioResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *UpdateScenarioResponse) SetAssistant(v CreateScenarioResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *UpdateScenarioResponse) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


