# ListArticlesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]CreateArticleResponsePayload**](CreateArticleResponsePayload.md) |  | [optional] 
**Meta** | Pointer to [**ListArticlesResponseMeta**](ListArticlesResponseMeta.md) |  | [optional] 

## Methods

### NewListArticlesResponse

`func NewListArticlesResponse() *ListArticlesResponse`

NewListArticlesResponse instantiates a new ListArticlesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListArticlesResponseWithDefaults

`func NewListArticlesResponseWithDefaults() *ListArticlesResponse`

NewListArticlesResponseWithDefaults instantiates a new ListArticlesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListArticlesResponse) GetPayload() []CreateArticleResponsePayload`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListArticlesResponse) GetPayloadOk() (*[]CreateArticleResponsePayload, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListArticlesResponse) SetPayload(v []CreateArticleResponsePayload)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListArticlesResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListArticlesResponse) GetMeta() ListArticlesResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListArticlesResponse) GetMetaOk() (*ListArticlesResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListArticlesResponse) SetMeta(v ListArticlesResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListArticlesResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


