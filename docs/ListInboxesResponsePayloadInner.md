# ListInboxesResponsePayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AvatarUrl** | Pointer to **string** |  | [optional] 
**ChannelId** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**ChannelType** | Pointer to **string** |  | [optional] 
**ContactLink** | Pointer to **NullableString** |  | [optional] 
**GreetingEnabled** | Pointer to **bool** |  | [optional] 
**GreetingMessage** | Pointer to **NullableString** |  | [optional] 
**WorkingHoursEnabled** | Pointer to **bool** |  | [optional] 
**EnableEmailCollect** | Pointer to **bool** |  | [optional] 
**CsatSurveyEnabled** | Pointer to **bool** |  | [optional] 
**CsatConfig** | Pointer to **map[string]interface{}** |  | [optional] 
**EnableAutoAssignment** | Pointer to **bool** |  | [optional] 
**AutoAssignmentConfig** | Pointer to **map[string]interface{}** |  | [optional] 
**OutOfOfficeMessage** | Pointer to **NullableString** |  | [optional] 
**WorkingHours** | Pointer to [**[]CampaignInboxWorkingHoursInner**](CampaignInboxWorkingHoursInner.md) |  | [optional] 
**Timezone** | Pointer to **string** |  | [optional] 
**CallbackWebhookUrl** | Pointer to **NullableString** |  | [optional] 
**AllowMessagesAfterResolved** | Pointer to **bool** |  | [optional] 
**LockToSingleConversation** | Pointer to **bool** |  | [optional] 
**SenderNameType** | Pointer to **string** |  | [optional] 
**BusinessName** | Pointer to **NullableString** |  | [optional] 
**WidgetColor** | Pointer to **NullableString** |  | [optional] 
**WidgetStyle** | Pointer to **NullableString** |  | [optional] 
**ContactChannels** | Pointer to **NullableString** |  | [optional] 
**LauncherSettings** | Pointer to **NullableString** |  | [optional] 
**WebWidgetIds** | Pointer to **[]interface{}** |  | [optional] 
**WebsiteUrl** | Pointer to **NullableString** |  | [optional] 
**HmacMandatory** | Pointer to **bool** |  | [optional] 
**WelcomeTitle** | Pointer to **NullableString** |  | [optional] 
**WelcomeTagline** | Pointer to **NullableString** |  | [optional] 
**WebWidgetScript** | Pointer to **NullableString** |  | [optional] 
**WebsiteToken** | Pointer to **NullableString** |  | [optional] 
**SelectedFeatureFlags** | Pointer to **NullableString** |  | [optional] 
**ReplyTime** | Pointer to **NullableString** |  | [optional] 
**MessagingServiceSid** | Pointer to **NullableString** |  | [optional] 
**PhoneNumber** | Pointer to **NullableString** |  | [optional] 
**WebhookUrl** | Pointer to **string** |  | [optional] 
**InboxIdentifier** | Pointer to **string** |  | [optional] 
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**Provider** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewListInboxesResponsePayloadInner

`func NewListInboxesResponsePayloadInner() *ListInboxesResponsePayloadInner`

NewListInboxesResponsePayloadInner instantiates a new ListInboxesResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListInboxesResponsePayloadInnerWithDefaults

`func NewListInboxesResponsePayloadInnerWithDefaults() *ListInboxesResponsePayloadInner`

NewListInboxesResponsePayloadInnerWithDefaults instantiates a new ListInboxesResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListInboxesResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListInboxesResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListInboxesResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListInboxesResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *ListInboxesResponsePayloadInner) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *ListInboxesResponsePayloadInner) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *ListInboxesResponsePayloadInner) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *ListInboxesResponsePayloadInner) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetChannelId

`func (o *ListInboxesResponsePayloadInner) GetChannelId() int32`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *ListInboxesResponsePayloadInner) GetChannelIdOk() (*int32, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *ListInboxesResponsePayloadInner) SetChannelId(v int32)`

SetChannelId sets ChannelId field to given value.

### HasChannelId

`func (o *ListInboxesResponsePayloadInner) HasChannelId() bool`

HasChannelId returns a boolean if a field has been set.

### GetName

`func (o *ListInboxesResponsePayloadInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListInboxesResponsePayloadInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListInboxesResponsePayloadInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListInboxesResponsePayloadInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetChannelType

`func (o *ListInboxesResponsePayloadInner) GetChannelType() string`

GetChannelType returns the ChannelType field if non-nil, zero value otherwise.

### GetChannelTypeOk

`func (o *ListInboxesResponsePayloadInner) GetChannelTypeOk() (*string, bool)`

GetChannelTypeOk returns a tuple with the ChannelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelType

`func (o *ListInboxesResponsePayloadInner) SetChannelType(v string)`

SetChannelType sets ChannelType field to given value.

### HasChannelType

`func (o *ListInboxesResponsePayloadInner) HasChannelType() bool`

HasChannelType returns a boolean if a field has been set.

### GetContactLink

`func (o *ListInboxesResponsePayloadInner) GetContactLink() string`

GetContactLink returns the ContactLink field if non-nil, zero value otherwise.

### GetContactLinkOk

`func (o *ListInboxesResponsePayloadInner) GetContactLinkOk() (*string, bool)`

GetContactLinkOk returns a tuple with the ContactLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactLink

`func (o *ListInboxesResponsePayloadInner) SetContactLink(v string)`

SetContactLink sets ContactLink field to given value.

### HasContactLink

`func (o *ListInboxesResponsePayloadInner) HasContactLink() bool`

HasContactLink returns a boolean if a field has been set.

### SetContactLinkNil

`func (o *ListInboxesResponsePayloadInner) SetContactLinkNil(b bool)`

 SetContactLinkNil sets the value for ContactLink to be an explicit nil

### UnsetContactLink
`func (o *ListInboxesResponsePayloadInner) UnsetContactLink()`

UnsetContactLink ensures that no value is present for ContactLink, not even an explicit nil
### GetGreetingEnabled

`func (o *ListInboxesResponsePayloadInner) GetGreetingEnabled() bool`

GetGreetingEnabled returns the GreetingEnabled field if non-nil, zero value otherwise.

### GetGreetingEnabledOk

`func (o *ListInboxesResponsePayloadInner) GetGreetingEnabledOk() (*bool, bool)`

GetGreetingEnabledOk returns a tuple with the GreetingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingEnabled

`func (o *ListInboxesResponsePayloadInner) SetGreetingEnabled(v bool)`

SetGreetingEnabled sets GreetingEnabled field to given value.

### HasGreetingEnabled

`func (o *ListInboxesResponsePayloadInner) HasGreetingEnabled() bool`

HasGreetingEnabled returns a boolean if a field has been set.

### GetGreetingMessage

`func (o *ListInboxesResponsePayloadInner) GetGreetingMessage() string`

GetGreetingMessage returns the GreetingMessage field if non-nil, zero value otherwise.

### GetGreetingMessageOk

`func (o *ListInboxesResponsePayloadInner) GetGreetingMessageOk() (*string, bool)`

GetGreetingMessageOk returns a tuple with the GreetingMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingMessage

`func (o *ListInboxesResponsePayloadInner) SetGreetingMessage(v string)`

SetGreetingMessage sets GreetingMessage field to given value.

### HasGreetingMessage

`func (o *ListInboxesResponsePayloadInner) HasGreetingMessage() bool`

HasGreetingMessage returns a boolean if a field has been set.

### SetGreetingMessageNil

`func (o *ListInboxesResponsePayloadInner) SetGreetingMessageNil(b bool)`

 SetGreetingMessageNil sets the value for GreetingMessage to be an explicit nil

### UnsetGreetingMessage
`func (o *ListInboxesResponsePayloadInner) UnsetGreetingMessage()`

UnsetGreetingMessage ensures that no value is present for GreetingMessage, not even an explicit nil
### GetWorkingHoursEnabled

`func (o *ListInboxesResponsePayloadInner) GetWorkingHoursEnabled() bool`

GetWorkingHoursEnabled returns the WorkingHoursEnabled field if non-nil, zero value otherwise.

### GetWorkingHoursEnabledOk

`func (o *ListInboxesResponsePayloadInner) GetWorkingHoursEnabledOk() (*bool, bool)`

GetWorkingHoursEnabledOk returns a tuple with the WorkingHoursEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHoursEnabled

`func (o *ListInboxesResponsePayloadInner) SetWorkingHoursEnabled(v bool)`

SetWorkingHoursEnabled sets WorkingHoursEnabled field to given value.

### HasWorkingHoursEnabled

`func (o *ListInboxesResponsePayloadInner) HasWorkingHoursEnabled() bool`

HasWorkingHoursEnabled returns a boolean if a field has been set.

### GetEnableEmailCollect

`func (o *ListInboxesResponsePayloadInner) GetEnableEmailCollect() bool`

GetEnableEmailCollect returns the EnableEmailCollect field if non-nil, zero value otherwise.

### GetEnableEmailCollectOk

`func (o *ListInboxesResponsePayloadInner) GetEnableEmailCollectOk() (*bool, bool)`

GetEnableEmailCollectOk returns a tuple with the EnableEmailCollect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableEmailCollect

`func (o *ListInboxesResponsePayloadInner) SetEnableEmailCollect(v bool)`

SetEnableEmailCollect sets EnableEmailCollect field to given value.

### HasEnableEmailCollect

`func (o *ListInboxesResponsePayloadInner) HasEnableEmailCollect() bool`

HasEnableEmailCollect returns a boolean if a field has been set.

### GetCsatSurveyEnabled

`func (o *ListInboxesResponsePayloadInner) GetCsatSurveyEnabled() bool`

GetCsatSurveyEnabled returns the CsatSurveyEnabled field if non-nil, zero value otherwise.

### GetCsatSurveyEnabledOk

`func (o *ListInboxesResponsePayloadInner) GetCsatSurveyEnabledOk() (*bool, bool)`

GetCsatSurveyEnabledOk returns a tuple with the CsatSurveyEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatSurveyEnabled

`func (o *ListInboxesResponsePayloadInner) SetCsatSurveyEnabled(v bool)`

SetCsatSurveyEnabled sets CsatSurveyEnabled field to given value.

### HasCsatSurveyEnabled

`func (o *ListInboxesResponsePayloadInner) HasCsatSurveyEnabled() bool`

HasCsatSurveyEnabled returns a boolean if a field has been set.

### GetCsatConfig

`func (o *ListInboxesResponsePayloadInner) GetCsatConfig() map[string]interface{}`

GetCsatConfig returns the CsatConfig field if non-nil, zero value otherwise.

### GetCsatConfigOk

`func (o *ListInboxesResponsePayloadInner) GetCsatConfigOk() (*map[string]interface{}, bool)`

GetCsatConfigOk returns a tuple with the CsatConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatConfig

`func (o *ListInboxesResponsePayloadInner) SetCsatConfig(v map[string]interface{})`

SetCsatConfig sets CsatConfig field to given value.

### HasCsatConfig

`func (o *ListInboxesResponsePayloadInner) HasCsatConfig() bool`

HasCsatConfig returns a boolean if a field has been set.

### GetEnableAutoAssignment

`func (o *ListInboxesResponsePayloadInner) GetEnableAutoAssignment() bool`

GetEnableAutoAssignment returns the EnableAutoAssignment field if non-nil, zero value otherwise.

### GetEnableAutoAssignmentOk

`func (o *ListInboxesResponsePayloadInner) GetEnableAutoAssignmentOk() (*bool, bool)`

GetEnableAutoAssignmentOk returns a tuple with the EnableAutoAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAutoAssignment

`func (o *ListInboxesResponsePayloadInner) SetEnableAutoAssignment(v bool)`

SetEnableAutoAssignment sets EnableAutoAssignment field to given value.

### HasEnableAutoAssignment

`func (o *ListInboxesResponsePayloadInner) HasEnableAutoAssignment() bool`

HasEnableAutoAssignment returns a boolean if a field has been set.

### GetAutoAssignmentConfig

`func (o *ListInboxesResponsePayloadInner) GetAutoAssignmentConfig() map[string]interface{}`

GetAutoAssignmentConfig returns the AutoAssignmentConfig field if non-nil, zero value otherwise.

### GetAutoAssignmentConfigOk

`func (o *ListInboxesResponsePayloadInner) GetAutoAssignmentConfigOk() (*map[string]interface{}, bool)`

GetAutoAssignmentConfigOk returns a tuple with the AutoAssignmentConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoAssignmentConfig

`func (o *ListInboxesResponsePayloadInner) SetAutoAssignmentConfig(v map[string]interface{})`

SetAutoAssignmentConfig sets AutoAssignmentConfig field to given value.

### HasAutoAssignmentConfig

`func (o *ListInboxesResponsePayloadInner) HasAutoAssignmentConfig() bool`

HasAutoAssignmentConfig returns a boolean if a field has been set.

### GetOutOfOfficeMessage

`func (o *ListInboxesResponsePayloadInner) GetOutOfOfficeMessage() string`

GetOutOfOfficeMessage returns the OutOfOfficeMessage field if non-nil, zero value otherwise.

### GetOutOfOfficeMessageOk

`func (o *ListInboxesResponsePayloadInner) GetOutOfOfficeMessageOk() (*string, bool)`

GetOutOfOfficeMessageOk returns a tuple with the OutOfOfficeMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfOfficeMessage

`func (o *ListInboxesResponsePayloadInner) SetOutOfOfficeMessage(v string)`

SetOutOfOfficeMessage sets OutOfOfficeMessage field to given value.

### HasOutOfOfficeMessage

`func (o *ListInboxesResponsePayloadInner) HasOutOfOfficeMessage() bool`

HasOutOfOfficeMessage returns a boolean if a field has been set.

### SetOutOfOfficeMessageNil

`func (o *ListInboxesResponsePayloadInner) SetOutOfOfficeMessageNil(b bool)`

 SetOutOfOfficeMessageNil sets the value for OutOfOfficeMessage to be an explicit nil

### UnsetOutOfOfficeMessage
`func (o *ListInboxesResponsePayloadInner) UnsetOutOfOfficeMessage()`

UnsetOutOfOfficeMessage ensures that no value is present for OutOfOfficeMessage, not even an explicit nil
### GetWorkingHours

`func (o *ListInboxesResponsePayloadInner) GetWorkingHours() []CampaignInboxWorkingHoursInner`

GetWorkingHours returns the WorkingHours field if non-nil, zero value otherwise.

### GetWorkingHoursOk

`func (o *ListInboxesResponsePayloadInner) GetWorkingHoursOk() (*[]CampaignInboxWorkingHoursInner, bool)`

GetWorkingHoursOk returns a tuple with the WorkingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHours

`func (o *ListInboxesResponsePayloadInner) SetWorkingHours(v []CampaignInboxWorkingHoursInner)`

SetWorkingHours sets WorkingHours field to given value.

### HasWorkingHours

`func (o *ListInboxesResponsePayloadInner) HasWorkingHours() bool`

HasWorkingHours returns a boolean if a field has been set.

### GetTimezone

`func (o *ListInboxesResponsePayloadInner) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ListInboxesResponsePayloadInner) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ListInboxesResponsePayloadInner) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *ListInboxesResponsePayloadInner) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetCallbackWebhookUrl

`func (o *ListInboxesResponsePayloadInner) GetCallbackWebhookUrl() string`

GetCallbackWebhookUrl returns the CallbackWebhookUrl field if non-nil, zero value otherwise.

### GetCallbackWebhookUrlOk

`func (o *ListInboxesResponsePayloadInner) GetCallbackWebhookUrlOk() (*string, bool)`

GetCallbackWebhookUrlOk returns a tuple with the CallbackWebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackWebhookUrl

`func (o *ListInboxesResponsePayloadInner) SetCallbackWebhookUrl(v string)`

SetCallbackWebhookUrl sets CallbackWebhookUrl field to given value.

### HasCallbackWebhookUrl

`func (o *ListInboxesResponsePayloadInner) HasCallbackWebhookUrl() bool`

HasCallbackWebhookUrl returns a boolean if a field has been set.

### SetCallbackWebhookUrlNil

`func (o *ListInboxesResponsePayloadInner) SetCallbackWebhookUrlNil(b bool)`

 SetCallbackWebhookUrlNil sets the value for CallbackWebhookUrl to be an explicit nil

### UnsetCallbackWebhookUrl
`func (o *ListInboxesResponsePayloadInner) UnsetCallbackWebhookUrl()`

UnsetCallbackWebhookUrl ensures that no value is present for CallbackWebhookUrl, not even an explicit nil
### GetAllowMessagesAfterResolved

`func (o *ListInboxesResponsePayloadInner) GetAllowMessagesAfterResolved() bool`

GetAllowMessagesAfterResolved returns the AllowMessagesAfterResolved field if non-nil, zero value otherwise.

### GetAllowMessagesAfterResolvedOk

`func (o *ListInboxesResponsePayloadInner) GetAllowMessagesAfterResolvedOk() (*bool, bool)`

GetAllowMessagesAfterResolvedOk returns a tuple with the AllowMessagesAfterResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowMessagesAfterResolved

`func (o *ListInboxesResponsePayloadInner) SetAllowMessagesAfterResolved(v bool)`

SetAllowMessagesAfterResolved sets AllowMessagesAfterResolved field to given value.

### HasAllowMessagesAfterResolved

`func (o *ListInboxesResponsePayloadInner) HasAllowMessagesAfterResolved() bool`

HasAllowMessagesAfterResolved returns a boolean if a field has been set.

### GetLockToSingleConversation

`func (o *ListInboxesResponsePayloadInner) GetLockToSingleConversation() bool`

GetLockToSingleConversation returns the LockToSingleConversation field if non-nil, zero value otherwise.

### GetLockToSingleConversationOk

`func (o *ListInboxesResponsePayloadInner) GetLockToSingleConversationOk() (*bool, bool)`

GetLockToSingleConversationOk returns a tuple with the LockToSingleConversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockToSingleConversation

`func (o *ListInboxesResponsePayloadInner) SetLockToSingleConversation(v bool)`

SetLockToSingleConversation sets LockToSingleConversation field to given value.

### HasLockToSingleConversation

`func (o *ListInboxesResponsePayloadInner) HasLockToSingleConversation() bool`

HasLockToSingleConversation returns a boolean if a field has been set.

### GetSenderNameType

`func (o *ListInboxesResponsePayloadInner) GetSenderNameType() string`

GetSenderNameType returns the SenderNameType field if non-nil, zero value otherwise.

### GetSenderNameTypeOk

`func (o *ListInboxesResponsePayloadInner) GetSenderNameTypeOk() (*string, bool)`

GetSenderNameTypeOk returns a tuple with the SenderNameType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderNameType

`func (o *ListInboxesResponsePayloadInner) SetSenderNameType(v string)`

SetSenderNameType sets SenderNameType field to given value.

### HasSenderNameType

`func (o *ListInboxesResponsePayloadInner) HasSenderNameType() bool`

HasSenderNameType returns a boolean if a field has been set.

### GetBusinessName

`func (o *ListInboxesResponsePayloadInner) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *ListInboxesResponsePayloadInner) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *ListInboxesResponsePayloadInner) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *ListInboxesResponsePayloadInner) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.

### SetBusinessNameNil

`func (o *ListInboxesResponsePayloadInner) SetBusinessNameNil(b bool)`

 SetBusinessNameNil sets the value for BusinessName to be an explicit nil

### UnsetBusinessName
`func (o *ListInboxesResponsePayloadInner) UnsetBusinessName()`

UnsetBusinessName ensures that no value is present for BusinessName, not even an explicit nil
### GetWidgetColor

`func (o *ListInboxesResponsePayloadInner) GetWidgetColor() string`

GetWidgetColor returns the WidgetColor field if non-nil, zero value otherwise.

### GetWidgetColorOk

`func (o *ListInboxesResponsePayloadInner) GetWidgetColorOk() (*string, bool)`

GetWidgetColorOk returns a tuple with the WidgetColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetColor

`func (o *ListInboxesResponsePayloadInner) SetWidgetColor(v string)`

SetWidgetColor sets WidgetColor field to given value.

### HasWidgetColor

`func (o *ListInboxesResponsePayloadInner) HasWidgetColor() bool`

HasWidgetColor returns a boolean if a field has been set.

### SetWidgetColorNil

`func (o *ListInboxesResponsePayloadInner) SetWidgetColorNil(b bool)`

 SetWidgetColorNil sets the value for WidgetColor to be an explicit nil

### UnsetWidgetColor
`func (o *ListInboxesResponsePayloadInner) UnsetWidgetColor()`

UnsetWidgetColor ensures that no value is present for WidgetColor, not even an explicit nil
### GetWidgetStyle

`func (o *ListInboxesResponsePayloadInner) GetWidgetStyle() string`

GetWidgetStyle returns the WidgetStyle field if non-nil, zero value otherwise.

### GetWidgetStyleOk

`func (o *ListInboxesResponsePayloadInner) GetWidgetStyleOk() (*string, bool)`

GetWidgetStyleOk returns a tuple with the WidgetStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetStyle

`func (o *ListInboxesResponsePayloadInner) SetWidgetStyle(v string)`

SetWidgetStyle sets WidgetStyle field to given value.

### HasWidgetStyle

`func (o *ListInboxesResponsePayloadInner) HasWidgetStyle() bool`

HasWidgetStyle returns a boolean if a field has been set.

### SetWidgetStyleNil

`func (o *ListInboxesResponsePayloadInner) SetWidgetStyleNil(b bool)`

 SetWidgetStyleNil sets the value for WidgetStyle to be an explicit nil

### UnsetWidgetStyle
`func (o *ListInboxesResponsePayloadInner) UnsetWidgetStyle()`

UnsetWidgetStyle ensures that no value is present for WidgetStyle, not even an explicit nil
### GetContactChannels

`func (o *ListInboxesResponsePayloadInner) GetContactChannels() string`

GetContactChannels returns the ContactChannels field if non-nil, zero value otherwise.

### GetContactChannelsOk

`func (o *ListInboxesResponsePayloadInner) GetContactChannelsOk() (*string, bool)`

GetContactChannelsOk returns a tuple with the ContactChannels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactChannels

`func (o *ListInboxesResponsePayloadInner) SetContactChannels(v string)`

SetContactChannels sets ContactChannels field to given value.

### HasContactChannels

`func (o *ListInboxesResponsePayloadInner) HasContactChannels() bool`

HasContactChannels returns a boolean if a field has been set.

### SetContactChannelsNil

`func (o *ListInboxesResponsePayloadInner) SetContactChannelsNil(b bool)`

 SetContactChannelsNil sets the value for ContactChannels to be an explicit nil

### UnsetContactChannels
`func (o *ListInboxesResponsePayloadInner) UnsetContactChannels()`

UnsetContactChannels ensures that no value is present for ContactChannels, not even an explicit nil
### GetLauncherSettings

`func (o *ListInboxesResponsePayloadInner) GetLauncherSettings() string`

GetLauncherSettings returns the LauncherSettings field if non-nil, zero value otherwise.

### GetLauncherSettingsOk

`func (o *ListInboxesResponsePayloadInner) GetLauncherSettingsOk() (*string, bool)`

GetLauncherSettingsOk returns a tuple with the LauncherSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLauncherSettings

`func (o *ListInboxesResponsePayloadInner) SetLauncherSettings(v string)`

SetLauncherSettings sets LauncherSettings field to given value.

### HasLauncherSettings

`func (o *ListInboxesResponsePayloadInner) HasLauncherSettings() bool`

HasLauncherSettings returns a boolean if a field has been set.

### SetLauncherSettingsNil

`func (o *ListInboxesResponsePayloadInner) SetLauncherSettingsNil(b bool)`

 SetLauncherSettingsNil sets the value for LauncherSettings to be an explicit nil

### UnsetLauncherSettings
`func (o *ListInboxesResponsePayloadInner) UnsetLauncherSettings()`

UnsetLauncherSettings ensures that no value is present for LauncherSettings, not even an explicit nil
### GetWebWidgetIds

`func (o *ListInboxesResponsePayloadInner) GetWebWidgetIds() []interface{}`

GetWebWidgetIds returns the WebWidgetIds field if non-nil, zero value otherwise.

### GetWebWidgetIdsOk

`func (o *ListInboxesResponsePayloadInner) GetWebWidgetIdsOk() (*[]interface{}, bool)`

GetWebWidgetIdsOk returns a tuple with the WebWidgetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetIds

`func (o *ListInboxesResponsePayloadInner) SetWebWidgetIds(v []interface{})`

SetWebWidgetIds sets WebWidgetIds field to given value.

### HasWebWidgetIds

`func (o *ListInboxesResponsePayloadInner) HasWebWidgetIds() bool`

HasWebWidgetIds returns a boolean if a field has been set.

### GetWebsiteUrl

`func (o *ListInboxesResponsePayloadInner) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *ListInboxesResponsePayloadInner) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *ListInboxesResponsePayloadInner) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *ListInboxesResponsePayloadInner) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### SetWebsiteUrlNil

`func (o *ListInboxesResponsePayloadInner) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *ListInboxesResponsePayloadInner) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetHmacMandatory

`func (o *ListInboxesResponsePayloadInner) GetHmacMandatory() bool`

GetHmacMandatory returns the HmacMandatory field if non-nil, zero value otherwise.

### GetHmacMandatoryOk

`func (o *ListInboxesResponsePayloadInner) GetHmacMandatoryOk() (*bool, bool)`

GetHmacMandatoryOk returns a tuple with the HmacMandatory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHmacMandatory

`func (o *ListInboxesResponsePayloadInner) SetHmacMandatory(v bool)`

SetHmacMandatory sets HmacMandatory field to given value.

### HasHmacMandatory

`func (o *ListInboxesResponsePayloadInner) HasHmacMandatory() bool`

HasHmacMandatory returns a boolean if a field has been set.

### GetWelcomeTitle

`func (o *ListInboxesResponsePayloadInner) GetWelcomeTitle() string`

GetWelcomeTitle returns the WelcomeTitle field if non-nil, zero value otherwise.

### GetWelcomeTitleOk

`func (o *ListInboxesResponsePayloadInner) GetWelcomeTitleOk() (*string, bool)`

GetWelcomeTitleOk returns a tuple with the WelcomeTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTitle

`func (o *ListInboxesResponsePayloadInner) SetWelcomeTitle(v string)`

SetWelcomeTitle sets WelcomeTitle field to given value.

### HasWelcomeTitle

`func (o *ListInboxesResponsePayloadInner) HasWelcomeTitle() bool`

HasWelcomeTitle returns a boolean if a field has been set.

### SetWelcomeTitleNil

`func (o *ListInboxesResponsePayloadInner) SetWelcomeTitleNil(b bool)`

 SetWelcomeTitleNil sets the value for WelcomeTitle to be an explicit nil

### UnsetWelcomeTitle
`func (o *ListInboxesResponsePayloadInner) UnsetWelcomeTitle()`

UnsetWelcomeTitle ensures that no value is present for WelcomeTitle, not even an explicit nil
### GetWelcomeTagline

`func (o *ListInboxesResponsePayloadInner) GetWelcomeTagline() string`

GetWelcomeTagline returns the WelcomeTagline field if non-nil, zero value otherwise.

### GetWelcomeTaglineOk

`func (o *ListInboxesResponsePayloadInner) GetWelcomeTaglineOk() (*string, bool)`

GetWelcomeTaglineOk returns a tuple with the WelcomeTagline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTagline

`func (o *ListInboxesResponsePayloadInner) SetWelcomeTagline(v string)`

SetWelcomeTagline sets WelcomeTagline field to given value.

### HasWelcomeTagline

`func (o *ListInboxesResponsePayloadInner) HasWelcomeTagline() bool`

HasWelcomeTagline returns a boolean if a field has been set.

### SetWelcomeTaglineNil

`func (o *ListInboxesResponsePayloadInner) SetWelcomeTaglineNil(b bool)`

 SetWelcomeTaglineNil sets the value for WelcomeTagline to be an explicit nil

### UnsetWelcomeTagline
`func (o *ListInboxesResponsePayloadInner) UnsetWelcomeTagline()`

UnsetWelcomeTagline ensures that no value is present for WelcomeTagline, not even an explicit nil
### GetWebWidgetScript

`func (o *ListInboxesResponsePayloadInner) GetWebWidgetScript() string`

GetWebWidgetScript returns the WebWidgetScript field if non-nil, zero value otherwise.

### GetWebWidgetScriptOk

`func (o *ListInboxesResponsePayloadInner) GetWebWidgetScriptOk() (*string, bool)`

GetWebWidgetScriptOk returns a tuple with the WebWidgetScript field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetScript

`func (o *ListInboxesResponsePayloadInner) SetWebWidgetScript(v string)`

SetWebWidgetScript sets WebWidgetScript field to given value.

### HasWebWidgetScript

`func (o *ListInboxesResponsePayloadInner) HasWebWidgetScript() bool`

HasWebWidgetScript returns a boolean if a field has been set.

### SetWebWidgetScriptNil

`func (o *ListInboxesResponsePayloadInner) SetWebWidgetScriptNil(b bool)`

 SetWebWidgetScriptNil sets the value for WebWidgetScript to be an explicit nil

### UnsetWebWidgetScript
`func (o *ListInboxesResponsePayloadInner) UnsetWebWidgetScript()`

UnsetWebWidgetScript ensures that no value is present for WebWidgetScript, not even an explicit nil
### GetWebsiteToken

`func (o *ListInboxesResponsePayloadInner) GetWebsiteToken() string`

GetWebsiteToken returns the WebsiteToken field if non-nil, zero value otherwise.

### GetWebsiteTokenOk

`func (o *ListInboxesResponsePayloadInner) GetWebsiteTokenOk() (*string, bool)`

GetWebsiteTokenOk returns a tuple with the WebsiteToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteToken

`func (o *ListInboxesResponsePayloadInner) SetWebsiteToken(v string)`

SetWebsiteToken sets WebsiteToken field to given value.

### HasWebsiteToken

`func (o *ListInboxesResponsePayloadInner) HasWebsiteToken() bool`

HasWebsiteToken returns a boolean if a field has been set.

### SetWebsiteTokenNil

`func (o *ListInboxesResponsePayloadInner) SetWebsiteTokenNil(b bool)`

 SetWebsiteTokenNil sets the value for WebsiteToken to be an explicit nil

### UnsetWebsiteToken
`func (o *ListInboxesResponsePayloadInner) UnsetWebsiteToken()`

UnsetWebsiteToken ensures that no value is present for WebsiteToken, not even an explicit nil
### GetSelectedFeatureFlags

`func (o *ListInboxesResponsePayloadInner) GetSelectedFeatureFlags() string`

GetSelectedFeatureFlags returns the SelectedFeatureFlags field if non-nil, zero value otherwise.

### GetSelectedFeatureFlagsOk

`func (o *ListInboxesResponsePayloadInner) GetSelectedFeatureFlagsOk() (*string, bool)`

GetSelectedFeatureFlagsOk returns a tuple with the SelectedFeatureFlags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedFeatureFlags

`func (o *ListInboxesResponsePayloadInner) SetSelectedFeatureFlags(v string)`

SetSelectedFeatureFlags sets SelectedFeatureFlags field to given value.

### HasSelectedFeatureFlags

`func (o *ListInboxesResponsePayloadInner) HasSelectedFeatureFlags() bool`

HasSelectedFeatureFlags returns a boolean if a field has been set.

### SetSelectedFeatureFlagsNil

`func (o *ListInboxesResponsePayloadInner) SetSelectedFeatureFlagsNil(b bool)`

 SetSelectedFeatureFlagsNil sets the value for SelectedFeatureFlags to be an explicit nil

### UnsetSelectedFeatureFlags
`func (o *ListInboxesResponsePayloadInner) UnsetSelectedFeatureFlags()`

UnsetSelectedFeatureFlags ensures that no value is present for SelectedFeatureFlags, not even an explicit nil
### GetReplyTime

`func (o *ListInboxesResponsePayloadInner) GetReplyTime() string`

GetReplyTime returns the ReplyTime field if non-nil, zero value otherwise.

### GetReplyTimeOk

`func (o *ListInboxesResponsePayloadInner) GetReplyTimeOk() (*string, bool)`

GetReplyTimeOk returns a tuple with the ReplyTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyTime

`func (o *ListInboxesResponsePayloadInner) SetReplyTime(v string)`

SetReplyTime sets ReplyTime field to given value.

### HasReplyTime

`func (o *ListInboxesResponsePayloadInner) HasReplyTime() bool`

HasReplyTime returns a boolean if a field has been set.

### SetReplyTimeNil

`func (o *ListInboxesResponsePayloadInner) SetReplyTimeNil(b bool)`

 SetReplyTimeNil sets the value for ReplyTime to be an explicit nil

### UnsetReplyTime
`func (o *ListInboxesResponsePayloadInner) UnsetReplyTime()`

UnsetReplyTime ensures that no value is present for ReplyTime, not even an explicit nil
### GetMessagingServiceSid

`func (o *ListInboxesResponsePayloadInner) GetMessagingServiceSid() string`

GetMessagingServiceSid returns the MessagingServiceSid field if non-nil, zero value otherwise.

### GetMessagingServiceSidOk

`func (o *ListInboxesResponsePayloadInner) GetMessagingServiceSidOk() (*string, bool)`

GetMessagingServiceSidOk returns a tuple with the MessagingServiceSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServiceSid

`func (o *ListInboxesResponsePayloadInner) SetMessagingServiceSid(v string)`

SetMessagingServiceSid sets MessagingServiceSid field to given value.

### HasMessagingServiceSid

`func (o *ListInboxesResponsePayloadInner) HasMessagingServiceSid() bool`

HasMessagingServiceSid returns a boolean if a field has been set.

### SetMessagingServiceSidNil

`func (o *ListInboxesResponsePayloadInner) SetMessagingServiceSidNil(b bool)`

 SetMessagingServiceSidNil sets the value for MessagingServiceSid to be an explicit nil

### UnsetMessagingServiceSid
`func (o *ListInboxesResponsePayloadInner) UnsetMessagingServiceSid()`

UnsetMessagingServiceSid ensures that no value is present for MessagingServiceSid, not even an explicit nil
### GetPhoneNumber

`func (o *ListInboxesResponsePayloadInner) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *ListInboxesResponsePayloadInner) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *ListInboxesResponsePayloadInner) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *ListInboxesResponsePayloadInner) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *ListInboxesResponsePayloadInner) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *ListInboxesResponsePayloadInner) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetWebhookUrl

`func (o *ListInboxesResponsePayloadInner) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *ListInboxesResponsePayloadInner) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *ListInboxesResponsePayloadInner) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.

### HasWebhookUrl

`func (o *ListInboxesResponsePayloadInner) HasWebhookUrl() bool`

HasWebhookUrl returns a boolean if a field has been set.

### GetInboxIdentifier

`func (o *ListInboxesResponsePayloadInner) GetInboxIdentifier() string`

GetInboxIdentifier returns the InboxIdentifier field if non-nil, zero value otherwise.

### GetInboxIdentifierOk

`func (o *ListInboxesResponsePayloadInner) GetInboxIdentifierOk() (*string, bool)`

GetInboxIdentifierOk returns a tuple with the InboxIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxIdentifier

`func (o *ListInboxesResponsePayloadInner) SetInboxIdentifier(v string)`

SetInboxIdentifier sets InboxIdentifier field to given value.

### HasInboxIdentifier

`func (o *ListInboxesResponsePayloadInner) HasInboxIdentifier() bool`

HasInboxIdentifier returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *ListInboxesResponsePayloadInner) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListInboxesResponsePayloadInner) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListInboxesResponsePayloadInner) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListInboxesResponsePayloadInner) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetProvider

`func (o *ListInboxesResponsePayloadInner) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *ListInboxesResponsePayloadInner) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *ListInboxesResponsePayloadInner) SetProvider(v string)`

SetProvider sets Provider field to given value.

### HasProvider

`func (o *ListInboxesResponsePayloadInner) HasProvider() bool`

HasProvider returns a boolean if a field has been set.

### SetProviderNil

`func (o *ListInboxesResponsePayloadInner) SetProviderNil(b bool)`

 SetProviderNil sets the value for Provider to be an explicit nil

### UnsetProvider
`func (o *ListInboxesResponsePayloadInner) UnsetProvider()`

UnsetProvider ensures that no value is present for Provider, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


