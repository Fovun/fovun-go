# ListScenariosResponsePayloadInner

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

### NewListScenariosResponsePayloadInner

`func NewListScenariosResponsePayloadInner() *ListScenariosResponsePayloadInner`

NewListScenariosResponsePayloadInner instantiates a new ListScenariosResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListScenariosResponsePayloadInnerWithDefaults

`func NewListScenariosResponsePayloadInnerWithDefaults() *ListScenariosResponsePayloadInner`

NewListScenariosResponsePayloadInnerWithDefaults instantiates a new ListScenariosResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListScenariosResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListScenariosResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListScenariosResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListScenariosResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *ListScenariosResponsePayloadInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ListScenariosResponsePayloadInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ListScenariosResponsePayloadInner) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ListScenariosResponsePayloadInner) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *ListScenariosResponsePayloadInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListScenariosResponsePayloadInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListScenariosResponsePayloadInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ListScenariosResponsePayloadInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetInstruction

`func (o *ListScenariosResponsePayloadInner) GetInstruction() string`

GetInstruction returns the Instruction field if non-nil, zero value otherwise.

### GetInstructionOk

`func (o *ListScenariosResponsePayloadInner) GetInstructionOk() (*string, bool)`

GetInstructionOk returns a tuple with the Instruction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstruction

`func (o *ListScenariosResponsePayloadInner) SetInstruction(v string)`

SetInstruction sets Instruction field to given value.

### HasInstruction

`func (o *ListScenariosResponsePayloadInner) HasInstruction() bool`

HasInstruction returns a boolean if a field has been set.

### GetTools

`func (o *ListScenariosResponsePayloadInner) GetTools() string`

GetTools returns the Tools field if non-nil, zero value otherwise.

### GetToolsOk

`func (o *ListScenariosResponsePayloadInner) GetToolsOk() (*string, bool)`

GetToolsOk returns a tuple with the Tools field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTools

`func (o *ListScenariosResponsePayloadInner) SetTools(v string)`

SetTools sets Tools field to given value.

### HasTools

`func (o *ListScenariosResponsePayloadInner) HasTools() bool`

HasTools returns a boolean if a field has been set.

### SetToolsNil

`func (o *ListScenariosResponsePayloadInner) SetToolsNil(b bool)`

 SetToolsNil sets the value for Tools to be an explicit nil

### UnsetTools
`func (o *ListScenariosResponsePayloadInner) UnsetTools()`

UnsetTools ensures that no value is present for Tools, not even an explicit nil
### GetEnabled

`func (o *ListScenariosResponsePayloadInner) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListScenariosResponsePayloadInner) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListScenariosResponsePayloadInner) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *ListScenariosResponsePayloadInner) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetAssistantId

`func (o *ListScenariosResponsePayloadInner) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *ListScenariosResponsePayloadInner) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *ListScenariosResponsePayloadInner) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *ListScenariosResponsePayloadInner) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAccountId

`func (o *ListScenariosResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListScenariosResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListScenariosResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListScenariosResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListScenariosResponsePayloadInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListScenariosResponsePayloadInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListScenariosResponsePayloadInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListScenariosResponsePayloadInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ListScenariosResponsePayloadInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListScenariosResponsePayloadInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListScenariosResponsePayloadInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListScenariosResponsePayloadInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetAssistant

`func (o *ListScenariosResponsePayloadInner) GetAssistant() CreateScenarioResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *ListScenariosResponsePayloadInner) GetAssistantOk() (*CreateScenarioResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *ListScenariosResponsePayloadInner) SetAssistant(v CreateScenarioResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *ListScenariosResponsePayloadInner) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


