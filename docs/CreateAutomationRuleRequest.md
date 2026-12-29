# CreateAutomationRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**EventName** | Pointer to **string** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**Conditions** | Pointer to [**[]CreateCustomFilterRequestCustomFilterQueryPayloadInner**](CreateCustomFilterRequestCustomFilterQueryPayloadInner.md) |  | [optional] 
**Actions** | Pointer to [**[]MacroInputActionsInner**](MacroInputActionsInner.md) |  | [optional] 

## Methods

### NewCreateAutomationRuleRequest

`func NewCreateAutomationRuleRequest() *CreateAutomationRuleRequest`

NewCreateAutomationRuleRequest instantiates a new CreateAutomationRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateAutomationRuleRequestWithDefaults

`func NewCreateAutomationRuleRequestWithDefaults() *CreateAutomationRuleRequest`

NewCreateAutomationRuleRequestWithDefaults instantiates a new CreateAutomationRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateAutomationRuleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateAutomationRuleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateAutomationRuleRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateAutomationRuleRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *CreateAutomationRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateAutomationRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateAutomationRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateAutomationRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEventName

`func (o *CreateAutomationRuleRequest) GetEventName() string`

GetEventName returns the EventName field if non-nil, zero value otherwise.

### GetEventNameOk

`func (o *CreateAutomationRuleRequest) GetEventNameOk() (*string, bool)`

GetEventNameOk returns a tuple with the EventName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventName

`func (o *CreateAutomationRuleRequest) SetEventName(v string)`

SetEventName sets EventName field to given value.

### HasEventName

`func (o *CreateAutomationRuleRequest) HasEventName() bool`

HasEventName returns a boolean if a field has been set.

### GetActive

`func (o *CreateAutomationRuleRequest) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *CreateAutomationRuleRequest) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *CreateAutomationRuleRequest) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *CreateAutomationRuleRequest) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetConditions

`func (o *CreateAutomationRuleRequest) GetConditions() []CreateCustomFilterRequestCustomFilterQueryPayloadInner`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *CreateAutomationRuleRequest) GetConditionsOk() (*[]CreateCustomFilterRequestCustomFilterQueryPayloadInner, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *CreateAutomationRuleRequest) SetConditions(v []CreateCustomFilterRequestCustomFilterQueryPayloadInner)`

SetConditions sets Conditions field to given value.

### HasConditions

`func (o *CreateAutomationRuleRequest) HasConditions() bool`

HasConditions returns a boolean if a field has been set.

### GetActions

`func (o *CreateAutomationRuleRequest) GetActions() []MacroInputActionsInner`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *CreateAutomationRuleRequest) GetActionsOk() (*[]MacroInputActionsInner, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *CreateAutomationRuleRequest) SetActions(v []MacroInputActionsInner)`

SetActions sets Actions field to given value.

### HasActions

`func (o *CreateAutomationRuleRequest) HasActions() bool`

HasActions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


