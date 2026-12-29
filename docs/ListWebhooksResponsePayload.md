# ListWebhooksResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Webhooks** | Pointer to [**[]CreateWebhookResponsePayloadWebhook**](CreateWebhookResponsePayloadWebhook.md) |  | [optional] 

## Methods

### NewListWebhooksResponsePayload

`func NewListWebhooksResponsePayload() *ListWebhooksResponsePayload`

NewListWebhooksResponsePayload instantiates a new ListWebhooksResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListWebhooksResponsePayloadWithDefaults

`func NewListWebhooksResponsePayloadWithDefaults() *ListWebhooksResponsePayload`

NewListWebhooksResponsePayloadWithDefaults instantiates a new ListWebhooksResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWebhooks

`func (o *ListWebhooksResponsePayload) GetWebhooks() []CreateWebhookResponsePayloadWebhook`

GetWebhooks returns the Webhooks field if non-nil, zero value otherwise.

### GetWebhooksOk

`func (o *ListWebhooksResponsePayload) GetWebhooksOk() (*[]CreateWebhookResponsePayloadWebhook, bool)`

GetWebhooksOk returns a tuple with the Webhooks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhooks

`func (o *ListWebhooksResponsePayload) SetWebhooks(v []CreateWebhookResponsePayloadWebhook)`

SetWebhooks sets Webhooks field to given value.

### HasWebhooks

`func (o *ListWebhooksResponsePayload) HasWebhooks() bool`

HasWebhooks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


