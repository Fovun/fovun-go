# GetPlaygroundSessionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Messages** | Pointer to [**[]AskAssistantRequestAssistantMessageHistoryInner**](AskAssistantRequestAssistantMessageHistoryInner.md) |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewGetPlaygroundSessionResponse

`func NewGetPlaygroundSessionResponse() *GetPlaygroundSessionResponse`

NewGetPlaygroundSessionResponse instantiates a new GetPlaygroundSessionResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetPlaygroundSessionResponseWithDefaults

`func NewGetPlaygroundSessionResponseWithDefaults() *GetPlaygroundSessionResponse`

NewGetPlaygroundSessionResponseWithDefaults instantiates a new GetPlaygroundSessionResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetPlaygroundSessionResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetPlaygroundSessionResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetPlaygroundSessionResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetPlaygroundSessionResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *GetPlaygroundSessionResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *GetPlaygroundSessionResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *GetPlaygroundSessionResponse) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *GetPlaygroundSessionResponse) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetMessages

`func (o *GetPlaygroundSessionResponse) GetMessages() []AskAssistantRequestAssistantMessageHistoryInner`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *GetPlaygroundSessionResponse) GetMessagesOk() (*[]AskAssistantRequestAssistantMessageHistoryInner, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *GetPlaygroundSessionResponse) SetMessages(v []AskAssistantRequestAssistantMessageHistoryInner)`

SetMessages sets Messages field to given value.

### HasMessages

`func (o *GetPlaygroundSessionResponse) HasMessages() bool`

HasMessages returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetPlaygroundSessionResponse) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetPlaygroundSessionResponse) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetPlaygroundSessionResponse) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetPlaygroundSessionResponse) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetPlaygroundSessionResponse) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetPlaygroundSessionResponse) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetPlaygroundSessionResponse) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetPlaygroundSessionResponse) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


