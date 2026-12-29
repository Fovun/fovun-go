# CreateTeamRequestTeam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**AllowAutoAssign** | Pointer to **bool** |  | [optional] 

## Methods

### NewCreateTeamRequestTeam

`func NewCreateTeamRequestTeam() *CreateTeamRequestTeam`

NewCreateTeamRequestTeam instantiates a new CreateTeamRequestTeam object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateTeamRequestTeamWithDefaults

`func NewCreateTeamRequestTeamWithDefaults() *CreateTeamRequestTeam`

NewCreateTeamRequestTeamWithDefaults instantiates a new CreateTeamRequestTeam object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateTeamRequestTeam) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateTeamRequestTeam) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateTeamRequestTeam) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateTeamRequestTeam) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *CreateTeamRequestTeam) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateTeamRequestTeam) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateTeamRequestTeam) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateTeamRequestTeam) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAllowAutoAssign

`func (o *CreateTeamRequestTeam) GetAllowAutoAssign() bool`

GetAllowAutoAssign returns the AllowAutoAssign field if non-nil, zero value otherwise.

### GetAllowAutoAssignOk

`func (o *CreateTeamRequestTeam) GetAllowAutoAssignOk() (*bool, bool)`

GetAllowAutoAssignOk returns a tuple with the AllowAutoAssign field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowAutoAssign

`func (o *CreateTeamRequestTeam) SetAllowAutoAssign(v bool)`

SetAllowAutoAssign sets AllowAutoAssign field to given value.

### HasAllowAutoAssign

`func (o *CreateTeamRequestTeam) HasAllowAutoAssign() bool`

HasAllowAutoAssign returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


