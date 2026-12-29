# CreateAutomationRuleResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**EventName** | Pointer to **string** |  | [optional] 
**Conditions** | Pointer to [**[]CreateCustomFilterRequestCustomFilterQueryPayloadInner**](CreateCustomFilterRequestCustomFilterQueryPayloadInner.md) |  | [optional] 
**Actions** | Pointer to [**[]MacroInputActionsInner**](MacroInputActionsInner.md) |  | [optional] 
**CreatedOn** | Pointer to **int32** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 

## Methods

### NewCreateAutomationRuleResponse

`func NewCreateAutomationRuleResponse() *CreateAutomationRuleResponse`

NewCreateAutomationRuleResponse instantiates a new CreateAutomationRuleResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateAutomationRuleResponseWithDefaults

`func NewCreateAutomationRuleResponseWithDefaults() *CreateAutomationRuleResponse`

NewCreateAutomationRuleResponseWithDefaults instantiates a new CreateAutomationRuleResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateAutomationRuleResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateAutomationRuleResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateAutomationRuleResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateAutomationRuleResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *CreateAutomationRuleResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateAutomationRuleResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateAutomationRuleResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateAutomationRuleResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetName

`func (o *CreateAutomationRuleResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateAutomationRuleResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateAutomationRuleResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateAutomationRuleResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *CreateAutomationRuleResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateAutomationRuleResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateAutomationRuleResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateAutomationRuleResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEventName

`func (o *CreateAutomationRuleResponse) GetEventName() string`

GetEventName returns the EventName field if non-nil, zero value otherwise.

### GetEventNameOk

`func (o *CreateAutomationRuleResponse) GetEventNameOk() (*string, bool)`

GetEventNameOk returns a tuple with the EventName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventName

`func (o *CreateAutomationRuleResponse) SetEventName(v string)`

SetEventName sets EventName field to given value.

### HasEventName

`func (o *CreateAutomationRuleResponse) HasEventName() bool`

HasEventName returns a boolean if a field has been set.

### GetConditions

`func (o *CreateAutomationRuleResponse) GetConditions() []CreateCustomFilterRequestCustomFilterQueryPayloadInner`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *CreateAutomationRuleResponse) GetConditionsOk() (*[]CreateCustomFilterRequestCustomFilterQueryPayloadInner, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *CreateAutomationRuleResponse) SetConditions(v []CreateCustomFilterRequestCustomFilterQueryPayloadInner)`

SetConditions sets Conditions field to given value.

### HasConditions

`func (o *CreateAutomationRuleResponse) HasConditions() bool`

HasConditions returns a boolean if a field has been set.

### GetActions

`func (o *CreateAutomationRuleResponse) GetActions() []MacroInputActionsInner`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *CreateAutomationRuleResponse) GetActionsOk() (*[]MacroInputActionsInner, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *CreateAutomationRuleResponse) SetActions(v []MacroInputActionsInner)`

SetActions sets Actions field to given value.

### HasActions

`func (o *CreateAutomationRuleResponse) HasActions() bool`

HasActions returns a boolean if a field has been set.

### GetCreatedOn

`func (o *CreateAutomationRuleResponse) GetCreatedOn() int32`

GetCreatedOn returns the CreatedOn field if non-nil, zero value otherwise.

### GetCreatedOnOk

`func (o *CreateAutomationRuleResponse) GetCreatedOnOk() (*int32, bool)`

GetCreatedOnOk returns a tuple with the CreatedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedOn

`func (o *CreateAutomationRuleResponse) SetCreatedOn(v int32)`

SetCreatedOn sets CreatedOn field to given value.

### HasCreatedOn

`func (o *CreateAutomationRuleResponse) HasCreatedOn() bool`

HasCreatedOn returns a boolean if a field has been set.

### GetActive

`func (o *CreateAutomationRuleResponse) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *CreateAutomationRuleResponse) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *CreateAutomationRuleResponse) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *CreateAutomationRuleResponse) HasActive() bool`

HasActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


