# ListApiToolsResponsePayloadInner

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

### NewListApiToolsResponsePayloadInner

`func NewListApiToolsResponsePayloadInner() *ListApiToolsResponsePayloadInner`

NewListApiToolsResponsePayloadInner instantiates a new ListApiToolsResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListApiToolsResponsePayloadInnerWithDefaults

`func NewListApiToolsResponsePayloadInnerWithDefaults() *ListApiToolsResponsePayloadInner`

NewListApiToolsResponsePayloadInnerWithDefaults instantiates a new ListApiToolsResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListApiToolsResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListApiToolsResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListApiToolsResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListApiToolsResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAccountId

`func (o *ListApiToolsResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListApiToolsResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListApiToolsResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListApiToolsResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAssistantId

`func (o *ListApiToolsResponsePayloadInner) GetAssistantId() int32`

GetAssistantId returns the AssistantId field if non-nil, zero value otherwise.

### GetAssistantIdOk

`func (o *ListApiToolsResponsePayloadInner) GetAssistantIdOk() (*int32, bool)`

GetAssistantIdOk returns a tuple with the AssistantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistantId

`func (o *ListApiToolsResponsePayloadInner) SetAssistantId(v int32)`

SetAssistantId sets AssistantId field to given value.

### HasAssistantId

`func (o *ListApiToolsResponsePayloadInner) HasAssistantId() bool`

HasAssistantId returns a boolean if a field has been set.

### GetAssistant

`func (o *ListApiToolsResponsePayloadInner) GetAssistant() CreateAssistantResponseResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *ListApiToolsResponsePayloadInner) GetAssistantOk() (*CreateAssistantResponseResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *ListApiToolsResponsePayloadInner) SetAssistant(v CreateAssistantResponseResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *ListApiToolsResponsePayloadInner) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.

### GetName

`func (o *ListApiToolsResponsePayloadInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListApiToolsResponsePayloadInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListApiToolsResponsePayloadInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListApiToolsResponsePayloadInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTitle

`func (o *ListApiToolsResponsePayloadInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ListApiToolsResponsePayloadInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ListApiToolsResponsePayloadInner) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ListApiToolsResponsePayloadInner) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *ListApiToolsResponsePayloadInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ListApiToolsResponsePayloadInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ListApiToolsResponsePayloadInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ListApiToolsResponsePayloadInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetIcon

`func (o *ListApiToolsResponsePayloadInner) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *ListApiToolsResponsePayloadInner) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *ListApiToolsResponsePayloadInner) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *ListApiToolsResponsePayloadInner) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### SetIconNil

`func (o *ListApiToolsResponsePayloadInner) SetIconNil(b bool)`

 SetIconNil sets the value for Icon to be an explicit nil

### UnsetIcon
`func (o *ListApiToolsResponsePayloadInner) UnsetIcon()`

UnsetIcon ensures that no value is present for Icon, not even an explicit nil
### GetApiSpec

`func (o *ListApiToolsResponsePayloadInner) GetApiSpec() CreateApiToolRequestApiToolApiSpec`

GetApiSpec returns the ApiSpec field if non-nil, zero value otherwise.

### GetApiSpecOk

`func (o *ListApiToolsResponsePayloadInner) GetApiSpecOk() (*CreateApiToolRequestApiToolApiSpec, bool)`

GetApiSpecOk returns a tuple with the ApiSpec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiSpec

`func (o *ListApiToolsResponsePayloadInner) SetApiSpec(v CreateApiToolRequestApiToolApiSpec)`

SetApiSpec sets ApiSpec field to given value.

### HasApiSpec

`func (o *ListApiToolsResponsePayloadInner) HasApiSpec() bool`

HasApiSpec returns a boolean if a field has been set.

### GetEnabled

`func (o *ListApiToolsResponsePayloadInner) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListApiToolsResponsePayloadInner) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListApiToolsResponsePayloadInner) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *ListApiToolsResponsePayloadInner) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListApiToolsResponsePayloadInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListApiToolsResponsePayloadInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListApiToolsResponsePayloadInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListApiToolsResponsePayloadInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ListApiToolsResponsePayloadInner) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListApiToolsResponsePayloadInner) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListApiToolsResponsePayloadInner) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListApiToolsResponsePayloadInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


