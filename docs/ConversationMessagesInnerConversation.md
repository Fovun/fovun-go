# ConversationMessagesInnerConversation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssigneeId** | Pointer to **NullableString** |  | [optional] 
**UnreadCount** | Pointer to **int32** |  | [optional] 
**LastActivityAt** | Pointer to **int32** |  | [optional] 
**ContactInbox** | Pointer to [**ConversationMessagesInnerConversationContactInbox**](ConversationMessagesInnerConversationContactInbox.md) |  | [optional] 

## Methods

### NewConversationMessagesInnerConversation

`func NewConversationMessagesInnerConversation() *ConversationMessagesInnerConversation`

NewConversationMessagesInnerConversation instantiates a new ConversationMessagesInnerConversation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConversationMessagesInnerConversationWithDefaults

`func NewConversationMessagesInnerConversationWithDefaults() *ConversationMessagesInnerConversation`

NewConversationMessagesInnerConversationWithDefaults instantiates a new ConversationMessagesInnerConversation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssigneeId

`func (o *ConversationMessagesInnerConversation) GetAssigneeId() string`

GetAssigneeId returns the AssigneeId field if non-nil, zero value otherwise.

### GetAssigneeIdOk

`func (o *ConversationMessagesInnerConversation) GetAssigneeIdOk() (*string, bool)`

GetAssigneeIdOk returns a tuple with the AssigneeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssigneeId

`func (o *ConversationMessagesInnerConversation) SetAssigneeId(v string)`

SetAssigneeId sets AssigneeId field to given value.

### HasAssigneeId

`func (o *ConversationMessagesInnerConversation) HasAssigneeId() bool`

HasAssigneeId returns a boolean if a field has been set.

### SetAssigneeIdNil

`func (o *ConversationMessagesInnerConversation) SetAssigneeIdNil(b bool)`

 SetAssigneeIdNil sets the value for AssigneeId to be an explicit nil

### UnsetAssigneeId
`func (o *ConversationMessagesInnerConversation) UnsetAssigneeId()`

UnsetAssigneeId ensures that no value is present for AssigneeId, not even an explicit nil
### GetUnreadCount

`func (o *ConversationMessagesInnerConversation) GetUnreadCount() int32`

GetUnreadCount returns the UnreadCount field if non-nil, zero value otherwise.

### GetUnreadCountOk

`func (o *ConversationMessagesInnerConversation) GetUnreadCountOk() (*int32, bool)`

GetUnreadCountOk returns a tuple with the UnreadCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnreadCount

`func (o *ConversationMessagesInnerConversation) SetUnreadCount(v int32)`

SetUnreadCount sets UnreadCount field to given value.

### HasUnreadCount

`func (o *ConversationMessagesInnerConversation) HasUnreadCount() bool`

HasUnreadCount returns a boolean if a field has been set.

### GetLastActivityAt

`func (o *ConversationMessagesInnerConversation) GetLastActivityAt() int32`

GetLastActivityAt returns the LastActivityAt field if non-nil, zero value otherwise.

### GetLastActivityAtOk

`func (o *ConversationMessagesInnerConversation) GetLastActivityAtOk() (*int32, bool)`

GetLastActivityAtOk returns a tuple with the LastActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastActivityAt

`func (o *ConversationMessagesInnerConversation) SetLastActivityAt(v int32)`

SetLastActivityAt sets LastActivityAt field to given value.

### HasLastActivityAt

`func (o *ConversationMessagesInnerConversation) HasLastActivityAt() bool`

HasLastActivityAt returns a boolean if a field has been set.

### GetContactInbox

`func (o *ConversationMessagesInnerConversation) GetContactInbox() ConversationMessagesInnerConversationContactInbox`

GetContactInbox returns the ContactInbox field if non-nil, zero value otherwise.

### GetContactInboxOk

`func (o *ConversationMessagesInnerConversation) GetContactInboxOk() (*ConversationMessagesInnerConversationContactInbox, bool)`

GetContactInboxOk returns a tuple with the ContactInbox field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactInbox

`func (o *ConversationMessagesInnerConversation) SetContactInbox(v ConversationMessagesInnerConversationContactInbox)`

SetContactInbox sets ContactInbox field to given value.

### HasContactInbox

`func (o *ConversationMessagesInnerConversation) HasContactInbox() bool`

HasContactInbox returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


