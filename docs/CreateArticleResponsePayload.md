# CreateArticleResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**ArticleType** | Pointer to **string** |  | [optional] 
**DraftTitle** | Pointer to **NullableString** |  | [optional] 
**DraftContent** | Pointer to **NullableString** |  | [optional] 
**Position** | Pointer to **int32** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 
**Meta** | Pointer to **map[string]interface{}** |  | [optional] 
**Locale** | Pointer to **string** |  | [optional] 
**AssociatedArticleId** | Pointer to **NullableString** |  | [optional] 
**RootArticle** | Pointer to **NullableString** |  | [optional] 
**Category** | Pointer to [**CreateArticleResponsePayloadCategory**](CreateArticleResponsePayloadCategory.md) |  | [optional] 
**Views** | Pointer to **NullableString** |  | [optional] 
**Author** | Pointer to [**CreateArticleResponsePayloadAuthor**](CreateArticleResponsePayloadAuthor.md) |  | [optional] 

## Methods

### NewCreateArticleResponsePayload

`func NewCreateArticleResponsePayload() *CreateArticleResponsePayload`

NewCreateArticleResponsePayload instantiates a new CreateArticleResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateArticleResponsePayloadWithDefaults

`func NewCreateArticleResponsePayloadWithDefaults() *CreateArticleResponsePayload`

NewCreateArticleResponsePayloadWithDefaults instantiates a new CreateArticleResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateArticleResponsePayload) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateArticleResponsePayload) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateArticleResponsePayload) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateArticleResponsePayload) HasId() bool`

HasId returns a boolean if a field has been set.

### GetSlug

`func (o *CreateArticleResponsePayload) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *CreateArticleResponsePayload) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *CreateArticleResponsePayload) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *CreateArticleResponsePayload) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetTitle

`func (o *CreateArticleResponsePayload) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *CreateArticleResponsePayload) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *CreateArticleResponsePayload) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *CreateArticleResponsePayload) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetContent

`func (o *CreateArticleResponsePayload) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *CreateArticleResponsePayload) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *CreateArticleResponsePayload) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *CreateArticleResponsePayload) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetDescription

`func (o *CreateArticleResponsePayload) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateArticleResponsePayload) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateArticleResponsePayload) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateArticleResponsePayload) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *CreateArticleResponsePayload) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CreateArticleResponsePayload) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CreateArticleResponsePayload) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *CreateArticleResponsePayload) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetArticleType

`func (o *CreateArticleResponsePayload) GetArticleType() string`

GetArticleType returns the ArticleType field if non-nil, zero value otherwise.

### GetArticleTypeOk

`func (o *CreateArticleResponsePayload) GetArticleTypeOk() (*string, bool)`

GetArticleTypeOk returns a tuple with the ArticleType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArticleType

`func (o *CreateArticleResponsePayload) SetArticleType(v string)`

SetArticleType sets ArticleType field to given value.

### HasArticleType

`func (o *CreateArticleResponsePayload) HasArticleType() bool`

HasArticleType returns a boolean if a field has been set.

### GetDraftTitle

`func (o *CreateArticleResponsePayload) GetDraftTitle() string`

GetDraftTitle returns the DraftTitle field if non-nil, zero value otherwise.

### GetDraftTitleOk

`func (o *CreateArticleResponsePayload) GetDraftTitleOk() (*string, bool)`

GetDraftTitleOk returns a tuple with the DraftTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftTitle

`func (o *CreateArticleResponsePayload) SetDraftTitle(v string)`

SetDraftTitle sets DraftTitle field to given value.

### HasDraftTitle

`func (o *CreateArticleResponsePayload) HasDraftTitle() bool`

HasDraftTitle returns a boolean if a field has been set.

### SetDraftTitleNil

`func (o *CreateArticleResponsePayload) SetDraftTitleNil(b bool)`

 SetDraftTitleNil sets the value for DraftTitle to be an explicit nil

### UnsetDraftTitle
`func (o *CreateArticleResponsePayload) UnsetDraftTitle()`

UnsetDraftTitle ensures that no value is present for DraftTitle, not even an explicit nil
### GetDraftContent

`func (o *CreateArticleResponsePayload) GetDraftContent() string`

GetDraftContent returns the DraftContent field if non-nil, zero value otherwise.

### GetDraftContentOk

`func (o *CreateArticleResponsePayload) GetDraftContentOk() (*string, bool)`

GetDraftContentOk returns a tuple with the DraftContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDraftContent

`func (o *CreateArticleResponsePayload) SetDraftContent(v string)`

SetDraftContent sets DraftContent field to given value.

### HasDraftContent

`func (o *CreateArticleResponsePayload) HasDraftContent() bool`

HasDraftContent returns a boolean if a field has been set.

### SetDraftContentNil

`func (o *CreateArticleResponsePayload) SetDraftContentNil(b bool)`

 SetDraftContentNil sets the value for DraftContent to be an explicit nil

### UnsetDraftContent
`func (o *CreateArticleResponsePayload) UnsetDraftContent()`

UnsetDraftContent ensures that no value is present for DraftContent, not even an explicit nil
### GetPosition

`func (o *CreateArticleResponsePayload) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *CreateArticleResponsePayload) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *CreateArticleResponsePayload) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *CreateArticleResponsePayload) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### GetAccountId

`func (o *CreateArticleResponsePayload) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreateArticleResponsePayload) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreateArticleResponsePayload) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreateArticleResponsePayload) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *CreateArticleResponsePayload) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreateArticleResponsePayload) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreateArticleResponsePayload) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreateArticleResponsePayload) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetMeta

`func (o *CreateArticleResponsePayload) GetMeta() map[string]interface{}`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *CreateArticleResponsePayload) GetMetaOk() (*map[string]interface{}, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *CreateArticleResponsePayload) SetMeta(v map[string]interface{})`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *CreateArticleResponsePayload) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetLocale

`func (o *CreateArticleResponsePayload) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *CreateArticleResponsePayload) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *CreateArticleResponsePayload) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *CreateArticleResponsePayload) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetAssociatedArticleId

`func (o *CreateArticleResponsePayload) GetAssociatedArticleId() string`

GetAssociatedArticleId returns the AssociatedArticleId field if non-nil, zero value otherwise.

### GetAssociatedArticleIdOk

`func (o *CreateArticleResponsePayload) GetAssociatedArticleIdOk() (*string, bool)`

GetAssociatedArticleIdOk returns a tuple with the AssociatedArticleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssociatedArticleId

`func (o *CreateArticleResponsePayload) SetAssociatedArticleId(v string)`

SetAssociatedArticleId sets AssociatedArticleId field to given value.

### HasAssociatedArticleId

`func (o *CreateArticleResponsePayload) HasAssociatedArticleId() bool`

HasAssociatedArticleId returns a boolean if a field has been set.

### SetAssociatedArticleIdNil

`func (o *CreateArticleResponsePayload) SetAssociatedArticleIdNil(b bool)`

 SetAssociatedArticleIdNil sets the value for AssociatedArticleId to be an explicit nil

### UnsetAssociatedArticleId
`func (o *CreateArticleResponsePayload) UnsetAssociatedArticleId()`

UnsetAssociatedArticleId ensures that no value is present for AssociatedArticleId, not even an explicit nil
### GetRootArticle

`func (o *CreateArticleResponsePayload) GetRootArticle() string`

GetRootArticle returns the RootArticle field if non-nil, zero value otherwise.

### GetRootArticleOk

`func (o *CreateArticleResponsePayload) GetRootArticleOk() (*string, bool)`

GetRootArticleOk returns a tuple with the RootArticle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootArticle

`func (o *CreateArticleResponsePayload) SetRootArticle(v string)`

SetRootArticle sets RootArticle field to given value.

### HasRootArticle

`func (o *CreateArticleResponsePayload) HasRootArticle() bool`

HasRootArticle returns a boolean if a field has been set.

### SetRootArticleNil

`func (o *CreateArticleResponsePayload) SetRootArticleNil(b bool)`

 SetRootArticleNil sets the value for RootArticle to be an explicit nil

### UnsetRootArticle
`func (o *CreateArticleResponsePayload) UnsetRootArticle()`

UnsetRootArticle ensures that no value is present for RootArticle, not even an explicit nil
### GetCategory

`func (o *CreateArticleResponsePayload) GetCategory() CreateArticleResponsePayloadCategory`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *CreateArticleResponsePayload) GetCategoryOk() (*CreateArticleResponsePayloadCategory, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *CreateArticleResponsePayload) SetCategory(v CreateArticleResponsePayloadCategory)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *CreateArticleResponsePayload) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### GetViews

`func (o *CreateArticleResponsePayload) GetViews() string`

GetViews returns the Views field if non-nil, zero value otherwise.

### GetViewsOk

`func (o *CreateArticleResponsePayload) GetViewsOk() (*string, bool)`

GetViewsOk returns a tuple with the Views field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetViews

`func (o *CreateArticleResponsePayload) SetViews(v string)`

SetViews sets Views field to given value.

### HasViews

`func (o *CreateArticleResponsePayload) HasViews() bool`

HasViews returns a boolean if a field has been set.

### SetViewsNil

`func (o *CreateArticleResponsePayload) SetViewsNil(b bool)`

 SetViewsNil sets the value for Views to be an explicit nil

### UnsetViews
`func (o *CreateArticleResponsePayload) UnsetViews()`

UnsetViews ensures that no value is present for Views, not even an explicit nil
### GetAuthor

`func (o *CreateArticleResponsePayload) GetAuthor() CreateArticleResponsePayloadAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *CreateArticleResponsePayload) GetAuthorOk() (*CreateArticleResponsePayloadAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *CreateArticleResponsePayload) SetAuthor(v CreateArticleResponsePayloadAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *CreateArticleResponsePayload) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


