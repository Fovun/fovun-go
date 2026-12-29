# ListAutomationRulesResponsePayloadInner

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

### NewListAutomationRulesResponsePayloadInner

`func NewListAutomationRulesResponsePayloadInner() *ListAutomationRulesResponsePayloadInner`

NewListAutomationRulesResponsePayloadInner instantiates a new ListAutomationRulesResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAutomationRulesResponsePayloadInnerWithDefaults

`func NewListAutomationRulesResponsePayloadInnerWithDefaults() *ListAutomationRulesResponsePayloadInner`

NewListAutomationRulesResponsePayloadInnerWithDefaults instantiates a new ListAutomationRulesResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListAutomationRulesResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListAutomationRulesResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListAutomationRulesResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListAutomationRulesResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *ListAutomationRulesResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListAutomationRulesResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListAutomationRulesResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListAutomationRulesResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetName

`func (o *ListAutomationRulesResponsePayloadInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListAutomationRulesResponsePayloadInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListAutomationRulesResponsePayloadInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListAutomationRulesResponsePayloadInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *ListAutomationRulesResponsePayloadInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListAutomationRulesResponsePayloadInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListAutomationRulesResponsePayloadInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ListAutomationRulesResponsePayloadInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEventName

`func (o *ListAutomationRulesResponsePayloadInner) GetEventName() string`

GetEventName returns the EventName field if non-nil, zero value otherwise.

### GetEventNameOk

`func (o *ListAutomationRulesResponsePayloadInner) GetEventNameOk() (*string, bool)`

GetEventNameOk returns a tuple with the EventName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventName

`func (o *ListAutomationRulesResponsePayloadInner) SetEventName(v string)`

SetEventName sets EventName field to given value.

### HasEventName

`func (o *ListAutomationRulesResponsePayloadInner) HasEventName() bool`

HasEventName returns a boolean if a field has been set.

### GetConditions

`func (o *ListAutomationRulesResponsePayloadInner) GetConditions() []CreateCustomFilterRequestCustomFilterQueryPayloadInner`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *ListAutomationRulesResponsePayloadInner) GetConditionsOk() (*[]CreateCustomFilterRequestCustomFilterQueryPayloadInner, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *ListAutomationRulesResponsePayloadInner) SetConditions(v []CreateCustomFilterRequestCustomFilterQueryPayloadInner)`

SetConditions sets Conditions field to given value.

### HasConditions

`func (o *ListAutomationRulesResponsePayloadInner) HasConditions() bool`

HasConditions returns a boolean if a field has been set.

### GetActions

`func (o *ListAutomationRulesResponsePayloadInner) GetActions() []MacroInputActionsInner`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *ListAutomationRulesResponsePayloadInner) GetActionsOk() (*[]MacroInputActionsInner, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *ListAutomationRulesResponsePayloadInner) SetActions(v []MacroInputActionsInner)`

SetActions sets Actions field to given value.

### HasActions

`func (o *ListAutomationRulesResponsePayloadInner) HasActions() bool`

HasActions returns a boolean if a field has been set.

### GetCreatedOn

`func (o *ListAutomationRulesResponsePayloadInner) GetCreatedOn() int32`

GetCreatedOn returns the CreatedOn field if non-nil, zero value otherwise.

### GetCreatedOnOk

`func (o *ListAutomationRulesResponsePayloadInner) GetCreatedOnOk() (*int32, bool)`

GetCreatedOnOk returns a tuple with the CreatedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedOn

`func (o *ListAutomationRulesResponsePayloadInner) SetCreatedOn(v int32)`

SetCreatedOn sets CreatedOn field to given value.

### HasCreatedOn

`func (o *ListAutomationRulesResponsePayloadInner) HasCreatedOn() bool`

HasCreatedOn returns a boolean if a field has been set.

### GetActive

`func (o *ListAutomationRulesResponsePayloadInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *ListAutomationRulesResponsePayloadInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *ListAutomationRulesResponsePayloadInner) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *ListAutomationRulesResponsePayloadInner) HasActive() bool`

HasActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


