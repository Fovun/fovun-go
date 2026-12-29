# Inbox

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

### NewInbox

`func NewInbox() *Inbox`

NewInbox instantiates a new Inbox object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInboxWithDefaults

`func NewInboxWithDefaults() *Inbox`

NewInboxWithDefaults instantiates a new Inbox object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Inbox) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Inbox) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Inbox) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *Inbox) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *Inbox) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *Inbox) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *Inbox) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *Inbox) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetChannelId

`func (o *Inbox) GetChannelId() int32`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *Inbox) GetChannelIdOk() (*int32, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *Inbox) SetChannelId(v int32)`

SetChannelId sets ChannelId field to given value.

### HasChannelId

`func (o *Inbox) HasChannelId() bool`

HasChannelId returns a boolean if a field has been set.

### GetName

`func (o *Inbox) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Inbox) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Inbox) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *Inbox) HasName() bool`

HasName returns a boolean if a field has been set.

### GetChannelType

`func (o *Inbox) GetChannelType() string`

GetChannelType returns the ChannelType field if non-nil, zero value otherwise.

### GetChannelTypeOk

`func (o *Inbox) GetChannelTypeOk() (*string, bool)`

GetChannelTypeOk returns a tuple with the ChannelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelType

`func (o *Inbox) SetChannelType(v string)`

SetChannelType sets ChannelType field to given value.

### HasChannelType

`func (o *Inbox) HasChannelType() bool`

HasChannelType returns a boolean if a field has been set.

### GetContactLink

`func (o *Inbox) GetContactLink() string`

GetContactLink returns the ContactLink field if non-nil, zero value otherwise.

### GetContactLinkOk

`func (o *Inbox) GetContactLinkOk() (*string, bool)`

GetContactLinkOk returns a tuple with the ContactLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactLink

`func (o *Inbox) SetContactLink(v string)`

SetContactLink sets ContactLink field to given value.

### HasContactLink

`func (o *Inbox) HasContactLink() bool`

HasContactLink returns a boolean if a field has been set.

### SetContactLinkNil

`func (o *Inbox) SetContactLinkNil(b bool)`

 SetContactLinkNil sets the value for ContactLink to be an explicit nil

### UnsetContactLink
`func (o *Inbox) UnsetContactLink()`

UnsetContactLink ensures that no value is present for ContactLink, not even an explicit nil
### GetGreetingEnabled

`func (o *Inbox) GetGreetingEnabled() bool`

GetGreetingEnabled returns the GreetingEnabled field if non-nil, zero value otherwise.

### GetGreetingEnabledOk

`func (o *Inbox) GetGreetingEnabledOk() (*bool, bool)`

GetGreetingEnabledOk returns a tuple with the GreetingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingEnabled

`func (o *Inbox) SetGreetingEnabled(v bool)`

SetGreetingEnabled sets GreetingEnabled field to given value.

### HasGreetingEnabled

`func (o *Inbox) HasGreetingEnabled() bool`

HasGreetingEnabled returns a boolean if a field has been set.

### GetGreetingMessage

`func (o *Inbox) GetGreetingMessage() string`

GetGreetingMessage returns the GreetingMessage field if non-nil, zero value otherwise.

### GetGreetingMessageOk

`func (o *Inbox) GetGreetingMessageOk() (*string, bool)`

GetGreetingMessageOk returns a tuple with the GreetingMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingMessage

`func (o *Inbox) SetGreetingMessage(v string)`

SetGreetingMessage sets GreetingMessage field to given value.

### HasGreetingMessage

`func (o *Inbox) HasGreetingMessage() bool`

HasGreetingMessage returns a boolean if a field has been set.

### SetGreetingMessageNil

`func (o *Inbox) SetGreetingMessageNil(b bool)`

 SetGreetingMessageNil sets the value for GreetingMessage to be an explicit nil

### UnsetGreetingMessage
`func (o *Inbox) UnsetGreetingMessage()`

UnsetGreetingMessage ensures that no value is present for GreetingMessage, not even an explicit nil
### GetWorkingHoursEnabled

`func (o *Inbox) GetWorkingHoursEnabled() bool`

GetWorkingHoursEnabled returns the WorkingHoursEnabled field if non-nil, zero value otherwise.

### GetWorkingHoursEnabledOk

`func (o *Inbox) GetWorkingHoursEnabledOk() (*bool, bool)`

GetWorkingHoursEnabledOk returns a tuple with the WorkingHoursEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHoursEnabled

`func (o *Inbox) SetWorkingHoursEnabled(v bool)`

SetWorkingHoursEnabled sets WorkingHoursEnabled field to given value.

### HasWorkingHoursEnabled

`func (o *Inbox) HasWorkingHoursEnabled() bool`

HasWorkingHoursEnabled returns a boolean if a field has been set.

### GetEnableEmailCollect

`func (o *Inbox) GetEnableEmailCollect() bool`

GetEnableEmailCollect returns the EnableEmailCollect field if non-nil, zero value otherwise.

### GetEnableEmailCollectOk

`func (o *Inbox) GetEnableEmailCollectOk() (*bool, bool)`

GetEnableEmailCollectOk returns a tuple with the EnableEmailCollect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableEmailCollect

`func (o *Inbox) SetEnableEmailCollect(v bool)`

SetEnableEmailCollect sets EnableEmailCollect field to given value.

### HasEnableEmailCollect

`func (o *Inbox) HasEnableEmailCollect() bool`

HasEnableEmailCollect returns a boolean if a field has been set.

### GetCsatSurveyEnabled

`func (o *Inbox) GetCsatSurveyEnabled() bool`

GetCsatSurveyEnabled returns the CsatSurveyEnabled field if non-nil, zero value otherwise.

### GetCsatSurveyEnabledOk

`func (o *Inbox) GetCsatSurveyEnabledOk() (*bool, bool)`

GetCsatSurveyEnabledOk returns a tuple with the CsatSurveyEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatSurveyEnabled

`func (o *Inbox) SetCsatSurveyEnabled(v bool)`

SetCsatSurveyEnabled sets CsatSurveyEnabled field to given value.

### HasCsatSurveyEnabled

`func (o *Inbox) HasCsatSurveyEnabled() bool`

HasCsatSurveyEnabled returns a boolean if a field has been set.

### GetCsatConfig

`func (o *Inbox) GetCsatConfig() map[string]interface{}`

GetCsatConfig returns the CsatConfig field if non-nil, zero value otherwise.

### GetCsatConfigOk

`func (o *Inbox) GetCsatConfigOk() (*map[string]interface{}, bool)`

GetCsatConfigOk returns a tuple with the CsatConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatConfig

`func (o *Inbox) SetCsatConfig(v map[string]interface{})`

SetCsatConfig sets CsatConfig field to given value.

### HasCsatConfig

`func (o *Inbox) HasCsatConfig() bool`

HasCsatConfig returns a boolean if a field has been set.

### GetEnableAutoAssignment

`func (o *Inbox) GetEnableAutoAssignment() bool`

GetEnableAutoAssignment returns the EnableAutoAssignment field if non-nil, zero value otherwise.

### GetEnableAutoAssignmentOk

`func (o *Inbox) GetEnableAutoAssignmentOk() (*bool, bool)`

GetEnableAutoAssignmentOk returns a tuple with the EnableAutoAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAutoAssignment

`func (o *Inbox) SetEnableAutoAssignment(v bool)`

SetEnableAutoAssignment sets EnableAutoAssignment field to given value.

### HasEnableAutoAssignment

`func (o *Inbox) HasEnableAutoAssignment() bool`

HasEnableAutoAssignment returns a boolean if a field has been set.

### GetAutoAssignmentConfig

`func (o *Inbox) GetAutoAssignmentConfig() map[string]interface{}`

GetAutoAssignmentConfig returns the AutoAssignmentConfig field if non-nil, zero value otherwise.

### GetAutoAssignmentConfigOk

`func (o *Inbox) GetAutoAssignmentConfigOk() (*map[string]interface{}, bool)`

GetAutoAssignmentConfigOk returns a tuple with the AutoAssignmentConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoAssignmentConfig

`func (o *Inbox) SetAutoAssignmentConfig(v map[string]interface{})`

SetAutoAssignmentConfig sets AutoAssignmentConfig field to given value.

### HasAutoAssignmentConfig

`func (o *Inbox) HasAutoAssignmentConfig() bool`

HasAutoAssignmentConfig returns a boolean if a field has been set.

### GetOutOfOfficeMessage

`func (o *Inbox) GetOutOfOfficeMessage() string`

GetOutOfOfficeMessage returns the OutOfOfficeMessage field if non-nil, zero value otherwise.

### GetOutOfOfficeMessageOk

`func (o *Inbox) GetOutOfOfficeMessageOk() (*string, bool)`

GetOutOfOfficeMessageOk returns a tuple with the OutOfOfficeMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfOfficeMessage

`func (o *Inbox) SetOutOfOfficeMessage(v string)`

SetOutOfOfficeMessage sets OutOfOfficeMessage field to given value.

### HasOutOfOfficeMessage

`func (o *Inbox) HasOutOfOfficeMessage() bool`

HasOutOfOfficeMessage returns a boolean if a field has been set.

### SetOutOfOfficeMessageNil

`func (o *Inbox) SetOutOfOfficeMessageNil(b bool)`

 SetOutOfOfficeMessageNil sets the value for OutOfOfficeMessage to be an explicit nil

### UnsetOutOfOfficeMessage
`func (o *Inbox) UnsetOutOfOfficeMessage()`

UnsetOutOfOfficeMessage ensures that no value is present for OutOfOfficeMessage, not even an explicit nil
### GetWorkingHours

`func (o *Inbox) GetWorkingHours() []CampaignInboxWorkingHoursInner`

GetWorkingHours returns the WorkingHours field if non-nil, zero value otherwise.

### GetWorkingHoursOk

`func (o *Inbox) GetWorkingHoursOk() (*[]CampaignInboxWorkingHoursInner, bool)`

GetWorkingHoursOk returns a tuple with the WorkingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHours

`func (o *Inbox) SetWorkingHours(v []CampaignInboxWorkingHoursInner)`

SetWorkingHours sets WorkingHours field to given value.

### HasWorkingHours

`func (o *Inbox) HasWorkingHours() bool`

HasWorkingHours returns a boolean if a field has been set.

### GetTimezone

`func (o *Inbox) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *Inbox) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *Inbox) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *Inbox) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetCallbackWebhookUrl

`func (o *Inbox) GetCallbackWebhookUrl() string`

GetCallbackWebhookUrl returns the CallbackWebhookUrl field if non-nil, zero value otherwise.

### GetCallbackWebhookUrlOk

`func (o *Inbox) GetCallbackWebhookUrlOk() (*string, bool)`

GetCallbackWebhookUrlOk returns a tuple with the CallbackWebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackWebhookUrl

`func (o *Inbox) SetCallbackWebhookUrl(v string)`

SetCallbackWebhookUrl sets CallbackWebhookUrl field to given value.

### HasCallbackWebhookUrl

`func (o *Inbox) HasCallbackWebhookUrl() bool`

HasCallbackWebhookUrl returns a boolean if a field has been set.

### SetCallbackWebhookUrlNil

`func (o *Inbox) SetCallbackWebhookUrlNil(b bool)`

 SetCallbackWebhookUrlNil sets the value for CallbackWebhookUrl to be an explicit nil

### UnsetCallbackWebhookUrl
`func (o *Inbox) UnsetCallbackWebhookUrl()`

UnsetCallbackWebhookUrl ensures that no value is present for CallbackWebhookUrl, not even an explicit nil
### GetAllowMessagesAfterResolved

`func (o *Inbox) GetAllowMessagesAfterResolved() bool`

GetAllowMessagesAfterResolved returns the AllowMessagesAfterResolved field if non-nil, zero value otherwise.

### GetAllowMessagesAfterResolvedOk

`func (o *Inbox) GetAllowMessagesAfterResolvedOk() (*bool, bool)`

GetAllowMessagesAfterResolvedOk returns a tuple with the AllowMessagesAfterResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowMessagesAfterResolved

`func (o *Inbox) SetAllowMessagesAfterResolved(v bool)`

SetAllowMessagesAfterResolved sets AllowMessagesAfterResolved field to given value.

### HasAllowMessagesAfterResolved

`func (o *Inbox) HasAllowMessagesAfterResolved() bool`

HasAllowMessagesAfterResolved returns a boolean if a field has been set.

### GetLockToSingleConversation

`func (o *Inbox) GetLockToSingleConversation() bool`

GetLockToSingleConversation returns the LockToSingleConversation field if non-nil, zero value otherwise.

### GetLockToSingleConversationOk

`func (o *Inbox) GetLockToSingleConversationOk() (*bool, bool)`

GetLockToSingleConversationOk returns a tuple with the LockToSingleConversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockToSingleConversation

`func (o *Inbox) SetLockToSingleConversation(v bool)`

SetLockToSingleConversation sets LockToSingleConversation field to given value.

### HasLockToSingleConversation

`func (o *Inbox) HasLockToSingleConversation() bool`

HasLockToSingleConversation returns a boolean if a field has been set.

### GetSenderNameType

`func (o *Inbox) GetSenderNameType() string`

GetSenderNameType returns the SenderNameType field if non-nil, zero value otherwise.

### GetSenderNameTypeOk

`func (o *Inbox) GetSenderNameTypeOk() (*string, bool)`

GetSenderNameTypeOk returns a tuple with the SenderNameType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderNameType

`func (o *Inbox) SetSenderNameType(v string)`

SetSenderNameType sets SenderNameType field to given value.

### HasSenderNameType

`func (o *Inbox) HasSenderNameType() bool`

HasSenderNameType returns a boolean if a field has been set.

### GetBusinessName

`func (o *Inbox) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *Inbox) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *Inbox) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *Inbox) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.

### SetBusinessNameNil

`func (o *Inbox) SetBusinessNameNil(b bool)`

 SetBusinessNameNil sets the value for BusinessName to be an explicit nil

### UnsetBusinessName
`func (o *Inbox) UnsetBusinessName()`

UnsetBusinessName ensures that no value is present for BusinessName, not even an explicit nil
### GetWidgetColor

`func (o *Inbox) GetWidgetColor() string`

GetWidgetColor returns the WidgetColor field if non-nil, zero value otherwise.

### GetWidgetColorOk

`func (o *Inbox) GetWidgetColorOk() (*string, bool)`

GetWidgetColorOk returns a tuple with the WidgetColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetColor

`func (o *Inbox) SetWidgetColor(v string)`

SetWidgetColor sets WidgetColor field to given value.

### HasWidgetColor

`func (o *Inbox) HasWidgetColor() bool`

HasWidgetColor returns a boolean if a field has been set.

### SetWidgetColorNil

`func (o *Inbox) SetWidgetColorNil(b bool)`

 SetWidgetColorNil sets the value for WidgetColor to be an explicit nil

### UnsetWidgetColor
`func (o *Inbox) UnsetWidgetColor()`

UnsetWidgetColor ensures that no value is present for WidgetColor, not even an explicit nil
### GetWidgetStyle

`func (o *Inbox) GetWidgetStyle() string`

GetWidgetStyle returns the WidgetStyle field if non-nil, zero value otherwise.

### GetWidgetStyleOk

`func (o *Inbox) GetWidgetStyleOk() (*string, bool)`

GetWidgetStyleOk returns a tuple with the WidgetStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetStyle

`func (o *Inbox) SetWidgetStyle(v string)`

SetWidgetStyle sets WidgetStyle field to given value.

### HasWidgetStyle

`func (o *Inbox) HasWidgetStyle() bool`

HasWidgetStyle returns a boolean if a field has been set.

### SetWidgetStyleNil

`func (o *Inbox) SetWidgetStyleNil(b bool)`

 SetWidgetStyleNil sets the value for WidgetStyle to be an explicit nil

### UnsetWidgetStyle
`func (o *Inbox) UnsetWidgetStyle()`

UnsetWidgetStyle ensures that no value is present for WidgetStyle, not even an explicit nil
### GetContactChannels

`func (o *Inbox) GetContactChannels() string`

GetContactChannels returns the ContactChannels field if non-nil, zero value otherwise.

### GetContactChannelsOk

`func (o *Inbox) GetContactChannelsOk() (*string, bool)`

GetContactChannelsOk returns a tuple with the ContactChannels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactChannels

`func (o *Inbox) SetContactChannels(v string)`

SetContactChannels sets ContactChannels field to given value.

### HasContactChannels

`func (o *Inbox) HasContactChannels() bool`

HasContactChannels returns a boolean if a field has been set.

### SetContactChannelsNil

`func (o *Inbox) SetContactChannelsNil(b bool)`

 SetContactChannelsNil sets the value for ContactChannels to be an explicit nil

### UnsetContactChannels
`func (o *Inbox) UnsetContactChannels()`

UnsetContactChannels ensures that no value is present for ContactChannels, not even an explicit nil
### GetLauncherSettings

`func (o *Inbox) GetLauncherSettings() string`

GetLauncherSettings returns the LauncherSettings field if non-nil, zero value otherwise.

### GetLauncherSettingsOk

`func (o *Inbox) GetLauncherSettingsOk() (*string, bool)`

GetLauncherSettingsOk returns a tuple with the LauncherSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLauncherSettings

`func (o *Inbox) SetLauncherSettings(v string)`

SetLauncherSettings sets LauncherSettings field to given value.

### HasLauncherSettings

`func (o *Inbox) HasLauncherSettings() bool`

HasLauncherSettings returns a boolean if a field has been set.

### SetLauncherSettingsNil

`func (o *Inbox) SetLauncherSettingsNil(b bool)`

 SetLauncherSettingsNil sets the value for LauncherSettings to be an explicit nil

### UnsetLauncherSettings
`func (o *Inbox) UnsetLauncherSettings()`

UnsetLauncherSettings ensures that no value is present for LauncherSettings, not even an explicit nil
### GetWebWidgetIds

`func (o *Inbox) GetWebWidgetIds() []interface{}`

GetWebWidgetIds returns the WebWidgetIds field if non-nil, zero value otherwise.

### GetWebWidgetIdsOk

`func (o *Inbox) GetWebWidgetIdsOk() (*[]interface{}, bool)`

GetWebWidgetIdsOk returns a tuple with the WebWidgetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetIds

`func (o *Inbox) SetWebWidgetIds(v []interface{})`

SetWebWidgetIds sets WebWidgetIds field to given value.

### HasWebWidgetIds

`func (o *Inbox) HasWebWidgetIds() bool`

HasWebWidgetIds returns a boolean if a field has been set.

### GetWebsiteUrl

`func (o *Inbox) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *Inbox) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *Inbox) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *Inbox) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### SetWebsiteUrlNil

`func (o *Inbox) SetWebsiteUrlNil(b bool)`

 SetWebsiteUrlNil sets the value for WebsiteUrl to be an explicit nil

### UnsetWebsiteUrl
`func (o *Inbox) UnsetWebsiteUrl()`

UnsetWebsiteUrl ensures that no value is present for WebsiteUrl, not even an explicit nil
### GetHmacMandatory

`func (o *Inbox) GetHmacMandatory() bool`

GetHmacMandatory returns the HmacMandatory field if non-nil, zero value otherwise.

### GetHmacMandatoryOk

`func (o *Inbox) GetHmacMandatoryOk() (*bool, bool)`

GetHmacMandatoryOk returns a tuple with the HmacMandatory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHmacMandatory

`func (o *Inbox) SetHmacMandatory(v bool)`

SetHmacMandatory sets HmacMandatory field to given value.

### HasHmacMandatory

`func (o *Inbox) HasHmacMandatory() bool`

HasHmacMandatory returns a boolean if a field has been set.

### GetWelcomeTitle

`func (o *Inbox) GetWelcomeTitle() string`

GetWelcomeTitle returns the WelcomeTitle field if non-nil, zero value otherwise.

### GetWelcomeTitleOk

`func (o *Inbox) GetWelcomeTitleOk() (*string, bool)`

GetWelcomeTitleOk returns a tuple with the WelcomeTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTitle

`func (o *Inbox) SetWelcomeTitle(v string)`

SetWelcomeTitle sets WelcomeTitle field to given value.

### HasWelcomeTitle

`func (o *Inbox) HasWelcomeTitle() bool`

HasWelcomeTitle returns a boolean if a field has been set.

### SetWelcomeTitleNil

`func (o *Inbox) SetWelcomeTitleNil(b bool)`

 SetWelcomeTitleNil sets the value for WelcomeTitle to be an explicit nil

### UnsetWelcomeTitle
`func (o *Inbox) UnsetWelcomeTitle()`

UnsetWelcomeTitle ensures that no value is present for WelcomeTitle, not even an explicit nil
### GetWelcomeTagline

`func (o *Inbox) GetWelcomeTagline() string`

GetWelcomeTagline returns the WelcomeTagline field if non-nil, zero value otherwise.

### GetWelcomeTaglineOk

`func (o *Inbox) GetWelcomeTaglineOk() (*string, bool)`

GetWelcomeTaglineOk returns a tuple with the WelcomeTagline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTagline

`func (o *Inbox) SetWelcomeTagline(v string)`

SetWelcomeTagline sets WelcomeTagline field to given value.

### HasWelcomeTagline

`func (o *Inbox) HasWelcomeTagline() bool`

HasWelcomeTagline returns a boolean if a field has been set.

### SetWelcomeTaglineNil

`func (o *Inbox) SetWelcomeTaglineNil(b bool)`

 SetWelcomeTaglineNil sets the value for WelcomeTagline to be an explicit nil

### UnsetWelcomeTagline
`func (o *Inbox) UnsetWelcomeTagline()`

UnsetWelcomeTagline ensures that no value is present for WelcomeTagline, not even an explicit nil
### GetWebWidgetScript

`func (o *Inbox) GetWebWidgetScript() string`

GetWebWidgetScript returns the WebWidgetScript field if non-nil, zero value otherwise.

### GetWebWidgetScriptOk

`func (o *Inbox) GetWebWidgetScriptOk() (*string, bool)`

GetWebWidgetScriptOk returns a tuple with the WebWidgetScript field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetScript

`func (o *Inbox) SetWebWidgetScript(v string)`

SetWebWidgetScript sets WebWidgetScript field to given value.

### HasWebWidgetScript

`func (o *Inbox) HasWebWidgetScript() bool`

HasWebWidgetScript returns a boolean if a field has been set.

### SetWebWidgetScriptNil

`func (o *Inbox) SetWebWidgetScriptNil(b bool)`

 SetWebWidgetScriptNil sets the value for WebWidgetScript to be an explicit nil

### UnsetWebWidgetScript
`func (o *Inbox) UnsetWebWidgetScript()`

UnsetWebWidgetScript ensures that no value is present for WebWidgetScript, not even an explicit nil
### GetWebsiteToken

`func (o *Inbox) GetWebsiteToken() string`

GetWebsiteToken returns the WebsiteToken field if non-nil, zero value otherwise.

### GetWebsiteTokenOk

`func (o *Inbox) GetWebsiteTokenOk() (*string, bool)`

GetWebsiteTokenOk returns a tuple with the WebsiteToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteToken

`func (o *Inbox) SetWebsiteToken(v string)`

SetWebsiteToken sets WebsiteToken field to given value.

### HasWebsiteToken

`func (o *Inbox) HasWebsiteToken() bool`

HasWebsiteToken returns a boolean if a field has been set.

### SetWebsiteTokenNil

`func (o *Inbox) SetWebsiteTokenNil(b bool)`

 SetWebsiteTokenNil sets the value for WebsiteToken to be an explicit nil

### UnsetWebsiteToken
`func (o *Inbox) UnsetWebsiteToken()`

UnsetWebsiteToken ensures that no value is present for WebsiteToken, not even an explicit nil
### GetSelectedFeatureFlags

`func (o *Inbox) GetSelectedFeatureFlags() string`

GetSelectedFeatureFlags returns the SelectedFeatureFlags field if non-nil, zero value otherwise.

### GetSelectedFeatureFlagsOk

`func (o *Inbox) GetSelectedFeatureFlagsOk() (*string, bool)`

GetSelectedFeatureFlagsOk returns a tuple with the SelectedFeatureFlags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedFeatureFlags

`func (o *Inbox) SetSelectedFeatureFlags(v string)`

SetSelectedFeatureFlags sets SelectedFeatureFlags field to given value.

### HasSelectedFeatureFlags

`func (o *Inbox) HasSelectedFeatureFlags() bool`

HasSelectedFeatureFlags returns a boolean if a field has been set.

### SetSelectedFeatureFlagsNil

`func (o *Inbox) SetSelectedFeatureFlagsNil(b bool)`

 SetSelectedFeatureFlagsNil sets the value for SelectedFeatureFlags to be an explicit nil

### UnsetSelectedFeatureFlags
`func (o *Inbox) UnsetSelectedFeatureFlags()`

UnsetSelectedFeatureFlags ensures that no value is present for SelectedFeatureFlags, not even an explicit nil
### GetReplyTime

`func (o *Inbox) GetReplyTime() string`

GetReplyTime returns the ReplyTime field if non-nil, zero value otherwise.

### GetReplyTimeOk

`func (o *Inbox) GetReplyTimeOk() (*string, bool)`

GetReplyTimeOk returns a tuple with the ReplyTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyTime

`func (o *Inbox) SetReplyTime(v string)`

SetReplyTime sets ReplyTime field to given value.

### HasReplyTime

`func (o *Inbox) HasReplyTime() bool`

HasReplyTime returns a boolean if a field has been set.

### SetReplyTimeNil

`func (o *Inbox) SetReplyTimeNil(b bool)`

 SetReplyTimeNil sets the value for ReplyTime to be an explicit nil

### UnsetReplyTime
`func (o *Inbox) UnsetReplyTime()`

UnsetReplyTime ensures that no value is present for ReplyTime, not even an explicit nil
### GetMessagingServiceSid

`func (o *Inbox) GetMessagingServiceSid() string`

GetMessagingServiceSid returns the MessagingServiceSid field if non-nil, zero value otherwise.

### GetMessagingServiceSidOk

`func (o *Inbox) GetMessagingServiceSidOk() (*string, bool)`

GetMessagingServiceSidOk returns a tuple with the MessagingServiceSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServiceSid

`func (o *Inbox) SetMessagingServiceSid(v string)`

SetMessagingServiceSid sets MessagingServiceSid field to given value.

### HasMessagingServiceSid

`func (o *Inbox) HasMessagingServiceSid() bool`

HasMessagingServiceSid returns a boolean if a field has been set.

### SetMessagingServiceSidNil

`func (o *Inbox) SetMessagingServiceSidNil(b bool)`

 SetMessagingServiceSidNil sets the value for MessagingServiceSid to be an explicit nil

### UnsetMessagingServiceSid
`func (o *Inbox) UnsetMessagingServiceSid()`

UnsetMessagingServiceSid ensures that no value is present for MessagingServiceSid, not even an explicit nil
### GetPhoneNumber

`func (o *Inbox) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *Inbox) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *Inbox) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *Inbox) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *Inbox) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *Inbox) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetWebhookUrl

`func (o *Inbox) GetWebhookUrl() string`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *Inbox) GetWebhookUrlOk() (*string, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *Inbox) SetWebhookUrl(v string)`

SetWebhookUrl sets WebhookUrl field to given value.

### HasWebhookUrl

`func (o *Inbox) HasWebhookUrl() bool`

HasWebhookUrl returns a boolean if a field has been set.

### GetInboxIdentifier

`func (o *Inbox) GetInboxIdentifier() string`

GetInboxIdentifier returns the InboxIdentifier field if non-nil, zero value otherwise.

### GetInboxIdentifierOk

`func (o *Inbox) GetInboxIdentifierOk() (*string, bool)`

GetInboxIdentifierOk returns a tuple with the InboxIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInboxIdentifier

`func (o *Inbox) SetInboxIdentifier(v string)`

SetInboxIdentifier sets InboxIdentifier field to given value.

### HasInboxIdentifier

`func (o *Inbox) HasInboxIdentifier() bool`

HasInboxIdentifier returns a boolean if a field has been set.

### GetAdditionalAttributes

`func (o *Inbox) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *Inbox) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *Inbox) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *Inbox) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetProvider

`func (o *Inbox) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *Inbox) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *Inbox) SetProvider(v string)`

SetProvider sets Provider field to given value.

### HasProvider

`func (o *Inbox) HasProvider() bool`

HasProvider returns a boolean if a field has been set.

### SetProviderNil

`func (o *Inbox) SetProviderNil(b bool)`

 SetProviderNil sets the value for Provider to be an explicit nil

### UnsetProvider
`func (o *Inbox) UnsetProvider()`

UnsetProvider ensures that no value is present for Provider, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


