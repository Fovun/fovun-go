# CreateMacroResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Visibility** | Pointer to **string** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Actions** | Pointer to [**[]MacroInputActionsInner**](MacroInputActionsInner.md) |  | [optional] 

## Methods

### NewCreateMacroResponsePayload

`func NewCreateMacroResponsePayload() *CreateMacroResponsePayload`

NewCreateMacroResponsePayload instantiates a new CreateMacroResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateMacroResponsePayloadWithDefaults

`func NewCreateMacroResponsePayloadWithDefaults() *CreateMacroResponsePayload`

NewCreateMacroResponsePayloadWithDefaults instantiates a new CreateMacroResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateMacroResponsePayload) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateMacroResponsePayload) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateMacroResponsePayload) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateMacroResponsePayload) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *CreateMacroResponsePayload) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateMacroResponsePayload) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateMacroResponsePayload) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateMacroResponsePayload) HasName() bool`

HasName returns a boolean if a field has been set.

### GetVisibility

`func (o *CreateMacroResponsePayload) GetVisibility() string`

GetVisibility returns the Visibility field if non-nil, zero value otherwise.

### GetVisibilityOk

`func (o *CreateMacroResponsePayload) GetVisibilityOk() (*string, bool)`

GetVisibilityOk returns a tuple with the Visibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibility

`func (o *CreateMacroResponsePayload) SetVisibility(v string)`

SetVisibility sets Visibility field to given value.

### HasVisibility

`func (o *CreateMacroResponsePayload) HasVisibility() bool`

HasVisibility returns a boolean if a field has been set.

### GetAccountId

`func (o *CreateMacroResponsePayload) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateMacroResponsePayload) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateMacroResponsePayload) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateMacroResponsePayload) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetActions

`func (o *CreateMacroResponsePayload) GetActions() []MacroInputActionsInner`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *CreateMacroResponsePayload) GetActionsOk() (*[]MacroInputActionsInner, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *CreateMacroResponsePayload) SetActions(v []MacroInputActionsInner)`

SetActions sets Actions field to given value.

### HasActions

`func (o *CreateMacroResponsePayload) HasActions() bool`

HasActions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


