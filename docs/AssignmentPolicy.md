# AssignmentPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**AssignmentOrder** | Pointer to **string** |  | [optional] 
**ConversationPriority** | Pointer to **string** |  | [optional] 
**FairDistributionLimit** | Pointer to **int32** |  | [optional] 
**FairDistributionWindow** | Pointer to **int32** |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**AssignedInboxCount** | Pointer to **int32** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewAssignmentPolicy

`func NewAssignmentPolicy() *AssignmentPolicy`

NewAssignmentPolicy instantiates a new AssignmentPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssignmentPolicyWithDefaults

`func NewAssignmentPolicyWithDefaults() *AssignmentPolicy`

NewAssignmentPolicyWithDefaults instantiates a new AssignmentPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AssignmentPolicy) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AssignmentPolicy) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AssignmentPolicy) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *AssignmentPolicy) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *AssignmentPolicy) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AssignmentPolicy) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AssignmentPolicy) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AssignmentPolicy) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *AssignmentPolicy) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AssignmentPolicy) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AssignmentPolicy) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AssignmentPolicy) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAssignmentOrder

`func (o *AssignmentPolicy) GetAssignmentOrder() string`

GetAssignmentOrder returns the AssignmentOrder field if non-nil, zero value otherwise.

### GetAssignmentOrderOk

`func (o *AssignmentPolicy) GetAssignmentOrderOk() (*string, bool)`

GetAssignmentOrderOk returns a tuple with the AssignmentOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignmentOrder

`func (o *AssignmentPolicy) SetAssignmentOrder(v string)`

SetAssignmentOrder sets AssignmentOrder field to given value.

### HasAssignmentOrder

`func (o *AssignmentPolicy) HasAssignmentOrder() bool`

HasAssignmentOrder returns a boolean if a field has been set.

### GetConversationPriority

`func (o *AssignmentPolicy) GetConversationPriority() string`

GetConversationPriority returns the ConversationPriority field if non-nil, zero value otherwise.

### GetConversationPriorityOk

`func (o *AssignmentPolicy) GetConversationPriorityOk() (*string, bool)`

GetConversationPriorityOk returns a tuple with the ConversationPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationPriority

`func (o *AssignmentPolicy) SetConversationPriority(v string)`

SetConversationPriority sets ConversationPriority field to given value.

### HasConversationPriority

`func (o *AssignmentPolicy) HasConversationPriority() bool`

HasConversationPriority returns a boolean if a field has been set.

### GetFairDistributionLimit

`func (o *AssignmentPolicy) GetFairDistributionLimit() int32`

GetFairDistributionLimit returns the FairDistributionLimit field if non-nil, zero value otherwise.

### GetFairDistributionLimitOk

`func (o *AssignmentPolicy) GetFairDistributionLimitOk() (*int32, bool)`

GetFairDistributionLimitOk returns a tuple with the FairDistributionLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFairDistributionLimit

`func (o *AssignmentPolicy) SetFairDistributionLimit(v int32)`

SetFairDistributionLimit sets FairDistributionLimit field to given value.

### HasFairDistributionLimit

`func (o *AssignmentPolicy) HasFairDistributionLimit() bool`

HasFairDistributionLimit returns a boolean if a field has been set.

### GetFairDistributionWindow

`func (o *AssignmentPolicy) GetFairDistributionWindow() int32`

GetFairDistributionWindow returns the FairDistributionWindow field if non-nil, zero value otherwise.

### GetFairDistributionWindowOk

`func (o *AssignmentPolicy) GetFairDistributionWindowOk() (*int32, bool)`

GetFairDistributionWindowOk returns a tuple with the FairDistributionWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFairDistributionWindow

`func (o *AssignmentPolicy) SetFairDistributionWindow(v int32)`

SetFairDistributionWindow sets FairDistributionWindow field to given value.

### HasFairDistributionWindow

`func (o *AssignmentPolicy) HasFairDistributionWindow() bool`

HasFairDistributionWindow returns a boolean if a field has been set.

### GetEnabled

`func (o *AssignmentPolicy) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AssignmentPolicy) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AssignmentPolicy) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *AssignmentPolicy) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetAssignedInboxCount

`func (o *AssignmentPolicy) GetAssignedInboxCount() int32`

GetAssignedInboxCount returns the AssignedInboxCount field if non-nil, zero value otherwise.

### GetAssignedInboxCountOk

`func (o *AssignmentPolicy) GetAssignedInboxCountOk() (*int32, bool)`

GetAssignedInboxCountOk returns a tuple with the AssignedInboxCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedInboxCount

`func (o *AssignmentPolicy) SetAssignedInboxCount(v int32)`

SetAssignedInboxCount sets AssignedInboxCount field to given value.

### HasAssignedInboxCount

`func (o *AssignmentPolicy) HasAssignedInboxCount() bool`

HasAssignedInboxCount returns a boolean if a field has been set.

### GetCreatedAt

`func (o *AssignmentPolicy) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AssignmentPolicy) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AssignmentPolicy) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *AssignmentPolicy) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *AssignmentPolicy) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AssignmentPolicy) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AssignmentPolicy) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *AssignmentPolicy) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


