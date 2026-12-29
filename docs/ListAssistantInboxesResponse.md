# ListAssistantInboxesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Payload** | Pointer to [**[]CampaignInbox**](CampaignInbox.md) |  | [optional] 
**Meta** | Pointer to [**ListAssistantsResponseMeta**](ListAssistantsResponseMeta.md) |  | [optional] 

## Methods

### NewListAssistantInboxesResponse

`func NewListAssistantInboxesResponse() *ListAssistantInboxesResponse`

NewListAssistantInboxesResponse instantiates a new ListAssistantInboxesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAssistantInboxesResponseWithDefaults

`func NewListAssistantInboxesResponseWithDefaults() *ListAssistantInboxesResponse`

NewListAssistantInboxesResponseWithDefaults instantiates a new ListAssistantInboxesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPayload

`func (o *ListAssistantInboxesResponse) GetPayload() []CampaignInbox`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *ListAssistantInboxesResponse) GetPayloadOk() (*[]CampaignInbox, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *ListAssistantInboxesResponse) SetPayload(v []CampaignInbox)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *ListAssistantInboxesResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.

### GetMeta

`func (o *ListAssistantInboxesResponse) GetMeta() ListAssistantsResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListAssistantInboxesResponse) GetMetaOk() (*ListAssistantsResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListAssistantInboxesResponse) SetMeta(v ListAssistantsResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListAssistantInboxesResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


