# Conversation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Meta** | Pointer to [**ConversationMeta**](ConversationMeta.md) |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**Messages** | Pointer to [**[]ConversationMessagesInner**](ConversationMessagesInner.md) |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Uuid** | Pointer to **string** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**AgentLastSeenAt** | Pointer to **int32** |  | [optional] 
**AssigneeLastSeenAt** | Pointer to **int32** |  | [optional] 
**CanReply** | Pointer to **bool** |  | [optional] 
**ContactLastSeenAt** | Pointer to **int32** |  | [optional] 
**CustomAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**InboxId** | Pointer to **int32** |  | [optional] 
**Labels** | Pointer to **[]interface{}** |  | [optional] 
**Muted** | Pointer to **bool** |  | [optional] 
**SnoozedUntil** | Pointer to **NullableString** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**UpdatedAt** | Pointer to **float32** |  | [optional] 
**Timestamp** | Pointer to **int32** |  | [optional] 
**FirstReplyCreatedAt** | Pointer to **int32** |  | [optional] 
**UnreadCount** | Pointer to **int32** |  | [optional] 
**LastNonActivityMessage** | Pointer to [**ConversationMessagesInner**](ConversationMessagesInner.md) |  | [optional] 
**LastActivityAt** | Pointer to **int32** |  | [optional] 
**Priority** | Pointer to **NullableString** |  | [optional] 
**WaitingSince** | Pointer to **int32** |  | [optional] 
**SlaPolicyId** | Pointer to **NullableString** |  | [optional] 
**SlaEvents** | Pointer to **[]interface{}** |  | [optional] 

## Methods

### NewConversation

`func NewConversation() *Conversation`

NewConversation instantiates a new Conversation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConversationWithDefaults

`func NewConversationWithDefaults() *Conversation`

NewConversationWithDefaults instantiates a new Conversation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeta

`func (o *Conversation) GetMeta() ConversationMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *Conversation) GetMetaOk() (*ConversationMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *Conversation) SetMeta(v ConversationMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *Conversation) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetId

`func (o *Conversation) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Conversation) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Conversation) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *Conversation) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMessages

`func (o *Conversation) GetMessages() []ConversationMessagesInner`

GetMessages returns the Messages field if non-nil, zero value otherwise.

### GetMessagesOk

`func (o *Conversation) GetMessagesOk() (*[]ConversationMessagesInner, bool)`

GetMessagesOk returns a tuple with the Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessages

`func (o *Conversation) SetMessages(v []ConversationMessagesInner)`

SetMessages sets Messages field to given value.

### HasMessages

`func (o *Conversation) HasMessages() bool`

HasMessages returns a boolean if a field has been set.

### GetAccountId

`func (o *Conversation) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *Conversation) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *Conversation) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *Conversation) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetUuid

`func (o *Conversation) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *Conversation) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *Conversation) SetUuid(v string)`

SetUuid sets Uuid field to given value.

### HasUuid

`func (o *Conversation) HasUuid() bool`

HasUuid returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *Conversation) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *Conversation) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *Conversation) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *Conversation) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetAgentLastSeenAt

`func (o *Conversation) GetAgentLastSeenAt() int32`

GetAgentLastSeenAt returns the AgentLastSeenAt field if non-nil, zero value otherwise.

### GetAgentLastSeenAtOk

`func (o *Conversation) GetAgentLastSeenAtOk() (*int32, bool)`

GetAgentLastSeenAtOk returns a tuple with the AgentLastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentLastSeenAt

`func (o *Conversation) SetAgentLastSeenAt(v int32)`

SetAgentLastSeenAt sets AgentLastSeenAt field to given value.

### HasAgentLastSeenAt

`func (o *Conversation) HasAgentLastSeenAt() bool`

HasAgentLastSeenAt returns a boolean if a field has been set.

### GetAssigneeLastSeenAt

`func (o *Conversation) GetAssigneeLastSeenAt() int32`

GetAssigneeLastSeenAt returns the AssigneeLastSeenAt field if non-nil, zero value otherwise.

### GetAssigneeLastSeenAtOk

`func (o *Conversation) GetAssigneeLastSeenAtOk() (*int32, bool)`

GetAssigneeLastSeenAtOk returns a tuple with the AssigneeLastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssigneeLastSeenAt

`func (o *Conversation) SetAssigneeLastSeenAt(v int32)`

SetAssigneeLastSeenAt sets AssigneeLastSeenAt field to given value.

### HasAssigneeLastSeenAt

`func (o *Conversation) HasAssigneeLastSeenAt() bool`

HasAssigneeLastSeenAt returns a boolean if a field has been set.

### GetCanReply

`func (o *Conversation) GetCanReply() bool`

GetCanReply returns the CanReply field if non-nil, zero value otherwise.

### GetCanReplyOk

`func (o *Conversation) GetCanReplyOk() (*bool, bool)`

GetCanReplyOk returns a tuple with the CanReply field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanReply

`func (o *Conversation) SetCanReply(v bool)`

SetCanReply sets CanReply field to given value.

### HasCanReply

`func (o *Conversation) HasCanReply() bool`

HasCanReply returns a boolean if a field has been set.

### GetContactLastSeenAt

`func (o *Conversation) GetContactLastSeenAt() int32`

GetContactLastSeenAt returns the ContactLastSeenAt field if non-nil, zero value otherwise.

### GetContactLastSeenAtOk

`func (o *Conversation) GetContactLastSeenAtOk() (*int32, bool)`

GetContactLastSeenAtOk returns a tuple with the ContactLastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactLastSeenAt

`func (o *Conversation) SetContactLastSeenAt(v int32)`

SetContactLastSeenAt sets ContactLastSeenAt field to given value.

### HasContactLastSeenAt

`func (o *Conversation) HasContactLastSeenAt() bool`

HasContactLastSeenAt returns a boolean if a field has been set.

### GetCustomAttributes

`func (o *Conversation) GetCustomAttributes() map[string]interface{}`

GetCustomAttributes returns the CustomAttributes field if non-nil, zero value otherwise.

### GetCustomAttributesOk

`func (o *Conversation) GetCustomAttributesOk() (*map[string]interface{}, bool)`

GetCustomAttributesOk returns a tuple with the CustomAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomAttributes

`func (o *Conversation) SetCustomAttributes(v map[string]interface{})`

SetCustomAttributes sets CustomAttributes field to given value.

### HasCustomAttributes

`func (o *Conversation) HasCustomAttributes() bool`

HasCustomAttributes returns a boolean if a field has been set.

### GetInboxId

`func (o *Conversation) GetInboxId() int32`

GetInboxId returns the InboxId field if non-nil, zero value otherwise.

### GetInboxIdOk

`func (o *Conversation) GetInboxIdOk() (*int32, bool)`

GetInboxIdOk returns a tuple with the InboxId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxId

`func (o *Conversation) SetInboxId(v int32)`

SetInboxId sets InboxId field to given value.

### HasInboxId

`func (o *Conversation) HasInboxId() bool`

HasInboxId returns a boolean if a field has been set.

### GetLabels

`func (o *Conversation) GetLabels() []interface{}`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *Conversation) GetLabelsOk() (*[]interface{}, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *Conversation) SetLabels(v []interface{})`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *Conversation) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetMuted

`func (o *Conversation) GetMuted() bool`

GetMuted returns the Muted field if non-nil, zero value otherwise.

### GetMutedOk

`func (o *Conversation) GetMutedOk() (*bool, bool)`

GetMutedOk returns a tuple with the Muted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMuted

`func (o *Conversation) SetMuted(v bool)`

SetMuted sets Muted field to given value.

### HasMuted

`func (o *Conversation) HasMuted() bool`

HasMuted returns a boolean if a field has been set.

### GetSnoozedUntil

`func (o *Conversation) GetSnoozedUntil() string`

GetSnoozedUntil returns the SnoozedUntil field if non-nil, zero value otherwise.

### GetSnoozedUntilOk

`func (o *Conversation) GetSnoozedUntilOk() (*string, bool)`

GetSnoozedUntilOk returns a tuple with the SnoozedUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnoozedUntil

`func (o *Conversation) SetSnoozedUntil(v string)`

SetSnoozedUntil sets SnoozedUntil field to given value.

### HasSnoozedUntil

`func (o *Conversation) HasSnoozedUntil() bool`

HasSnoozedUntil returns a boolean if a field has been set.

### SetSnoozedUntilNil

`func (o *Conversation) SetSnoozedUntilNil(b bool)`

 SetSnoozedUntilNil sets the value for SnoozedUntil to be an explicit nil

### UnsetSnoozedUntil
`func (o *Conversation) UnsetSnoozedUntil()`

UnsetSnoozedUntil ensures that no value is present for SnoozedUntil, not even an explicit nil
### GetStatus

`func (o *Conversation) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Conversation) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Conversation) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *Conversation) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetCreatedAt

`func (o *Conversation) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Conversation) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Conversation) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *Conversation) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *Conversation) GetUpdatedAt() float32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Conversation) GetUpdatedAtOk() (*float32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Conversation) SetUpdatedAt(v float32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *Conversation) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetTimestamp

`func (o *Conversation) GetTimestamp() int32`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *Conversation) GetTimestampOk() (*int32, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *Conversation) SetTimestamp(v int32)`

SetTimestamp sets Timestamp field to given value.

### HasTimestamp

`func (o *Conversation) HasTimestamp() bool`

HasTimestamp returns a boolean if a field has been set.

### GetFirstReplyCreatedAt

`func (o *Conversation) GetFirstReplyCreatedAt() int32`

GetFirstReplyCreatedAt returns the FirstReplyCreatedAt field if non-nil, zero value otherwise.

### GetFirstReplyCreatedAtOk

`func (o *Conversation) GetFirstReplyCreatedAtOk() (*int32, bool)`

GetFirstReplyCreatedAtOk returns a tuple with the FirstReplyCreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstReplyCreatedAt

`func (o *Conversation) SetFirstReplyCreatedAt(v int32)`

SetFirstReplyCreatedAt sets FirstReplyCreatedAt field to given value.

### HasFirstReplyCreatedAt

`func (o *Conversation) HasFirstReplyCreatedAt() bool`

HasFirstReplyCreatedAt returns a boolean if a field has been set.

### GetUnreadCount

`func (o *Conversation) GetUnreadCount() int32`

GetUnreadCount returns the UnreadCount field if non-nil, zero value otherwise.

### GetUnreadCountOk

`func (o *Conversation) GetUnreadCountOk() (*int32, bool)`

GetUnreadCountOk returns a tuple with the UnreadCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnreadCount

`func (o *Conversation) SetUnreadCount(v int32)`

SetUnreadCount sets UnreadCount field to given value.

### HasUnreadCount

`func (o *Conversation) HasUnreadCount() bool`

HasUnreadCount returns a boolean if a field has been set.

### GetLastNonActivityMessage

`func (o *Conversation) GetLastNonActivityMessage() ConversationMessagesInner`

GetLastNonActivityMessage returns the LastNonActivityMessage field if non-nil, zero value otherwise.

### GetLastNonActivityMessageOk

`func (o *Conversation) GetLastNonActivityMessageOk() (*ConversationMessagesInner, bool)`

GetLastNonActivityMessageOk returns a tuple with the LastNonActivityMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastNonActivityMessage

`func (o *Conversation) SetLastNonActivityMessage(v ConversationMessagesInner)`

SetLastNonActivityMessage sets LastNonActivityMessage field to given value.

### HasLastNonActivityMessage

`func (o *Conversation) HasLastNonActivityMessage() bool`

HasLastNonActivityMessage returns a boolean if a field has been set.

### GetLastActivityAt

`func (o *Conversation) GetLastActivityAt() int32`

GetLastActivityAt returns the LastActivityAt field if non-nil, zero value otherwise.

### GetLastActivityAtOk

`func (o *Conversation) GetLastActivityAtOk() (*int32, bool)`

GetLastActivityAtOk returns a tuple with the LastActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastActivityAt

`func (o *Conversation) SetLastActivityAt(v int32)`

SetLastActivityAt sets LastActivityAt field to given value.

### HasLastActivityAt

`func (o *Conversation) HasLastActivityAt() bool`

HasLastActivityAt returns a boolean if a field has been set.

### GetPriority

`func (o *Conversation) GetPriority() string`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *Conversation) GetPriorityOk() (*string, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *Conversation) SetPriority(v string)`

SetPriority sets Priority field to given value.

### HasPriority

`func (o *Conversation) HasPriority() bool`

HasPriority returns a boolean if a field has been set.

### SetPriorityNil

`func (o *Conversation) SetPriorityNil(b bool)`

 SetPriorityNil sets the value for Priority to be an explicit nil

### UnsetPriority
`func (o *Conversation) UnsetPriority()`

UnsetPriority ensures that no value is present for Priority, not even an explicit nil
### GetWaitingSince

`func (o *Conversation) GetWaitingSince() int32`

GetWaitingSince returns the WaitingSince field if non-nil, zero value otherwise.

### GetWaitingSinceOk

`func (o *Conversation) GetWaitingSinceOk() (*int32, bool)`

GetWaitingSinceOk returns a tuple with the WaitingSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWaitingSince

`func (o *Conversation) SetWaitingSince(v int32)`

SetWaitingSince sets WaitingSince field to given value.

### HasWaitingSince

`func (o *Conversation) HasWaitingSince() bool`

HasWaitingSince returns a boolean if a field has been set.

### GetSlaPolicyId

`func (o *Conversation) GetSlaPolicyId() string`

GetSlaPolicyId returns the SlaPolicyId field if non-nil, zero value otherwise.

### GetSlaPolicyIdOk

`func (o *Conversation) GetSlaPolicyIdOk() (*string, bool)`

GetSlaPolicyIdOk returns a tuple with the SlaPolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlaPolicyId

`func (o *Conversation) SetSlaPolicyId(v string)`

SetSlaPolicyId sets SlaPolicyId field to given value.

### HasSlaPolicyId

`func (o *Conversation) HasSlaPolicyId() bool`

HasSlaPolicyId returns a boolean if a field has been set.

### SetSlaPolicyIdNil

`func (o *Conversation) SetSlaPolicyIdNil(b bool)`

 SetSlaPolicyIdNil sets the value for SlaPolicyId to be an explicit nil

### UnsetSlaPolicyId
`func (o *Conversation) UnsetSlaPolicyId()`

UnsetSlaPolicyId ensures that no value is present for SlaPolicyId, not even an explicit nil
### GetSlaEvents

`func (o *Conversation) GetSlaEvents() []interface{}`

GetSlaEvents returns the SlaEvents field if non-nil, zero value otherwise.

### GetSlaEventsOk

`func (o *Conversation) GetSlaEventsOk() (*[]interface{}, bool)`

GetSlaEventsOk returns a tuple with the SlaEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlaEvents

`func (o *Conversation) SetSlaEvents(v []interface{})`

SetSlaEvents sets SlaEvents field to given value.

### HasSlaEvents

`func (o *Conversation) HasSlaEvents() bool`

HasSlaEvents returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


