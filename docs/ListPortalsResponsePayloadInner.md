# ListPortalsResponsePayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Color** | Pointer to **string** |  | [optional] 
**CustomDomain** | Pointer to **NullableString** |  | [optional] 
**HeaderText** | Pointer to **string** |  | [optional] 
**HomepageLink** | Pointer to **NullableString** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**PageTitle** | Pointer to **string** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**Archived** | Pointer to **bool** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Config** | Pointer to [**PortalConfig**](PortalConfig.md) |  | [optional] 
**Meta** | Pointer to [**PortalMeta**](PortalMeta.md) |  | [optional] 

## Methods

### NewListPortalsResponsePayloadInner

`func NewListPortalsResponsePayloadInner() *ListPortalsResponsePayloadInner`

NewListPortalsResponsePayloadInner instantiates a new ListPortalsResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPortalsResponsePayloadInnerWithDefaults

`func NewListPortalsResponsePayloadInnerWithDefaults() *ListPortalsResponsePayloadInner`

NewListPortalsResponsePayloadInnerWithDefaults instantiates a new ListPortalsResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListPortalsResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListPortalsResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListPortalsResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListPortalsResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetColor

`func (o *ListPortalsResponsePayloadInner) GetColor() string`

GetColor returns the Color field if non-nil, zero value otherwise.

### GetColorOk

`func (o *ListPortalsResponsePayloadInner) GetColorOk() (*string, bool)`

GetColorOk returns a tuple with the Color field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColor

`func (o *ListPortalsResponsePayloadInner) SetColor(v string)`

SetColor sets Color field to given value.

### HasColor

`func (o *ListPortalsResponsePayloadInner) HasColor() bool`

HasColor returns a boolean if a field has been set.

### GetCustomDomain

`func (o *ListPortalsResponsePayloadInner) GetCustomDomain() string`

GetCustomDomain returns the CustomDomain field if non-nil, zero value otherwise.

### GetCustomDomainOk

`func (o *ListPortalsResponsePayloadInner) GetCustomDomainOk() (*string, bool)`

GetCustomDomainOk returns a tuple with the CustomDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomDomain

`func (o *ListPortalsResponsePayloadInner) SetCustomDomain(v string)`

SetCustomDomain sets CustomDomain field to given value.

### HasCustomDomain

`func (o *ListPortalsResponsePayloadInner) HasCustomDomain() bool`

HasCustomDomain returns a boolean if a field has been set.

### SetCustomDomainNil

`func (o *ListPortalsResponsePayloadInner) SetCustomDomainNil(b bool)`

 SetCustomDomainNil sets the value for CustomDomain to be an explicit nil

### UnsetCustomDomain
`func (o *ListPortalsResponsePayloadInner) UnsetCustomDomain()`

UnsetCustomDomain ensures that no value is present for CustomDomain, not even an explicit nil
### GetHeaderText

`func (o *ListPortalsResponsePayloadInner) GetHeaderText() string`

GetHeaderText returns the HeaderText field if non-nil, zero value otherwise.

### GetHeaderTextOk

`func (o *ListPortalsResponsePayloadInner) GetHeaderTextOk() (*string, bool)`

GetHeaderTextOk returns a tuple with the HeaderText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaderText

`func (o *ListPortalsResponsePayloadInner) SetHeaderText(v string)`

SetHeaderText sets HeaderText field to given value.

### HasHeaderText

`func (o *ListPortalsResponsePayloadInner) HasHeaderText() bool`

HasHeaderText returns a boolean if a field has been set.

### GetHomepageLink

`func (o *ListPortalsResponsePayloadInner) GetHomepageLink() string`

GetHomepageLink returns the HomepageLink field if non-nil, zero value otherwise.

### GetHomepageLinkOk

`func (o *ListPortalsResponsePayloadInner) GetHomepageLinkOk() (*string, bool)`

GetHomepageLinkOk returns a tuple with the HomepageLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHomepageLink

`func (o *ListPortalsResponsePayloadInner) SetHomepageLink(v string)`

SetHomepageLink sets HomepageLink field to given value.

### HasHomepageLink

`func (o *ListPortalsResponsePayloadInner) HasHomepageLink() bool`

HasHomepageLink returns a boolean if a field has been set.

### SetHomepageLinkNil

`func (o *ListPortalsResponsePayloadInner) SetHomepageLinkNil(b bool)`

 SetHomepageLinkNil sets the value for HomepageLink to be an explicit nil

### UnsetHomepageLink
`func (o *ListPortalsResponsePayloadInner) UnsetHomepageLink()`

UnsetHomepageLink ensures that no value is present for HomepageLink, not even an explicit nil
### GetName

`func (o *ListPortalsResponsePayloadInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListPortalsResponsePayloadInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListPortalsResponsePayloadInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListPortalsResponsePayloadInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPageTitle

`func (o *ListPortalsResponsePayloadInner) GetPageTitle() string`

GetPageTitle returns the PageTitle field if non-nil, zero value otherwise.

### GetPageTitleOk

`func (o *ListPortalsResponsePayloadInner) GetPageTitleOk() (*string, bool)`

GetPageTitleOk returns a tuple with the PageTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageTitle

`func (o *ListPortalsResponsePayloadInner) SetPageTitle(v string)`

SetPageTitle sets PageTitle field to given value.

### HasPageTitle

`func (o *ListPortalsResponsePayloadInner) HasPageTitle() bool`

HasPageTitle returns a boolean if a field has been set.

### GetSlug

`func (o *ListPortalsResponsePayloadInner) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *ListPortalsResponsePayloadInner) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *ListPortalsResponsePayloadInner) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *ListPortalsResponsePayloadInner) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetArchived

`func (o *ListPortalsResponsePayloadInner) GetArchived() bool`

GetArchived returns the Archived field if non-nil, zero value otherwise.

### GetArchivedOk

`func (o *ListPortalsResponsePayloadInner) GetArchivedOk() (*bool, bool)`

GetArchivedOk returns a tuple with the Archived field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchived

`func (o *ListPortalsResponsePayloadInner) SetArchived(v bool)`

SetArchived sets Archived field to given value.

### HasArchived

`func (o *ListPortalsResponsePayloadInner) HasArchived() bool`

HasArchived returns a boolean if a field has been set.

### GetAccountId

`func (o *ListPortalsResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListPortalsResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListPortalsResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListPortalsResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetConfig

`func (o *ListPortalsResponsePayloadInner) GetConfig() PortalConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *ListPortalsResponsePayloadInner) GetConfigOk() (*PortalConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *ListPortalsResponsePayloadInner) SetConfig(v PortalConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *ListPortalsResponsePayloadInner) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetMeta

`func (o *ListPortalsResponsePayloadInner) GetMeta() PortalMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListPortalsResponsePayloadInner) GetMetaOk() (*PortalMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListPortalsResponsePayloadInner) SetMeta(v PortalMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListPortalsResponsePayloadInner) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


