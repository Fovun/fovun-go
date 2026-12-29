# ListContactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**ListContactsResponseMeta**](ListContactsResponseMeta.md) |  | [optional] 
**Payload** | Pointer to [**[]CreateContactResponsePayloadContact**](CreateContactResponsePayloadContact.md) |  | [optional] 

## Methods

### NewListContactsResponse

`func NewListContactsResponse() *ListContactsResponse`

NewListContactsResponse instantiates a new ListContactsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListContactsResponseWithDefaults

`func NewListContactsResponseWithDefaults() *ListContactsResponse`

NewListContactsResponseWithDefaults instantiates a new ListContactsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *ListContactsResponse) GetMeta() ListContactsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListContactsResponse) GetMetaOk() (*ListContactsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListContactsResponse) SetMeta(v ListContactsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListContactsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetPayload

`func (o *ListContactsResponse) GetPayload() []CreateContactResponsePayloadContact`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListContactsResponse) GetPayloadOk() (*[]CreateContactResponsePayloadContact, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListContactsResponse) SetPayload(v []CreateContactResponsePayloadContact)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListContactsResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


