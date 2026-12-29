# ToggleConversationStatusResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** |  | [optional] 
**ConversationId** | Pointer to **int32** |  | [optional] 
**CurrentStatus** | Pointer to **string** |  | [optional] 
**SnoozedUntil** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewToggleConversationStatusResponsePayload

`func NewToggleConversationStatusResponsePayload() *ToggleConversationStatusResponsePayload`

NewToggleConversationStatusResponsePayload instantiates a new ToggleConversationStatusResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewToggleConversationStatusResponsePayloadWithDefaults

`func NewToggleConversationStatusResponsePayloadWithDefaults() *ToggleConversationStatusResponsePayload`

NewToggleConversationStatusResponsePayloadWithDefaults instantiates a new ToggleConversationStatusResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *ToggleConversationStatusResponsePayload) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ToggleConversationStatusResponsePayload) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ToggleConversationStatusResponsePayload) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *ToggleConversationStatusResponsePayload) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetConversationId

`func (o *ToggleConversationStatusResponsePayload) GetConversationId() int32`

GetConversationId returns the ConversationId field if non-nil, zero value otherwise.

### GetConversationIdOk

`func (o *ToggleConversationStatusResponsePayload) GetConversationIdOk() (*int32, bool)`

GetConversationIdOk returns a tuple with the ConversationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversationId

`func (o *ToggleConversationStatusResponsePayload) SetConversationId(v int32)`

SetConversationId sets ConversationId field to given value.

### HasConversationId

`func (o *ToggleConversationStatusResponsePayload) HasConversationId() bool`

HasConversationId returns a boolean if a field has been set.

### GetCurrentStatus

`func (o *ToggleConversationStatusResponsePayload) GetCurrentStatus() string`

GetCurrentStatus returns the CurrentStatus field if non-nil, zero value otherwise.

### GetCurrentStatusOk

`func (o *ToggleConversationStatusResponsePayload) GetCurrentStatusOk() (*string, bool)`

GetCurrentStatusOk returns a tuple with the CurrentStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentStatus

`func (o *ToggleConversationStatusResponsePayload) SetCurrentStatus(v string)`

SetCurrentStatus sets CurrentStatus field to given value.

### HasCurrentStatus

`func (o *ToggleConversationStatusResponsePayload) HasCurrentStatus() bool`

HasCurrentStatus returns a boolean if a field has been set.

### GetSnoozedUntil

`func (o *ToggleConversationStatusResponsePayload) GetSnoozedUntil() string`

GetSnoozedUntil returns the SnoozedUntil field if non-nil, zero value otherwise.

### GetSnoozedUntilOk

`func (o *ToggleConversationStatusResponsePayload) GetSnoozedUntilOk() (*string, bool)`

GetSnoozedUntilOk returns a tuple with the SnoozedUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnoozedUntil

`func (o *ToggleConversationStatusResponsePayload) SetSnoozedUntil(v string)`

SetSnoozedUntil sets SnoozedUntil field to given value.

### HasSnoozedUntil

`func (o *ToggleConversationStatusResponsePayload) HasSnoozedUntil() bool`

HasSnoozedUntil returns a boolean if a field has been set.

### SetSnoozedUntilNil

`func (o *ToggleConversationStatusResponsePayload) SetSnoozedUntilNil(b bool)`

 SetSnoozedUntilNil sets the value for SnoozedUntil to be an explicit nil

### UnsetSnoozedUntil
`func (o *ToggleConversationStatusResponsePayload) UnsetSnoozedUntil()`

UnsetSnoozedUntil ensures that no value is present for SnoozedUntil, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


