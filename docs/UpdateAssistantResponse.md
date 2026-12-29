# UpdateAssistantResponse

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

### NewUpdateAssistantResponse

`func NewUpdateAssistantResponse() *UpdateAssistantResponse`

NewUpdateAssistantResponse instantiates a new UpdateAssistantResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateAssistantResponseWithDefaults

`func NewUpdateAssistantResponseWithDefaults() *UpdateAssistantResponse`

NewUpdateAssistantResponseWithDefaults instantiates a new UpdateAssistantResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *UpdateAssistantResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *UpdateAssistantResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *UpdateAssistantResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *UpdateAssistantResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *UpdateAssistantResponse) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *UpdateAssistantResponse) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *UpdateAssistantResponse) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *UpdateAssistantResponse) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetConfig

`func (o *UpdateAssistantResponse) GetConfig() UpdateAssistantResponseConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *UpdateAssistantResponse) GetConfigOk() (*UpdateAssistantResponseConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *UpdateAssistantResponse) SetConfig(v UpdateAssistantResponseConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *UpdateAssistantResponse) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetCreatedAt

`func (o *UpdateAssistantResponse) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *UpdateAssistantResponse) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *UpdateAssistantResponse) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *UpdateAssistantResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateAssistantResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateAssistantResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateAssistantResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateAssistantResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetGuardrails

`func (o *UpdateAssistantResponse) GetGuardrails() string`

GetGuardrails returns the Guardrails field if non-nil, zero value otherwise.

### GetGuardrailsOk

`func (o *UpdateAssistantResponse) GetGuardrailsOk() (*string, bool)`

GetGuardrailsOk returns a tuple with the Guardrails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGuardrails

`func (o *UpdateAssistantResponse) SetGuardrails(v string)`

SetGuardrails sets Guardrails field to given value.

### HasGuardrails

`func (o *UpdateAssistantResponse) HasGuardrails() bool`

HasGuardrails returns a boolean if a field has been set.

### SetGuardrailsNil

`func (o *UpdateAssistantResponse) SetGuardrailsNil(b bool)`

 SetGuardrailsNil sets the value for Guardrails to be an explicit nil

### UnsetGuardrails
`func (o *UpdateAssistantResponse) UnsetGuardrails()`

UnsetGuardrails ensures that no value is present for Guardrails, not even an explicit nil
### GetId

`func (o *UpdateAssistantResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateAssistantResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateAssistantResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *UpdateAssistantResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetInboxIds

`func (o *UpdateAssistantResponse) GetInboxIds() []interface{}`

GetInboxIds returns the InboxIds field if non-nil, zero value otherwise.

### GetInboxIdsOk

`func (o *UpdateAssistantResponse) GetInboxIdsOk() (*[]interface{}, bool)`

GetInboxIdsOk returns a tuple with the InboxIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxIds

`func (o *UpdateAssistantResponse) SetInboxIds(v []interface{})`

SetInboxIds sets InboxIds field to given value.

### HasInboxIds

`func (o *UpdateAssistantResponse) HasInboxIds() bool`

HasInboxIds returns a boolean if a field has been set.

### GetName

`func (o *UpdateAssistantResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateAssistantResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateAssistantResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateAssistantResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetResponseGuidelines

`func (o *UpdateAssistantResponse) GetResponseGuidelines() string`

GetResponseGuidelines returns the ResponseGuidelines field if non-nil, zero value otherwise.

### GetResponseGuidelinesOk

`func (o *UpdateAssistantResponse) GetResponseGuidelinesOk() (*string, bool)`

GetResponseGuidelinesOk returns a tuple with the ResponseGuidelines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseGuidelines

`func (o *UpdateAssistantResponse) SetResponseGuidelines(v string)`

SetResponseGuidelines sets ResponseGuidelines field to given value.

### HasResponseGuidelines

`func (o *UpdateAssistantResponse) HasResponseGuidelines() bool`

HasResponseGuidelines returns a boolean if a field has been set.

### SetResponseGuidelinesNil

`func (o *UpdateAssistantResponse) SetResponseGuidelinesNil(b bool)`

 SetResponseGuidelinesNil sets the value for ResponseGuidelines to be an explicit nil

### UnsetResponseGuidelines
`func (o *UpdateAssistantResponse) UnsetResponseGuidelines()`

UnsetResponseGuidelines ensures that no value is present for ResponseGuidelines, not even an explicit nil
### GetUpdatedAt

`func (o *UpdateAssistantResponse) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *UpdateAssistantResponse) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *UpdateAssistantResponse) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *UpdateAssistantResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


