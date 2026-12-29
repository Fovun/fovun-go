# GetApiToolResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**AssistantId** | Pointer to **int32** |  | [optional] 
**Assistant** | Pointer to [**CreateAssistantResponseResponseAssistant**](CreateAssistantResponseResponseAssistant.md) |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Icon** | Pointer to **NullableString** |  | [optional] 
**ApiSpec** | Pointer to [**CreateApiToolRequestApiToolApiSpec**](CreateApiToolRequestApiToolApiSpec.md) |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewGetApiToolResponse

`func NewGetApiToolResponse() *GetApiToolResponse`

NewGetApiToolResponse instantiates a new GetApiToolResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetApiToolResponseWithDefaults

`func NewGetApiToolResponseWithDefaults() *GetApiToolResponse`

NewGetApiToolResponseWithDefaults instantiates a new GetApiToolResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetApiToolResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetApiToolResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetApiToolResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetApiToolResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *GetApiToolResponse) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *GetApiToolResponse) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *GetApiToolResponse) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *GetApiToolResponse) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAssistantId

`func (o *GetApiToolResponse) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *GetApiToolResponse) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *GetApiToolResponse) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *GetApiToolResponse) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAssistant

`func (o *GetApiToolResponse) GetAssistant() CreateAssistantResponseResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *GetApiToolResponse) GetAssistantOk() (*CreateAssistantResponseResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *GetApiToolResponse) SetAssistant(v CreateAssistantResponseResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *GetApiToolResponse) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.

### GetName

`func (o *GetApiToolResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetApiToolResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetApiToolResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetApiToolResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *GetApiToolResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *GetApiToolResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *GetApiToolResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *GetApiToolResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *GetApiToolResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetApiToolResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetApiToolResponse) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetApiToolResponse) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetIcon

`func (o *GetApiToolResponse) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *GetApiToolResponse) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *GetApiToolResponse) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *GetApiToolResponse) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### SetIconNil

`func (o *GetApiToolResponse) SetIconNil(b bool)`

 SetIconNil sets the value for Icon to be an explicit nil

### UnsetIcon
`func (o *GetApiToolResponse) UnsetIcon()`

UnsetIcon ensures that no value is present for Icon, not even an explicit nil
### GetApiSpec

`func (o *GetApiToolResponse) GetApiSpec() CreateApiToolRequestApiToolApiSpec`

GetApiSpec returns the ApiSpec field if non-nil, zero value otherwise.

### GetApiSpecOk

`func (o *GetApiToolResponse) GetApiSpecOk() (*CreateApiToolRequestApiToolApiSpec, bool)`

GetApiSpecOk returns a tuple with the ApiSpec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiSpec

`func (o *GetApiToolResponse) SetApiSpec(v CreateApiToolRequestApiToolApiSpec)`

SetApiSpec sets ApiSpec field to given value.

### HasApiSpec

`func (o *GetApiToolResponse) HasApiSpec() bool`

HasApiSpec returns a boolean if a field has been set.

### GetEnabled

`func (o *GetApiToolResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *GetApiToolResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *GetApiToolResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *GetApiToolResponse) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetApiToolResponse) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetApiToolResponse) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetApiToolResponse) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetApiToolResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetApiToolResponse) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetApiToolResponse) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetApiToolResponse) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetApiToolResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


