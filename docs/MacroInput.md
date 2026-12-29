# MacroInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Visibility** | Pointer to **string** |  | [optional] 
**Actions** | Pointer to [**[]MacroInputActionsInner**](MacroInputActionsInner.md) |  | [optional] 

## Methods

### NewMacroInput

`func NewMacroInput() *MacroInput`

NewMacroInput instantiates a new MacroInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMacroInputWithDefaults

`func NewMacroInputWithDefaults() *MacroInput`

NewMacroInputWithDefaults instantiates a new MacroInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *MacroInput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MacroInput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MacroInput) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MacroInput) HasName() bool`

HasName returns a boolean if a field has been set.

### GetVisibility

`func (o *MacroInput) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *MacroInput) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *MacroInput) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *MacroInput) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.

### GetActions

`func (o *MacroInput) GetActions() []MacroInputActionsInner`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *MacroInput) GetActionsOk() (*[]MacroInputActionsInner, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *MacroInput) SetActions(v []MacroInputActionsInner)`

SetActions sets Actions field to given value.

### HasActions

`func (o *MacroInput) HasActions() bool`

HasActions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


