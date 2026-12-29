# Agent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**AvailabilityStatus** | Pointer to **string** |  | [optional] 
**AutoOffline** | Pointer to **bool** |  | [optional] 
**Confirmed** | Pointer to **bool** |  | [optional] 
**Email** | Pointer to **string** |  | [optional] 
**AvailableName** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Role** | Pointer to **string** |  | [optional] 
**Thumbnail** | Pointer to **string** |  | [optional] 
**CustomRoleId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewAgent

`func NewAgent() *Agent`

NewAgent instantiates a new Agent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAgentWithDefaults

`func NewAgentWithDefaults() *Agent`

NewAgentWithDefaults instantiates a new Agent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Agent) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Agent) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Agent) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *Agent) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *Agent) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *Agent) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *Agent) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *Agent) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAvailabilityStatus

`func (o *Agent) GetAvailabilityStatus() string`

GetAvailabilityStatus returns the AvailabilityStatus field if non-nil, zero value otherwise.

### GetAvailabilityStatusOk

`func (o *Agent) GetAvailabilityStatusOk() (*string, bool)`

GetAvailabilityStatusOk returns a tuple with the AvailabilityStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailabilityStatus

`func (o *Agent) SetAvailabilityStatus(v string)`

SetAvailabilityStatus sets AvailabilityStatus field to given value.

### HasAvailabilityStatus

`func (o *Agent) HasAvailabilityStatus() bool`

HasAvailabilityStatus returns a boolean if a field has been set.

### GetAutoOffline

`func (o *Agent) GetAutoOffline() bool`

GetAutoOffline returns the AutoOffline field if non-nil, zero value otherwise.

### GetAutoOfflineOk

`func (o *Agent) GetAutoOfflineOk() (*bool, bool)`

GetAutoOfflineOk returns a tuple with the AutoOffline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoOffline

`func (o *Agent) SetAutoOffline(v bool)`

SetAutoOffline sets AutoOffline field to given value.

### HasAutoOffline

`func (o *Agent) HasAutoOffline() bool`

HasAutoOffline returns a boolean if a field has been set.

### GetConfirmed

`func (o *Agent) GetConfirmed() bool`

GetConfirmed returns the Confirmed field if non-nil, zero value otherwise.

### GetConfirmedOk

`func (o *Agent) GetConfirmedOk() (*bool, bool)`

GetConfirmedOk returns a tuple with the Confirmed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmed

`func (o *Agent) SetConfirmed(v bool)`

SetConfirmed sets Confirmed field to given value.

### HasConfirmed

`func (o *Agent) HasConfirmed() bool`

HasConfirmed returns a boolean if a field has been set.

### GetEmail

`func (o *Agent) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *Agent) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *Agent) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *Agent) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetAvailableName

`func (o *Agent) GetAvailableName() string`

GetAvailableName returns the AvailableName field if non-nil, zero value otherwise.

### GetAvailableNameOk

`func (o *Agent) GetAvailableNameOk() (*string, bool)`

GetAvailableNameOk returns a tuple with the AvailableName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailableName

`func (o *Agent) SetAvailableName(v string)`

SetAvailableName sets AvailableName field to given value.

### HasAvailableName

`func (o *Agent) HasAvailableName() bool`

HasAvailableName returns a boolean if a field has been set.

### GetName

`func (o *Agent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Agent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Agent) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *Agent) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRole

`func (o *Agent) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *Agent) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *Agent) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *Agent) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetThumbnail

`func (o *Agent) GetThumbnail() string`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *Agent) GetThumbnailOk() (*string, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *Agent) SetThumbnail(v string)`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *Agent) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### GetCustomRoleId

`func (o *Agent) GetCustomRoleId() string`

GetCustomRoleId returns the CustomRoleId field if non-nil, zero value otherwise.

### GetCustomRoleIdOk

`func (o *Agent) GetCustomRoleIdOk() (*string, bool)`

GetCustomRoleIdOk returns a tuple with the CustomRoleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomRoleId

`func (o *Agent) SetCustomRoleId(v string)`

SetCustomRoleId sets CustomRoleId field to given value.

### HasCustomRoleId

`func (o *Agent) HasCustomRoleId() bool`

HasCustomRoleId returns a boolean if a field has been set.

### SetCustomRoleIdNil

`func (o *Agent) SetCustomRoleIdNil(b bool)`

 SetCustomRoleIdNil sets the value for CustomRoleId to be an explicit nil

### UnsetCustomRoleId
`func (o *Agent) UnsetCustomRoleId()`

UnsetCustomRoleId ensures that no value is present for CustomRoleId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


