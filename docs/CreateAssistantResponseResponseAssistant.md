# CreateAssistantResponseResponseAssistant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **int32** |  | [optional] 
**AvatarUrl** | Pointer to **string** |  | [optional] 
**Config** | Pointer to [**UpdateAssistantResponseConfig**](UpdateAssistantResponseConfig.md) |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Guardrails** | Pointer to **NullableString** |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**InboxIds** | Pointer to **[]interface{}** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**ResponseGuidelines** | Pointer to **NullableString** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewCreateAssistantResponseResponseAssistant

`func NewCreateAssistantResponseResponseAssistant() *CreateAssistantResponseResponseAssistant`

NewCreateAssistantResponseResponseAssistant instantiates a new CreateAssistantResponseResponseAssistant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateAssistantResponseResponseAssistantWithDefaults

`func NewCreateAssistantResponseResponseAssistantWithDefaults() *CreateAssistantResponseResponseAssistant`

NewCreateAssistantResponseResponseAssistantWithDefaults instantiates a new CreateAssistantResponseResponseAssistant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *CreateAssistantResponseResponseAssistant) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateAssistantResponseResponseAssistant) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateAssistantResponseResponseAssistant) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateAssistantResponseResponseAssistant) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *CreateAssistantResponseResponseAssistant) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *CreateAssistantResponseResponseAssistant) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *CreateAssistantResponseResponseAssistant) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *CreateAssistantResponseResponseAssistant) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetConfig

`func (o *CreateAssistantResponseResponseAssistant) GetConfig() UpdateAssistantResponseConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *CreateAssistantResponseResponseAssistant) GetConfigOk() (*UpdateAssistantResponseConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *CreateAssistantResponseResponseAssistant) SetConfig(v UpdateAssistantResponseConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *CreateAssistantResponseResponseAssistant) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateAssistantResponseResponseAssistant) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateAssistantResponseResponseAssistant) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateAssistantResponseResponseAssistant) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateAssistantResponseResponseAssistant) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDescription

`func (o *CreateAssistantResponseResponseAssistant) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateAssistantResponseResponseAssistant) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateAssistantResponseResponseAssistant) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateAssistantResponseResponseAssistant) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetGuardrails

`func (o *CreateAssistantResponseResponseAssistant) GetGuardrails() string`

GetGuardrails returns the Guardrails field if non-nil, zero value otherwise.

### GetGuardrailsOk

`func (o *CreateAssistantResponseResponseAssistant) GetGuardrailsOk() (*string, bool)`

GetGuardrailsOk returns a tuple with the Guardrails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGuardrails

`func (o *CreateAssistantResponseResponseAssistant) SetGuardrails(v string)`

SetGuardrails sets Guardrails field to given value.

### HasGuardrails

`func (o *CreateAssistantResponseResponseAssistant) HasGuardrails() bool`

HasGuardrails returns a boolean if a field has been set.

### SetGuardrailsNil

`func (o *CreateAssistantResponseResponseAssistant) SetGuardrailsNil(b bool)`

 SetGuardrailsNil sets the value for Guardrails to be an explicit nil

### UnsetGuardrails
`func (o *CreateAssistantResponseResponseAssistant) UnsetGuardrails()`

UnsetGuardrails ensures that no value is present for Guardrails, not even an explicit nil
### GetId

`func (o *CreateAssistantResponseResponseAssistant) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateAssistantResponseResponseAssistant) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateAssistantResponseResponseAssistant) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateAssistantResponseResponseAssistant) HasId() bool`

HasId returns a boolean if a field has been set.

### GetInboxIds

`func (o *CreateAssistantResponseResponseAssistant) GetInboxIds() []interface{}`

GetInboxIds returns the InboxIds field if non-nil, zero value otherwise.

### GetInboxIdsOk

`func (o *CreateAssistantResponseResponseAssistant) GetInboxIdsOk() (*[]interface{}, bool)`

GetInboxIdsOk returns a tuple with the InboxIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxIds

`func (o *CreateAssistantResponseResponseAssistant) SetInboxIds(v []interface{})`

SetInboxIds sets InboxIds field to given value.

### HasInboxIds

`func (o *CreateAssistantResponseResponseAssistant) HasInboxIds() bool`

HasInboxIds returns a boolean if a field has been set.

### GetName

`func (o *CreateAssistantResponseResponseAssistant) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateAssistantResponseResponseAssistant) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateAssistantResponseResponseAssistant) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateAssistantResponseResponseAssistant) HasName() bool`

HasName returns a boolean if a field has been set.

### GetResponseGuidelines

`func (o *CreateAssistantResponseResponseAssistant) GetResponseGuidelines() string`

GetResponseGuidelines returns the ResponseGuidelines field if non-nil, zero value otherwise.

### GetResponseGuidelinesOk

`func (o *CreateAssistantResponseResponseAssistant) GetResponseGuidelinesOk() (*string, bool)`

GetResponseGuidelinesOk returns a tuple with the ResponseGuidelines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseGuidelines

`func (o *CreateAssistantResponseResponseAssistant) SetResponseGuidelines(v string)`

SetResponseGuidelines sets ResponseGuidelines field to given value.

### HasResponseGuidelines

`func (o *CreateAssistantResponseResponseAssistant) HasResponseGuidelines() bool`

HasResponseGuidelines returns a boolean if a field has been set.

### SetResponseGuidelinesNil

`func (o *CreateAssistantResponseResponseAssistant) SetResponseGuidelinesNil(b bool)`

 SetResponseGuidelinesNil sets the value for ResponseGuidelines to be an explicit nil

### UnsetResponseGuidelines
`func (o *CreateAssistantResponseResponseAssistant) UnsetResponseGuidelines()`

UnsetResponseGuidelines ensures that no value is present for ResponseGuidelines, not even an explicit nil
### GetUpdatedAt

`func (o *CreateAssistantResponseResponseAssistant) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreateAssistantResponseResponseAssistant) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreateAssistantResponseResponseAssistant) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreateAssistantResponseResponseAssistant) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


