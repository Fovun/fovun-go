# CreatePostRequestPostsInnerValueInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Content** | **string** | The body of this part, as HTML. | 
**Id** | Pointer to **string** | Set only when amending an existing part. | [optional] 
**Image** | Pointer to [**[]CreatePostRequestPostsInnerValueInnerImageInner**](CreatePostRequestPostsInnerValueInnerImageInner.md) |  | [optional] 

## Methods

### NewCreatePostRequestPostsInnerValueInner

`func NewCreatePostRequestPostsInnerValueInner(content string, ) *CreatePostRequestPostsInnerValueInner`

NewCreatePostRequestPostsInnerValueInner instantiates a new CreatePostRequestPostsInnerValueInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPostsInnerValueInnerWithDefaults

`func NewCreatePostRequestPostsInnerValueInnerWithDefaults() *CreatePostRequestPostsInnerValueInner`

NewCreatePostRequestPostsInnerValueInnerWithDefaults instantiates a new CreatePostRequestPostsInnerValueInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContent

`func (o *CreatePostRequestPostsInnerValueInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *CreatePostRequestPostsInnerValueInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *CreatePostRequestPostsInnerValueInner) SetContent(v string)`

SetContent sets Content field to given value.


### GetId

`func (o *CreatePostRequestPostsInnerValueInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreatePostRequestPostsInnerValueInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreatePostRequestPostsInnerValueInner) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *CreatePostRequestPostsInnerValueInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetImage

`func (o *CreatePostRequestPostsInnerValueInner) GetImage() []CreatePostRequestPostsInnerValueInnerImageInner`

GetImage returns the Image field if non-nil, zero value otherwise.

### GetImageOk

`func (o *CreatePostRequestPostsInnerValueInner) GetImageOk() (*[]CreatePostRequestPostsInnerValueInnerImageInner, bool)`

GetImageOk returns a tuple with the Image field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImage

`func (o *CreatePostRequestPostsInnerValueInner) SetImage(v []CreatePostRequestPostsInnerValueInnerImageInner)`

SetImage sets Image field to given value.

### HasImage

`func (o *CreatePostRequestPostsInnerValueInner) HasImage() bool`

HasImage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


