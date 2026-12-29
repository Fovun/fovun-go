# UpdatePlaygroundSessionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Messages** | Pointer to [**[]AskAssistantRequestAssistantMessageHistoryInner**](AskAssistantRequestAssistantMessageHistoryInner.md) |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewUpdatePlaygroundSessionResponse

`func NewUpdatePlaygroundSessionResponse() *UpdatePlaygroundSessionResponse`

NewUpdatePlaygroundSessionResponse instantiates a new UpdatePlaygroundSessionResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdatePlaygroundSessionResponseWithDefaults

`func NewUpdatePlaygroundSessionResponseWithDefaults() *UpdatePlaygroundSessionResponse`

NewUpdatePlaygroundSessionResponseWithDefaults instantiates a new UpdatePlaygroundSessionResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdatePlaygroundSessionResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdatePlaygroundSessionResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdatePlaygroundSessionResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *UpdatePlaygroundSessionResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *UpdatePlaygroundSessionResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *UpdatePlaygroundSessionResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *UpdatePlaygroundSessionResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *UpdatePlaygroundSessionResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetMessages

`func (o *UpdatePlaygroundSessionResponse) GetMessages() []AskAssistantRequestAssistantMessageHistoryInner`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *UpdatePlaygroundSessionResponse) GetMessagesOk() (*[]AskAssistantRequestAssistantMessageHistoryInner, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *UpdatePlaygroundSessionResponse) SetMessages(v []AskAssistantRequestAssistantMessageHistoryInner)`

SetMessages sets Messages field to given value.

### HasMessages

`func (o *UpdatePlaygroundSessionResponse) HasMessages() bool`

HasMessages returns a boolean if a field has been set.

### GetCreatedAt

`func (o *UpdatePlaygroundSessionResponse) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *UpdatePlaygroundSessionResponse) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *UpdatePlaygroundSessionResponse) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *UpdatePlaygroundSessionResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *UpdatePlaygroundSessionResponse) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *UpdatePlaygroundSessionResponse) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *UpdatePlaygroundSessionResponse) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *UpdatePlaygroundSessionResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


