# ListMessagesResponseMeta

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Labels** | Pointer to **[]string** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**Contact** | Pointer to [**ListMessagesResponseMetaContact**](ListMessagesResponseMetaContact.md) |  | [optional] 
**AgentLastSeenAt** | Pointer to **NullableString** |  | [optional] 
**AssigneeLastSeenAt** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewListMessagesResponseMeta

`func NewListMessagesResponseMeta() *ListMessagesResponseMeta`

NewListMessagesResponseMeta instantiates a new ListMessagesResponseMeta object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListMessagesResponseMetaWithDefaults

`func NewListMessagesResponseMetaWithDefaults() *ListMessagesResponseMeta`

NewListMessagesResponseMetaWithDefaults instantiates a new ListMessagesResponseMeta object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLabels

`func (o *ListMessagesResponseMeta) GetLabels() []string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *ListMessagesResponseMeta) GetLabelsOk() (*[]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *ListMessagesResponseMeta) SetLabels(v []string)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *ListMessagesResponseMeta) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ListMessagesResponseMeta) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListMessagesResponseMeta) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListMessagesResponseMeta) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListMessagesResponseMeta) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetContact

`func (o *ListMessagesResponseMeta) GetContact() ListMessagesResponseMetaContact`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *ListMessagesResponseMeta) GetContactOk() (*ListMessagesResponseMetaContact, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *ListMessagesResponseMeta) SetContact(v ListMessagesResponseMetaContact)`

SetContact sets Contact field to given value.

### HasContact

`func (o *ListMessagesResponseMeta) HasContact() bool`

HasContact returns a boolean if a field has been set.

### GetAgentLastSeenAt

`func (o *ListMessagesResponseMeta) GetAgentLastSeenAt() string`

GetAgentLastSeenAt returns the AgentLastSeenAt field if non-nil, zero value otherwise.

### GetAgentLastSeenAtOk

`func (o *ListMessagesResponseMeta) GetAgentLastSeenAtOk() (*string, bool)`

GetAgentLastSeenAtOk returns a tuple with the AgentLastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentLastSeenAt

`func (o *ListMessagesResponseMeta) SetAgentLastSeenAt(v string)`

SetAgentLastSeenAt sets AgentLastSeenAt field to given value.

### HasAgentLastSeenAt

`func (o *ListMessagesResponseMeta) HasAgentLastSeenAt() bool`

HasAgentLastSeenAt returns a boolean if a field has been set.

### SetAgentLastSeenAtNil

`func (o *ListMessagesResponseMeta) SetAgentLastSeenAtNil(b bool)`

 SetAgentLastSeenAtNil sets the value for AgentLastSeenAt to be an explicit nil

### UnsetAgentLastSeenAt
`func (o *ListMessagesResponseMeta) UnsetAgentLastSeenAt()`

UnsetAgentLastSeenAt ensures that no value is present for AgentLastSeenAt, not even an explicit nil
### GetAssigneeLastSeenAt

`func (o *ListMessagesResponseMeta) GetAssigneeLastSeenAt() string`

GetAssigneeLastSeenAt returns the AssigneeLastSeenAt field if non-nil, zero value otherwise.

### GetAssigneeLastSeenAtOk

`func (o *ListMessagesResponseMeta) GetAssigneeLastSeenAtOk() (*string, bool)`

GetAssigneeLastSeenAtOk returns a tuple with the AssigneeLastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssigneeLastSeenAt

`func (o *ListMessagesResponseMeta) SetAssigneeLastSeenAt(v string)`

SetAssigneeLastSeenAt sets AssigneeLastSeenAt field to given value.

### HasAssigneeLastSeenAt

`func (o *ListMessagesResponseMeta) HasAssigneeLastSeenAt() bool`

HasAssigneeLastSeenAt returns a boolean if a field has been set.

### SetAssigneeLastSeenAtNil

`func (o *ListMessagesResponseMeta) SetAssigneeLastSeenAtNil(b bool)`

 SetAssigneeLastSeenAtNil sets the value for AssigneeLastSeenAt to be an explicit nil

### UnsetAssigneeLastSeenAt
`func (o *ListMessagesResponseMeta) UnsetAssigneeLastSeenAt()`

UnsetAssigneeLastSeenAt ensures that no value is present for AssigneeLastSeenAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


