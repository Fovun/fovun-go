# CreatePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | draft stores it unscheduled, schedule queues it for date, now publishes immediately. | 
**Date** | **string** | When to publish, ISO 8601. Required even for a draft. | 
**ShortLink** | **bool** | Rewrite links in the content as short links. | 
**Tags** | [**[]CreatePostRequestTagsInner**](CreatePostRequestTagsInner.md) | Send an empty array when there are none. | 
**Order** | Pointer to **string** |  | [optional] 
**Inter** | Pointer to **float32** | Minutes between the parts of a thread. | [optional] 
**Posts** | Pointer to [**[]CreatePostRequestPostsInner**](CreatePostRequestPostsInner.md) | One entry per connected account. Required unless type is draft. | [optional] 

## Methods

### NewCreatePostRequest

`func NewCreatePostRequest(type_ string, date string, shortLink bool, tags []CreatePostRequestTagsInner, ) *CreatePostRequest`

NewCreatePostRequest instantiates a new CreatePostRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestWithDefaults

`func NewCreatePostRequestWithDefaults() *CreatePostRequest`

NewCreatePostRequestWithDefaults instantiates a new CreatePostRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreatePostRequest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreatePostRequest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreatePostRequest) SetType(v string)`

SetType sets Type field to given value.


### GetDate

`func (o *CreatePostRequest) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *CreatePostRequest) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *CreatePostRequest) SetDate(v string)`

SetDate sets Date field to given value.


### GetShortLink

`func (o *CreatePostRequest) GetShortLink() bool`

GetShortLink returns the ShortLink field if non-nil, zero value otherwise.

### GetShortLinkOk

`func (o *CreatePostRequest) GetShortLinkOk() (*bool, bool)`

GetShortLinkOk returns a tuple with the ShortLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShortLink

`func (o *CreatePostRequest) SetShortLink(v bool)`

SetShortLink sets ShortLink field to given value.


### GetTags

`func (o *CreatePostRequest) GetTags() []CreatePostRequestTagsInner`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreatePostRequest) GetTagsOk() (*[]CreatePostRequestTagsInner, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreatePostRequest) SetTags(v []CreatePostRequestTagsInner)`

SetTags sets Tags field to given value.


### GetOrder

`func (o *CreatePostRequest) GetOrder() string`

GetOrder returns the Order field if non-nil, zero value otherwise.

### GetOrderOk

`func (o *CreatePostRequest) GetOrderOk() (*string, bool)`

GetOrderOk returns a tuple with the Order field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrder

`func (o *CreatePostRequest) SetOrder(v string)`

SetOrder sets Order field to given value.

### HasOrder

`func (o *CreatePostRequest) HasOrder() bool`

HasOrder returns a boolean if a field has been set.

### GetInter

`func (o *CreatePostRequest) GetInter() float32`

GetInter returns the Inter field if non-nil, zero value otherwise.

### GetInterOk

`func (o *CreatePostRequest) GetInterOk() (*float32, bool)`

GetInterOk returns a tuple with the Inter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInter

`func (o *CreatePostRequest) SetInter(v float32)`

SetInter sets Inter field to given value.

### HasInter

`func (o *CreatePostRequest) HasInter() bool`

HasInter returns a boolean if a field has been set.

### GetPosts

`func (o *CreatePostRequest) GetPosts() []CreatePostRequestPostsInner`

GetPosts returns the Posts field if non-nil, zero value otherwise.

### GetPostsOk

`func (o *CreatePostRequest) GetPostsOk() (*[]CreatePostRequestPostsInner, bool)`

GetPostsOk returns a tuple with the Posts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosts

`func (o *CreatePostRequest) SetPosts(v []CreatePostRequestPostsInner)`

SetPosts sets Posts field to given value.

### HasPosts

`func (o *CreatePostRequest) HasPosts() bool`

HasPosts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


