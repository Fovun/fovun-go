# CreateCategoryResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**Locale** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Position** | Pointer to **NullableString** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Icon** | Pointer to **string** |  | [optional] 
**IconColor** | Pointer to **string** |  | [optional] 
**Meta** | Pointer to [**CreateCategoryResponsePayloadMeta**](CreateCategoryResponsePayloadMeta.md) |  | [optional] 

## Methods

### NewCreateCategoryResponsePayload

`func NewCreateCategoryResponsePayload() *CreateCategoryResponsePayload`

NewCreateCategoryResponsePayload instantiates a new CreateCategoryResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCategoryResponsePayloadWithDefaults

`func NewCreateCategoryResponsePayloadWithDefaults() *CreateCategoryResponsePayload`

NewCreateCategoryResponsePayloadWithDefaults instantiates a new CreateCategoryResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateCategoryResponsePayload) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateCategoryResponsePayload) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateCategoryResponsePayload) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateCategoryResponsePayload) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *CreateCategoryResponsePayload) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateCategoryResponsePayload) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateCategoryResponsePayload) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateCategoryResponsePayload) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSlug

`func (o *CreateCategoryResponsePayload) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *CreateCategoryResponsePayload) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *CreateCategoryResponsePayload) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *CreateCategoryResponsePayload) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetLocale

`func (o *CreateCategoryResponsePayload) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *CreateCategoryResponsePayload) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *CreateCategoryResponsePayload) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *CreateCategoryResponsePayload) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetDescription

`func (o *CreateCategoryResponsePayload) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateCategoryResponsePayload) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateCategoryResponsePayload) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateCategoryResponsePayload) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPosition

`func (o *CreateCategoryResponsePayload) GetPosition() string`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *CreateCategoryResponsePayload) GetPositionOk() (*string, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *CreateCategoryResponsePayload) SetPosition(v string)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *CreateCategoryResponsePayload) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *CreateCategoryResponsePayload) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *CreateCategoryResponsePayload) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetAccountId

`func (o *CreateCategoryResponsePayload) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateCategoryResponsePayload) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateCategoryResponsePayload) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateCategoryResponsePayload) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetIcon

`func (o *CreateCategoryResponsePayload) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *CreateCategoryResponsePayload) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *CreateCategoryResponsePayload) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *CreateCategoryResponsePayload) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### GetIconColor

`func (o *CreateCategoryResponsePayload) GetIconColor() string`

GetIconColor returns the IconColor field if non-nil, zero value otherwise.

### GetIconColorOk

`func (o *CreateCategoryResponsePayload) GetIconColorOk() (*string, bool)`

GetIconColorOk returns a tuple with the IconColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconColor

`func (o *CreateCategoryResponsePayload) SetIconColor(v string)`

SetIconColor sets IconColor field to given value.

### HasIconColor

`func (o *CreateCategoryResponsePayload) HasIconColor() bool`

HasIconColor returns a boolean if a field has been set.

### GetMeta

`func (o *CreateCategoryResponsePayload) GetMeta() CreateCategoryResponsePayloadMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *CreateCategoryResponsePayload) GetMetaOk() (*CreateCategoryResponsePayloadMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *CreateCategoryResponsePayload) SetMeta(v CreateCategoryResponsePayloadMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *CreateCategoryResponsePayload) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


