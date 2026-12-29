# GetPostResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Group** | Pointer to **string** |  | [optional] 
**Posts** | Pointer to [**[]GetPostResponsePostsInner**](GetPostResponsePostsInner.md) |  | [optional] 
**IntegrationPicture** | Pointer to **string** |  | [optional] 
**Integration** | Pointer to **string** |  | [optional] 
**Settings** | Pointer to [**GetPostResponseSettings**](GetPostResponseSettings.md) |  | [optional] 

## Methods

### NewGetPostResponse

`func NewGetPostResponse() *GetPostResponse`

NewGetPostResponse instantiates a new GetPostResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetPostResponseWithDefaults

`func NewGetPostResponseWithDefaults() *GetPostResponse`

NewGetPostResponseWithDefaults instantiates a new GetPostResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetGroup

`func (o *GetPostResponse) GetGroup() string`

GetGroup returns the Group field if non-nil, zero value otherwise.

### GetGroupOk

`func (o *GetPostResponse) GetGroupOk() (*string, bool)`

GetGroupOk returns a tuple with the Group field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroup

`func (o *GetPostResponse) SetGroup(v string)`

SetGroup sets Group field to given value.

### HasGroup

`func (o *GetPostResponse) HasGroup() bool`

HasGroup returns a boolean if a field has been set.

### GetPosts

`func (o *GetPostResponse) GetPosts() []GetPostResponsePostsInner`

GetPosts returns the Posts field if non-nil, zero value otherwise.

### GetPostsOk

`func (o *GetPostResponse) GetPostsOk() (*[]GetPostResponsePostsInner, bool)`

GetPostsOk returns a tuple with the Posts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosts

`func (o *GetPostResponse) SetPosts(v []GetPostResponsePostsInner)`

SetPosts sets Posts field to given value.

### HasPosts

`func (o *GetPostResponse) HasPosts() bool`

HasPosts returns a boolean if a field has been set.

### GetIntegrationPicture

`func (o *GetPostResponse) GetIntegrationPicture() string`

GetIntegrationPicture returns the IntegrationPicture field if non-nil, zero value otherwise.

### GetIntegrationPictureOk

`func (o *GetPostResponse) GetIntegrationPictureOk() (*string, bool)`

GetIntegrationPictureOk returns a tuple with the IntegrationPicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationPicture

`func (o *GetPostResponse) SetIntegrationPicture(v string)`

SetIntegrationPicture sets IntegrationPicture field to given value.

### HasIntegrationPicture

`func (o *GetPostResponse) HasIntegrationPicture() bool`

HasIntegrationPicture returns a boolean if a field has been set.

### GetIntegration

`func (o *GetPostResponse) GetIntegration() string`

GetIntegration returns the Integration field if non-nil, zero value otherwise.

### GetIntegrationOk

`func (o *GetPostResponse) GetIntegrationOk() (*string, bool)`

GetIntegrationOk returns a tuple with the Integration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegration

`func (o *GetPostResponse) SetIntegration(v string)`

SetIntegration sets Integration field to given value.

### HasIntegration

`func (o *GetPostResponse) HasIntegration() bool`

HasIntegration returns a boolean if a field has been set.

### GetSettings

`func (o *GetPostResponse) GetSettings() GetPostResponseSettings`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *GetPostResponse) GetSettingsOk() (*GetPostResponseSettings, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *GetPostResponse) SetSettings(v GetPostResponseSettings)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *GetPostResponse) HasSettings() bool`

HasSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


