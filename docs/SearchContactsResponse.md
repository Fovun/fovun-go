# SearchContactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**ListContactsResponseMeta**](ListContactsResponseMeta.md) |  | [optional] 
**Payload** | Pointer to [**[]CreateContactResponsePayloadContact**](CreateContactResponsePayloadContact.md) |  | [optional] 

## Methods

### NewSearchContactsResponse

`func NewSearchContactsResponse() *SearchContactsResponse`

NewSearchContactsResponse instantiates a new SearchContactsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchContactsResponseWithDefaults

`func NewSearchContactsResponseWithDefaults() *SearchContactsResponse`

NewSearchContactsResponseWithDefaults instantiates a new SearchContactsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *SearchContactsResponse) GetMeta() ListContactsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *SearchContactsResponse) GetMetaOk() (*ListContactsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *SearchContactsResponse) SetMeta(v ListContactsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *SearchContactsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetPayload

`func (o *SearchContactsResponse) GetPayload() []CreateContactResponsePayloadContact`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *SearchContactsResponse) GetPayloadOk() (*[]CreateContactResponsePayloadContact, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *SearchContactsResponse) SetPayload(v []CreateContactResponsePayloadContact)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *SearchContactsResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


