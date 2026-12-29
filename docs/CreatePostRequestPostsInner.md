# CreatePostRequestPostsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Integration** | [**CreatePostRequestPostsInnerIntegration**](CreatePostRequestPostsInnerIntegration.md) |  | 
**Value** | [**[]CreatePostRequestPostsInnerValueInner**](CreatePostRequestPostsInnerValueInner.md) | One entry per part. Several entries make a thread. | 
**Group** | Pointer to **string** | Groups posts that publish together. | [optional] 
**Settings** | Pointer to **map[string]interface{}** | Per-provider options keyed by __type, such as a subreddit for Reddit or a title for YouTube. Send {} when none are needed. | [optional] 

## Methods

### NewCreatePostRequestPostsInner

`func NewCreatePostRequestPostsInner(integration CreatePostRequestPostsInnerIntegration, value []CreatePostRequestPostsInnerValueInner, ) *CreatePostRequestPostsInner`

NewCreatePostRequestPostsInner instantiates a new CreatePostRequestPostsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPostsInnerWithDefaults

`func NewCreatePostRequestPostsInnerWithDefaults() *CreatePostRequestPostsInner`

NewCreatePostRequestPostsInnerWithDefaults instantiates a new CreatePostRequestPostsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIntegration

`func (o *CreatePostRequestPostsInner) GetIntegration() CreatePostRequestPostsInnerIntegration`

GetIntegration returns the Integration field if non-nil, zero value otherwise.

### GetIntegrationOk

`func (o *CreatePostRequestPostsInner) GetIntegrationOk() (*CreatePostRequestPostsInnerIntegration, bool)`

GetIntegrationOk returns a tuple with the Integration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegration

`func (o *CreatePostRequestPostsInner) SetIntegration(v CreatePostRequestPostsInnerIntegration)`

SetIntegration sets Integration field to given value.


### GetValue

`func (o *CreatePostRequestPostsInner) GetValue() []CreatePostRequestPostsInnerValueInner`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *CreatePostRequestPostsInner) GetValueOk() (*[]CreatePostRequestPostsInnerValueInner, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *CreatePostRequestPostsInner) SetValue(v []CreatePostRequestPostsInnerValueInner)`

SetValue sets Value field to given value.


### GetGroup

`func (o *CreatePostRequestPostsInner) GetGroup() string`

GetGroup returns the Group field if non-nil, zero value otherwise.

### GetGroupOk

`func (o *CreatePostRequestPostsInner) GetGroupOk() (*string, bool)`

GetGroupOk returns a tuple with the Group field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroup

`func (o *CreatePostRequestPostsInner) SetGroup(v string)`

SetGroup sets Group field to given value.

### HasGroup

`func (o *CreatePostRequestPostsInner) HasGroup() bool`

HasGroup returns a boolean if a field has been set.

### GetSettings

`func (o *CreatePostRequestPostsInner) GetSettings() map[string]*interface{}`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *CreatePostRequestPostsInner) GetSettingsOk() (*map[string]*interface{}, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *CreatePostRequestPostsInner) SetSettings(v map[string]*interface{})`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *CreatePostRequestPostsInner) HasSettings() bool`

HasSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


