# ListPostsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Posts** | Pointer to [**[]ListPostsResponsePostsInner**](ListPostsResponsePostsInner.md) |  | [optional] 

## Methods

### NewListPostsResponse

`func NewListPostsResponse() *ListPostsResponse`

NewListPostsResponse instantiates a new ListPostsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPostsResponseWithDefaults

`func NewListPostsResponseWithDefaults() *ListPostsResponse`

NewListPostsResponseWithDefaults instantiates a new ListPostsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPosts

`func (o *ListPostsResponse) GetPosts() []ListPostsResponsePostsInner`

GetPosts returns the Posts field if non-nil, zero value otherwise.

### GetPostsOk

`func (o *ListPostsResponse) GetPostsOk() (*[]ListPostsResponsePostsInner, bool)`

GetPostsOk returns a tuple with the Posts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosts

`func (o *ListPostsResponse) SetPosts(v []ListPostsResponsePostsInner)`

SetPosts sets Posts field to given value.

### HasPosts

`func (o *ListPostsResponse) HasPosts() bool`

HasPosts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


