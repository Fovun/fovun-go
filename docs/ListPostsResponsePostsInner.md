# ListPostsResponsePostsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**Image** | Pointer to **string** |  | [optional] 
**PublishDate** | Pointer to **string** |  | [optional] 
**ReleaseURL** | Pointer to **string** |  | [optional] 
**SubmittedForOrganizationId** | Pointer to **NullableString** |  | [optional] 
**SubmittedForOrderId** | Pointer to **NullableString** |  | [optional] 
**State** | Pointer to **string** |  | [optional] 
**Error** | Pointer to **NullableString** |  | [optional] 
**IntervalInDays** | Pointer to **NullableString** |  | [optional] 
**Group** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]interface{}** |  | [optional] 
**CreatedBy** | Pointer to [**ListPostsResponsePostsInnerCreatedBy**](ListPostsResponsePostsInnerCreatedBy.md) |  | [optional] 
**CreatedViaApp** | Pointer to **NullableString** |  | [optional] 
**Integration** | Pointer to [**ListPostsResponsePostsInnerIntegration**](ListPostsResponsePostsInnerIntegration.md) |  | [optional] 

## Methods

### NewListPostsResponsePostsInner

`func NewListPostsResponsePostsInner() *ListPostsResponsePostsInner`

NewListPostsResponsePostsInner instantiates a new ListPostsResponsePostsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPostsResponsePostsInnerWithDefaults

`func NewListPostsResponsePostsInnerWithDefaults() *ListPostsResponsePostsInner`

NewListPostsResponsePostsInnerWithDefaults instantiates a new ListPostsResponsePostsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListPostsResponsePostsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListPostsResponsePostsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListPostsResponsePostsInner) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ListPostsResponsePostsInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetContent

`func (o *ListPostsResponsePostsInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListPostsResponsePostsInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListPostsResponsePostsInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListPostsResponsePostsInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetImage

`func (o *ListPostsResponsePostsInner) GetImage() string`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *ListPostsResponsePostsInner) GetImageOk() (*string, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *ListPostsResponsePostsInner) SetImage(v string)`

SetImage sets Image field to given value.

### HasImage

`func (o *ListPostsResponsePostsInner) HasImage() bool`

HasImage returns a boolean if a field has been set.

### GetPublishDate

`func (o *ListPostsResponsePostsInner) GetPublishDate() string`

GetPublishDate returns the PublishDate field if non-nil, zero value otherwise.

### GetPublishDateOk

`func (o *ListPostsResponsePostsInner) GetPublishDateOk() (*string, bool)`

GetPublishDateOk returns a tuple with the PublishDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishDate

`func (o *ListPostsResponsePostsInner) SetPublishDate(v string)`

SetPublishDate sets PublishDate field to given value.

### HasPublishDate

`func (o *ListPostsResponsePostsInner) HasPublishDate() bool`

HasPublishDate returns a boolean if a field has been set.

### GetReleaseURL

`func (o *ListPostsResponsePostsInner) GetReleaseURL() string`

GetReleaseURL returns the ReleaseURL field if non-nil, zero value otherwise.

### GetReleaseURLOk

`func (o *ListPostsResponsePostsInner) GetReleaseURLOk() (*string, bool)`

GetReleaseURLOk returns a tuple with the ReleaseURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReleaseURL

`func (o *ListPostsResponsePostsInner) SetReleaseURL(v string)`

SetReleaseURL sets ReleaseURL field to given value.

### HasReleaseURL

`func (o *ListPostsResponsePostsInner) HasReleaseURL() bool`

HasReleaseURL returns a boolean if a field has been set.

### GetSubmittedForOrganizationId

`func (o *ListPostsResponsePostsInner) GetSubmittedForOrganizationId() string`

GetSubmittedForOrganizationId returns the SubmittedForOrganizationId field if non-nil, zero value otherwise.

### GetSubmittedForOrganizationIdOk

`func (o *ListPostsResponsePostsInner) GetSubmittedForOrganizationIdOk() (*string, bool)`

GetSubmittedForOrganizationIdOk returns a tuple with the SubmittedForOrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmittedForOrganizationId

`func (o *ListPostsResponsePostsInner) SetSubmittedForOrganizationId(v string)`

SetSubmittedForOrganizationId sets SubmittedForOrganizationId field to given value.

### HasSubmittedForOrganizationId

`func (o *ListPostsResponsePostsInner) HasSubmittedForOrganizationId() bool`

HasSubmittedForOrganizationId returns a boolean if a field has been set.

### SetSubmittedForOrganizationIdNil

`func (o *ListPostsResponsePostsInner) SetSubmittedForOrganizationIdNil(b bool)`

 SetSubmittedForOrganizationIdNil sets the value for SubmittedForOrganizationId to be an explicit nil

### UnsetSubmittedForOrganizationId
`func (o *ListPostsResponsePostsInner) UnsetSubmittedForOrganizationId()`

UnsetSubmittedForOrganizationId ensures that no value is present for SubmittedForOrganizationId, not even an explicit nil
### GetSubmittedForOrderId

`func (o *ListPostsResponsePostsInner) GetSubmittedForOrderId() string`

GetSubmittedForOrderId returns the SubmittedForOrderId field if non-nil, zero value otherwise.

### GetSubmittedForOrderIdOk

`func (o *ListPostsResponsePostsInner) GetSubmittedForOrderIdOk() (*string, bool)`

GetSubmittedForOrderIdOk returns a tuple with the SubmittedForOrderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmittedForOrderId

`func (o *ListPostsResponsePostsInner) SetSubmittedForOrderId(v string)`

SetSubmittedForOrderId sets SubmittedForOrderId field to given value.

### HasSubmittedForOrderId

`func (o *ListPostsResponsePostsInner) HasSubmittedForOrderId() bool`

HasSubmittedForOrderId returns a boolean if a field has been set.

### SetSubmittedForOrderIdNil

`func (o *ListPostsResponsePostsInner) SetSubmittedForOrderIdNil(b bool)`

 SetSubmittedForOrderIdNil sets the value for SubmittedForOrderId to be an explicit nil

### UnsetSubmittedForOrderId
`func (o *ListPostsResponsePostsInner) UnsetSubmittedForOrderId()`

UnsetSubmittedForOrderId ensures that no value is present for SubmittedForOrderId, not even an explicit nil
### GetState

`func (o *ListPostsResponsePostsInner) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ListPostsResponsePostsInner) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ListPostsResponsePostsInner) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *ListPostsResponsePostsInner) HasState() bool`

HasState returns a boolean if a field has been set.

### GetError

`func (o *ListPostsResponsePostsInner) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ListPostsResponsePostsInner) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ListPostsResponsePostsInner) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ListPostsResponsePostsInner) HasError() bool`

HasError returns a boolean if a field has been set.

### SetErrorNil

`func (o *ListPostsResponsePostsInner) SetErrorNil(b bool)`

 SetErrorNil sets the value for Error to be an explicit nil

### UnsetError
`func (o *ListPostsResponsePostsInner) UnsetError()`

UnsetError ensures that no value is present for Error, not even an explicit nil
### GetIntervalInDays

`func (o *ListPostsResponsePostsInner) GetIntervalInDays() string`

GetIntervalInDays returns the IntervalInDays field if non-nil, zero value otherwise.

### GetIntervalInDaysOk

`func (o *ListPostsResponsePostsInner) GetIntervalInDaysOk() (*string, bool)`

GetIntervalInDaysOk returns a tuple with the IntervalInDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntervalInDays

`func (o *ListPostsResponsePostsInner) SetIntervalInDays(v string)`

SetIntervalInDays sets IntervalInDays field to given value.

### HasIntervalInDays

`func (o *ListPostsResponsePostsInner) HasIntervalInDays() bool`

HasIntervalInDays returns a boolean if a field has been set.

### SetIntervalInDaysNil

`func (o *ListPostsResponsePostsInner) SetIntervalInDaysNil(b bool)`

 SetIntervalInDaysNil sets the value for IntervalInDays to be an explicit nil

### UnsetIntervalInDays
`func (o *ListPostsResponsePostsInner) UnsetIntervalInDays()`

UnsetIntervalInDays ensures that no value is present for IntervalInDays, not even an explicit nil
### GetGroup

`func (o *ListPostsResponsePostsInner) GetGroup() string`

GetGroup returns the Group field if non-nil, zero value otherwise.

### GetGroupOk

`func (o *ListPostsResponsePostsInner) GetGroupOk() (*string, bool)`

GetGroupOk returns a tuple with the Group field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroup

`func (o *ListPostsResponsePostsInner) SetGroup(v string)`

SetGroup sets Group field to given value.

### HasGroup

`func (o *ListPostsResponsePostsInner) HasGroup() bool`

HasGroup returns a boolean if a field has been set.

### GetTags

`func (o *ListPostsResponsePostsInner) GetTags() []interface{}`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ListPostsResponsePostsInner) GetTagsOk() (*[]interface{}, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ListPostsResponsePostsInner) SetTags(v []interface{})`

SetTags sets Tags field to given value.

### HasTags

`func (o *ListPostsResponsePostsInner) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCreatedBy

`func (o *ListPostsResponsePostsInner) GetCreatedBy() ListPostsResponsePostsInnerCreatedBy`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *ListPostsResponsePostsInner) GetCreatedByOk() (*ListPostsResponsePostsInnerCreatedBy, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *ListPostsResponsePostsInner) SetCreatedBy(v ListPostsResponsePostsInnerCreatedBy)`

SetCreatedBy sets CreatedBy field to given value.

### HasCreatedBy

`func (o *ListPostsResponsePostsInner) HasCreatedBy() bool`

HasCreatedBy returns a boolean if a field has been set.

### GetCreatedViaApp

`func (o *ListPostsResponsePostsInner) GetCreatedViaApp() string`

GetCreatedViaApp returns the CreatedViaApp field if non-nil, zero value otherwise.

### GetCreatedViaAppOk

`func (o *ListPostsResponsePostsInner) GetCreatedViaAppOk() (*string, bool)`

GetCreatedViaAppOk returns a tuple with the CreatedViaApp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedViaApp

`func (o *ListPostsResponsePostsInner) SetCreatedViaApp(v string)`

SetCreatedViaApp sets CreatedViaApp field to given value.

### HasCreatedViaApp

`func (o *ListPostsResponsePostsInner) HasCreatedViaApp() bool`

HasCreatedViaApp returns a boolean if a field has been set.

### SetCreatedViaAppNil

`func (o *ListPostsResponsePostsInner) SetCreatedViaAppNil(b bool)`

 SetCreatedViaAppNil sets the value for CreatedViaApp to be an explicit nil

### UnsetCreatedViaApp
`func (o *ListPostsResponsePostsInner) UnsetCreatedViaApp()`

UnsetCreatedViaApp ensures that no value is present for CreatedViaApp, not even an explicit nil
### GetIntegration

`func (o *ListPostsResponsePostsInner) GetIntegration() ListPostsResponsePostsInnerIntegration`

GetIntegration returns the Integration field if non-nil, zero value otherwise.

### GetIntegrationOk

`func (o *ListPostsResponsePostsInner) GetIntegrationOk() (*ListPostsResponsePostsInnerIntegration, bool)`

GetIntegrationOk returns a tuple with the Integration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegration

`func (o *ListPostsResponsePostsInner) SetIntegration(v ListPostsResponsePostsInnerIntegration)`

SetIntegration sets Integration field to given value.

### HasIntegration

`func (o *ListPostsResponsePostsInner) HasIntegration() bool`

HasIntegration returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


