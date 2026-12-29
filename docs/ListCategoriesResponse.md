# ListCategoriesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]CreateCategoryResponsePayload**](CreateCategoryResponsePayload.md) |  | [optional] 
**Meta** | Pointer to [**ListCategoriesResponseMeta**](ListCategoriesResponseMeta.md) |  | [optional] 

## Methods

### NewListCategoriesResponse

`func NewListCategoriesResponse() *ListCategoriesResponse`

NewListCategoriesResponse instantiates a new ListCategoriesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListCategoriesResponseWithDefaults

`func NewListCategoriesResponseWithDefaults() *ListCategoriesResponse`

NewListCategoriesResponseWithDefaults instantiates a new ListCategoriesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListCategoriesResponse) GetPayload() []CreateCategoryResponsePayload`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListCategoriesResponse) GetPayloadOk() (*[]CreateCategoryResponsePayload, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListCategoriesResponse) SetPayload(v []CreateCategoryResponsePayload)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListCategoriesResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListCategoriesResponse) GetMeta() ListCategoriesResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListCategoriesResponse) GetMetaOk() (*ListCategoriesResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListCategoriesResponse) SetMeta(v ListCategoriesResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListCategoriesResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


