# CampaignInbox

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
**WidgetColor** | Pointer to **string** |  | [optional] 
**WidgetStyle** | Pointer to **string** |  | [optional] 
**ContactChannels** | Pointer to **[]interface{}** |  | [optional] 
**LauncherSettings** | Pointer to **map[string]interface{}** |  | [optional] 
**WebsiteUrl** | Pointer to **string** |  | [optional] 
**HmacMandatory** | Pointer to **bool** |  | [optional] 
**WelcomeTitle** | Pointer to **NullableString** |  | [optional] 
**WelcomeTagline** | Pointer to **NullableString** |  | [optional] 
**WebWidgetScript** | Pointer to **string** |  | [optional] 
**WebsiteToken** | Pointer to **string** |  | [optional] 
**SelectedFeatureFlags** | Pointer to **[]string** |  | [optional] 
**ReplyTime** | Pointer to **string** |  | [optional] 
**PreChatFormEnabled** | Pointer to **bool** |  | [optional] 
**PreChatFormOptions** | Pointer to [**CampaignInboxPreChatFormOptions**](CampaignInboxPreChatFormOptions.md) |  | [optional] 
**ContinuityViaEmail** | Pointer to **bool** |  | [optional] 
**EnableInitialMessage** | Pointer to **bool** |  | [optional] 
**InitialMessageText** | Pointer to **NullableString** |  | [optional] 
**InitialMessageButtons** | Pointer to **[]interface{}** |  | [optional] 
**MessagingServiceSid** | Pointer to **NullableString** |  | [optional] 
**PhoneNumber** | Pointer to **NullableString** |  | [optional] 
**Provider** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewCampaignInbox

`func NewCampaignInbox() *CampaignInbox`

NewCampaignInbox instantiates a new CampaignInbox object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCampaignInboxWithDefaults

`func NewCampaignInboxWithDefaults() *CampaignInbox`

NewCampaignInboxWithDefaults instantiates a new CampaignInbox object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CampaignInbox) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CampaignInbox) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CampaignInbox) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CampaignInbox) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *CampaignInbox) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *CampaignInbox) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *CampaignInbox) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *CampaignInbox) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetChannelId

`func (o *CampaignInbox) GetChannelId() int32`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *CampaignInbox) GetChannelIdOk() (*int32, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *CampaignInbox) SetChannelId(v int32)`

SetChannelId sets ChannelId field to given value.

### HasChannelId

`func (o *CampaignInbox) HasChannelId() bool`

HasChannelId returns a boolean if a field has been set.

### GetName

`func (o *CampaignInbox) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CampaignInbox) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CampaignInbox) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CampaignInbox) HasName() bool`

HasName returns a boolean if a field has been set.

### GetChannelType

`func (o *CampaignInbox) GetChannelType() string`

GetChannelType returns the ChannelType field if non-nil, zero value otherwise.

### GetChannelTypeOk

`func (o *CampaignInbox) GetChannelTypeOk() (*string, bool)`

GetChannelTypeOk returns a tuple with the ChannelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelType

`func (o *CampaignInbox) SetChannelType(v string)`

SetChannelType sets ChannelType field to given value.

### HasChannelType

`func (o *CampaignInbox) HasChannelType() bool`

HasChannelType returns a boolean if a field has been set.

### GetContactLink

`func (o *CampaignInbox) GetContactLink() string`

GetContactLink returns the ContactLink field if non-nil, zero value otherwise.

### GetContactLinkOk

`func (o *CampaignInbox) GetContactLinkOk() (*string, bool)`

GetContactLinkOk returns a tuple with the ContactLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactLink

`func (o *CampaignInbox) SetContactLink(v string)`

SetContactLink sets ContactLink field to given value.

### HasContactLink

`func (o *CampaignInbox) HasContactLink() bool`

HasContactLink returns a boolean if a field has been set.

### SetContactLinkNil

`func (o *CampaignInbox) SetContactLinkNil(b bool)`

 SetContactLinkNil sets the value for ContactLink to be an explicit nil

### UnsetContactLink
`func (o *CampaignInbox) UnsetContactLink()`

UnsetContactLink ensures that no value is present for ContactLink, not even an explicit nil
### GetGreetingEnabled

`func (o *CampaignInbox) GetGreetingEnabled() bool`

GetGreetingEnabled returns the GreetingEnabled field if non-nil, zero value otherwise.

### GetGreetingEnabledOk

`func (o *CampaignInbox) GetGreetingEnabledOk() (*bool, bool)`

GetGreetingEnabledOk returns a tuple with the GreetingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingEnabled

`func (o *CampaignInbox) SetGreetingEnabled(v bool)`

SetGreetingEnabled sets GreetingEnabled field to given value.

### HasGreetingEnabled

`func (o *CampaignInbox) HasGreetingEnabled() bool`

HasGreetingEnabled returns a boolean if a field has been set.

### GetGreetingMessage

`func (o *CampaignInbox) GetGreetingMessage() string`

GetGreetingMessage returns the GreetingMessage field if non-nil, zero value otherwise.

### GetGreetingMessageOk

`func (o *CampaignInbox) GetGreetingMessageOk() (*string, bool)`

GetGreetingMessageOk returns a tuple with the GreetingMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingMessage

`func (o *CampaignInbox) SetGreetingMessage(v string)`

SetGreetingMessage sets GreetingMessage field to given value.

### HasGreetingMessage

`func (o *CampaignInbox) HasGreetingMessage() bool`

HasGreetingMessage returns a boolean if a field has been set.

### SetGreetingMessageNil

`func (o *CampaignInbox) SetGreetingMessageNil(b bool)`

 SetGreetingMessageNil sets the value for GreetingMessage to be an explicit nil

### UnsetGreetingMessage
`func (o *CampaignInbox) UnsetGreetingMessage()`

UnsetGreetingMessage ensures that no value is present for GreetingMessage, not even an explicit nil
### GetWorkingHoursEnabled

`func (o *CampaignInbox) GetWorkingHoursEnabled() bool`

GetWorkingHoursEnabled returns the WorkingHoursEnabled field if non-nil, zero value otherwise.

### GetWorkingHoursEnabledOk

`func (o *CampaignInbox) GetWorkingHoursEnabledOk() (*bool, bool)`

GetWorkingHoursEnabledOk returns a tuple with the WorkingHoursEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHoursEnabled

`func (o *CampaignInbox) SetWorkingHoursEnabled(v bool)`

SetWorkingHoursEnabled sets WorkingHoursEnabled field to given value.

### HasWorkingHoursEnabled

`func (o *CampaignInbox) HasWorkingHoursEnabled() bool`

HasWorkingHoursEnabled returns a boolean if a field has been set.

### GetEnableEmailCollect

`func (o *CampaignInbox) GetEnableEmailCollect() bool`

GetEnableEmailCollect returns the EnableEmailCollect field if non-nil, zero value otherwise.

### GetEnableEmailCollectOk

`func (o *CampaignInbox) GetEnableEmailCollectOk() (*bool, bool)`

GetEnableEmailCollectOk returns a tuple with the EnableEmailCollect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableEmailCollect

`func (o *CampaignInbox) SetEnableEmailCollect(v bool)`

SetEnableEmailCollect sets EnableEmailCollect field to given value.

### HasEnableEmailCollect

`func (o *CampaignInbox) HasEnableEmailCollect() bool`

HasEnableEmailCollect returns a boolean if a field has been set.

### GetCsatSurveyEnabled

`func (o *CampaignInbox) GetCsatSurveyEnabled() bool`

GetCsatSurveyEnabled returns the CsatSurveyEnabled field if non-nil, zero value otherwise.

### GetCsatSurveyEnabledOk

`func (o *CampaignInbox) GetCsatSurveyEnabledOk() (*bool, bool)`

GetCsatSurveyEnabledOk returns a tuple with the CsatSurveyEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatSurveyEnabled

`func (o *CampaignInbox) SetCsatSurveyEnabled(v bool)`

SetCsatSurveyEnabled sets CsatSurveyEnabled field to given value.

### HasCsatSurveyEnabled

`func (o *CampaignInbox) HasCsatSurveyEnabled() bool`

HasCsatSurveyEnabled returns a boolean if a field has been set.

### GetCsatConfig

`func (o *CampaignInbox) GetCsatConfig() map[string]interface{}`

GetCsatConfig returns the CsatConfig field if non-nil, zero value otherwise.

### GetCsatConfigOk

`func (o *CampaignInbox) GetCsatConfigOk() (*map[string]interface{}, bool)`

GetCsatConfigOk returns a tuple with the CsatConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatConfig

`func (o *CampaignInbox) SetCsatConfig(v map[string]interface{})`

SetCsatConfig sets CsatConfig field to given value.

### HasCsatConfig

`func (o *CampaignInbox) HasCsatConfig() bool`

HasCsatConfig returns a boolean if a field has been set.

### GetEnableAutoAssignment

`func (o *CampaignInbox) GetEnableAutoAssignment() bool`

GetEnableAutoAssignment returns the EnableAutoAssignment field if non-nil, zero value otherwise.

### GetEnableAutoAssignmentOk

`func (o *CampaignInbox) GetEnableAutoAssignmentOk() (*bool, bool)`

GetEnableAutoAssignmentOk returns a tuple with the EnableAutoAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAutoAssignment

`func (o *CampaignInbox) SetEnableAutoAssignment(v bool)`

SetEnableAutoAssignment sets EnableAutoAssignment field to given value.

### HasEnableAutoAssignment

`func (o *CampaignInbox) HasEnableAutoAssignment() bool`

HasEnableAutoAssignment returns a boolean if a field has been set.

### GetAutoAssignmentConfig

`func (o *CampaignInbox) GetAutoAssignmentConfig() map[string]interface{}`

GetAutoAssignmentConfig returns the AutoAssignmentConfig field if non-nil, zero value otherwise.

### GetAutoAssignmentConfigOk

`func (o *CampaignInbox) GetAutoAssignmentConfigOk() (*map[string]interface{}, bool)`

GetAutoAssignmentConfigOk returns a tuple with the AutoAssignmentConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoAssignmentConfig

`func (o *CampaignInbox) SetAutoAssignmentConfig(v map[string]interface{})`

SetAutoAssignmentConfig sets AutoAssignmentConfig field to given value.

### HasAutoAssignmentConfig

`func (o *CampaignInbox) HasAutoAssignmentConfig() bool`

HasAutoAssignmentConfig returns a boolean if a field has been set.

### GetOutOfOfficeMessage

`func (o *CampaignInbox) GetOutOfOfficeMessage() string`

GetOutOfOfficeMessage returns the OutOfOfficeMessage field if non-nil, zero value otherwise.

### GetOutOfOfficeMessageOk

`func (o *CampaignInbox) GetOutOfOfficeMessageOk() (*string, bool)`

GetOutOfOfficeMessageOk returns a tuple with the OutOfOfficeMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfOfficeMessage

`func (o *CampaignInbox) SetOutOfOfficeMessage(v string)`

SetOutOfOfficeMessage sets OutOfOfficeMessage field to given value.

### HasOutOfOfficeMessage

`func (o *CampaignInbox) HasOutOfOfficeMessage() bool`

HasOutOfOfficeMessage returns a boolean if a field has been set.

### SetOutOfOfficeMessageNil

`func (o *CampaignInbox) SetOutOfOfficeMessageNil(b bool)`

 SetOutOfOfficeMessageNil sets the value for OutOfOfficeMessage to be an explicit nil

### UnsetOutOfOfficeMessage
`func (o *CampaignInbox) UnsetOutOfOfficeMessage()`

UnsetOutOfOfficeMessage ensures that no value is present for OutOfOfficeMessage, not even an explicit nil
### GetWorkingHours

`func (o *CampaignInbox) GetWorkingHours() []CampaignInboxWorkingHoursInner`

GetWorkingHours returns the WorkingHours field if non-nil, zero value otherwise.

### GetWorkingHoursOk

`func (o *CampaignInbox) GetWorkingHoursOk() (*[]CampaignInboxWorkingHoursInner, bool)`

GetWorkingHoursOk returns a tuple with the WorkingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHours

`func (o *CampaignInbox) SetWorkingHours(v []CampaignInboxWorkingHoursInner)`

SetWorkingHours sets WorkingHours field to given value.

### HasWorkingHours

`func (o *CampaignInbox) HasWorkingHours() bool`

HasWorkingHours returns a boolean if a field has been set.

### GetTimezone

`func (o *CampaignInbox) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *CampaignInbox) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *CampaignInbox) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *CampaignInbox) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetCallbackWebhookUrl

`func (o *CampaignInbox) GetCallbackWebhookUrl() string`

GetCallbackWebhookUrl returns the CallbackWebhookUrl field if non-nil, zero value otherwise.

### GetCallbackWebhookUrlOk

`func (o *CampaignInbox) GetCallbackWebhookUrlOk() (*string, bool)`

GetCallbackWebhookUrlOk returns a tuple with the CallbackWebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackWebhookUrl

`func (o *CampaignInbox) SetCallbackWebhookUrl(v string)`

SetCallbackWebhookUrl sets CallbackWebhookUrl field to given value.

### HasCallbackWebhookUrl

`func (o *CampaignInbox) HasCallbackWebhookUrl() bool`

HasCallbackWebhookUrl returns a boolean if a field has been set.

### SetCallbackWebhookUrlNil

`func (o *CampaignInbox) SetCallbackWebhookUrlNil(b bool)`

 SetCallbackWebhookUrlNil sets the value for CallbackWebhookUrl to be an explicit nil

### UnsetCallbackWebhookUrl
`func (o *CampaignInbox) UnsetCallbackWebhookUrl()`

UnsetCallbackWebhookUrl ensures that no value is present for CallbackWebhookUrl, not even an explicit nil
### GetAllowMessagesAfterResolved

`func (o *CampaignInbox) GetAllowMessagesAfterResolved() bool`

GetAllowMessagesAfterResolved returns the AllowMessagesAfterResolved field if non-nil, zero value otherwise.

### GetAllowMessagesAfterResolvedOk

`func (o *CampaignInbox) GetAllowMessagesAfterResolvedOk() (*bool, bool)`

GetAllowMessagesAfterResolvedOk returns a tuple with the AllowMessagesAfterResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowMessagesAfterResolved

`func (o *CampaignInbox) SetAllowMessagesAfterResolved(v bool)`

SetAllowMessagesAfterResolved sets AllowMessagesAfterResolved field to given value.

### HasAllowMessagesAfterResolved

`func (o *CampaignInbox) HasAllowMessagesAfterResolved() bool`

HasAllowMessagesAfterResolved returns a boolean if a field has been set.

### GetLockToSingleConversation

`func (o *CampaignInbox) GetLockToSingleConversation() bool`

GetLockToSingleConversation returns the LockToSingleConversation field if non-nil, zero value otherwise.

### GetLockToSingleConversationOk

`func (o *CampaignInbox) GetLockToSingleConversationOk() (*bool, bool)`

GetLockToSingleConversationOk returns a tuple with the LockToSingleConversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockToSingleConversation

`func (o *CampaignInbox) SetLockToSingleConversation(v bool)`

SetLockToSingleConversation sets LockToSingleConversation field to given value.

### HasLockToSingleConversation

`func (o *CampaignInbox) HasLockToSingleConversation() bool`

HasLockToSingleConversation returns a boolean if a field has been set.

### GetSenderNameType

`func (o *CampaignInbox) GetSenderNameType() string`

GetSenderNameType returns the SenderNameType field if non-nil, zero value otherwise.

### GetSenderNameTypeOk

`func (o *CampaignInbox) GetSenderNameTypeOk() (*string, bool)`

GetSenderNameTypeOk returns a tuple with the SenderNameType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderNameType

`func (o *CampaignInbox) SetSenderNameType(v string)`

SetSenderNameType sets SenderNameType field to given value.

### HasSenderNameType

`func (o *CampaignInbox) HasSenderNameType() bool`

HasSenderNameType returns a boolean if a field has been set.

### GetBusinessName

`func (o *CampaignInbox) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *CampaignInbox) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *CampaignInbox) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *CampaignInbox) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.

### SetBusinessNameNil

`func (o *CampaignInbox) SetBusinessNameNil(b bool)`

 SetBusinessNameNil sets the value for BusinessName to be an explicit nil

### UnsetBusinessName
`func (o *CampaignInbox) UnsetBusinessName()`

UnsetBusinessName ensures that no value is present for BusinessName, not even an explicit nil
### GetWidgetColor

`func (o *CampaignInbox) GetWidgetColor() string`

GetWidgetColor returns the WidgetColor field if non-nil, zero value otherwise.

### GetWidgetColorOk

`func (o *CampaignInbox) GetWidgetColorOk() (*string, bool)`

GetWidgetColorOk returns a tuple with the WidgetColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetColor

`func (o *CampaignInbox) SetWidgetColor(v string)`

SetWidgetColor sets WidgetColor field to given value.

### HasWidgetColor

`func (o *CampaignInbox) HasWidgetColor() bool`

HasWidgetColor returns a boolean if a field has been set.

### GetWidgetStyle

`func (o *CampaignInbox) GetWidgetStyle() string`

GetWidgetStyle returns the WidgetStyle field if non-nil, zero value otherwise.

### GetWidgetStyleOk

`func (o *CampaignInbox) GetWidgetStyleOk() (*string, bool)`

GetWidgetStyleOk returns a tuple with the WidgetStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetStyle

`func (o *CampaignInbox) SetWidgetStyle(v string)`

SetWidgetStyle sets WidgetStyle field to given value.

### HasWidgetStyle

`func (o *CampaignInbox) HasWidgetStyle() bool`

HasWidgetStyle returns a boolean if a field has been set.

### GetContactChannels

`func (o *CampaignInbox) GetContactChannels() []interface{}`

GetContactChannels returns the ContactChannels field if non-nil, zero value otherwise.

### GetContactChannelsOk

`func (o *CampaignInbox) GetContactChannelsOk() (*[]interface{}, bool)`

GetContactChannelsOk returns a tuple with the ContactChannels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactChannels

`func (o *CampaignInbox) SetContactChannels(v []interface{})`

SetContactChannels sets ContactChannels field to given value.

### HasContactChannels

`func (o *CampaignInbox) HasContactChannels() bool`

HasContactChannels returns a boolean if a field has been set.

### GetLauncherSettings

`func (o *CampaignInbox) GetLauncherSettings() map[string]interface{}`

GetLauncherSettings returns the LauncherSettings field if non-nil, zero value otherwise.

### GetLauncherSettingsOk

`func (o *CampaignInbox) GetLauncherSettingsOk() (*map[string]interface{}, bool)`

GetLauncherSettingsOk returns a tuple with the LauncherSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLauncherSettings

`func (o *CampaignInbox) SetLauncherSettings(v map[string]interface{})`

SetLauncherSettings sets LauncherSettings field to given value.

### HasLauncherSettings

`func (o *CampaignInbox) HasLauncherSettings() bool`

HasLauncherSettings returns a boolean if a field has been set.

### GetWebsiteUrl

`func (o *CampaignInbox) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *CampaignInbox) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *CampaignInbox) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *CampaignInbox) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### GetHmacMandatory

`func (o *CampaignInbox) GetHmacMandatory() bool`

GetHmacMandatory returns the HmacMandatory field if non-nil, zero value otherwise.

### GetHmacMandatoryOk

`func (o *CampaignInbox) GetHmacMandatoryOk() (*bool, bool)`

GetHmacMandatoryOk returns a tuple with the HmacMandatory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHmacMandatory

`func (o *CampaignInbox) SetHmacMandatory(v bool)`

SetHmacMandatory sets HmacMandatory field to given value.

### HasHmacMandatory

`func (o *CampaignInbox) HasHmacMandatory() bool`

HasHmacMandatory returns a boolean if a field has been set.

### GetWelcomeTitle

`func (o *CampaignInbox) GetWelcomeTitle() string`

GetWelcomeTitle returns the WelcomeTitle field if non-nil, zero value otherwise.

### GetWelcomeTitleOk

`func (o *CampaignInbox) GetWelcomeTitleOk() (*string, bool)`

GetWelcomeTitleOk returns a tuple with the WelcomeTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTitle

`func (o *CampaignInbox) SetWelcomeTitle(v string)`

SetWelcomeTitle sets WelcomeTitle field to given value.

### HasWelcomeTitle

`func (o *CampaignInbox) HasWelcomeTitle() bool`

HasWelcomeTitle returns a boolean if a field has been set.

### SetWelcomeTitleNil

`func (o *CampaignInbox) SetWelcomeTitleNil(b bool)`

 SetWelcomeTitleNil sets the value for WelcomeTitle to be an explicit nil

### UnsetWelcomeTitle
`func (o *CampaignInbox) UnsetWelcomeTitle()`

UnsetWelcomeTitle ensures that no value is present for WelcomeTitle, not even an explicit nil
### GetWelcomeTagline

`func (o *CampaignInbox) GetWelcomeTagline() string`

GetWelcomeTagline returns the WelcomeTagline field if non-nil, zero value otherwise.

### GetWelcomeTaglineOk

`func (o *CampaignInbox) GetWelcomeTaglineOk() (*string, bool)`

GetWelcomeTaglineOk returns a tuple with the WelcomeTagline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTagline

`func (o *CampaignInbox) SetWelcomeTagline(v string)`

SetWelcomeTagline sets WelcomeTagline field to given value.

### HasWelcomeTagline

`func (o *CampaignInbox) HasWelcomeTagline() bool`

HasWelcomeTagline returns a boolean if a field has been set.

### SetWelcomeTaglineNil

`func (o *CampaignInbox) SetWelcomeTaglineNil(b bool)`

 SetWelcomeTaglineNil sets the value for WelcomeTagline to be an explicit nil

### UnsetWelcomeTagline
`func (o *CampaignInbox) UnsetWelcomeTagline()`

UnsetWelcomeTagline ensures that no value is present for WelcomeTagline, not even an explicit nil
### GetWebWidgetScript

`func (o *CampaignInbox) GetWebWidgetScript() string`

GetWebWidgetScript returns the WebWidgetScript field if non-nil, zero value otherwise.

### GetWebWidgetScriptOk

`func (o *CampaignInbox) GetWebWidgetScriptOk() (*string, bool)`

GetWebWidgetScriptOk returns a tuple with the WebWidgetScript field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetScript

`func (o *CampaignInbox) SetWebWidgetScript(v string)`

SetWebWidgetScript sets WebWidgetScript field to given value.

### HasWebWidgetScript

`func (o *CampaignInbox) HasWebWidgetScript() bool`

HasWebWidgetScript returns a boolean if a field has been set.

### GetWebsiteToken

`func (o *CampaignInbox) GetWebsiteToken() string`

GetWebsiteToken returns the WebsiteToken field if non-nil, zero value otherwise.

### GetWebsiteTokenOk

`func (o *CampaignInbox) GetWebsiteTokenOk() (*string, bool)`

GetWebsiteTokenOk returns a tuple with the WebsiteToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteToken

`func (o *CampaignInbox) SetWebsiteToken(v string)`

SetWebsiteToken sets WebsiteToken field to given value.

### HasWebsiteToken

`func (o *CampaignInbox) HasWebsiteToken() bool`

HasWebsiteToken returns a boolean if a field has been set.

### GetSelectedFeatureFlags

`func (o *CampaignInbox) GetSelectedFeatureFlags() []string`

GetSelectedFeatureFlags returns the SelectedFeatureFlags field if non-nil, zero value otherwise.

### GetSelectedFeatureFlagsOk

`func (o *CampaignInbox) GetSelectedFeatureFlagsOk() (*[]string, bool)`

GetSelectedFeatureFlagsOk returns a tuple with the SelectedFeatureFlags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedFeatureFlags

`func (o *CampaignInbox) SetSelectedFeatureFlags(v []string)`

SetSelectedFeatureFlags sets SelectedFeatureFlags field to given value.

### HasSelectedFeatureFlags

`func (o *CampaignInbox) HasSelectedFeatureFlags() bool`

HasSelectedFeatureFlags returns a boolean if a field has been set.

### GetReplyTime

`func (o *CampaignInbox) GetReplyTime() string`

GetReplyTime returns the ReplyTime field if non-nil, zero value otherwise.

### GetReplyTimeOk

`func (o *CampaignInbox) GetReplyTimeOk() (*string, bool)`

GetReplyTimeOk returns a tuple with the ReplyTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyTime

`func (o *CampaignInbox) SetReplyTime(v string)`

SetReplyTime sets ReplyTime field to given value.

### HasReplyTime

`func (o *CampaignInbox) HasReplyTime() bool`

HasReplyTime returns a boolean if a field has been set.

### GetPreChatFormEnabled

`func (o *CampaignInbox) GetPreChatFormEnabled() bool`

GetPreChatFormEnabled returns the PreChatFormEnabled field if non-nil, zero value otherwise.

### GetPreChatFormEnabledOk

`func (o *CampaignInbox) GetPreChatFormEnabledOk() (*bool, bool)`

GetPreChatFormEnabledOk returns a tuple with the PreChatFormEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreChatFormEnabled

`func (o *CampaignInbox) SetPreChatFormEnabled(v bool)`

SetPreChatFormEnabled sets PreChatFormEnabled field to given value.

### HasPreChatFormEnabled

`func (o *CampaignInbox) HasPreChatFormEnabled() bool`

HasPreChatFormEnabled returns a boolean if a field has been set.

### GetPreChatFormOptions

`func (o *CampaignInbox) GetPreChatFormOptions() CampaignInboxPreChatFormOptions`

GetPreChatFormOptions returns the PreChatFormOptions field if non-nil, zero value otherwise.

### GetPreChatFormOptionsOk

`func (o *CampaignInbox) GetPreChatFormOptionsOk() (*CampaignInboxPreChatFormOptions, bool)`

GetPreChatFormOptionsOk returns a tuple with the PreChatFormOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreChatFormOptions

`func (o *CampaignInbox) SetPreChatFormOptions(v CampaignInboxPreChatFormOptions)`

SetPreChatFormOptions sets PreChatFormOptions field to given value.

### HasPreChatFormOptions

`func (o *CampaignInbox) HasPreChatFormOptions() bool`

HasPreChatFormOptions returns a boolean if a field has been set.

### GetContinuityViaEmail

`func (o *CampaignInbox) GetContinuityViaEmail() bool`

GetContinuityViaEmail returns the ContinuityViaEmail field if non-nil, zero value otherwise.

### GetContinuityViaEmailOk

`func (o *CampaignInbox) GetContinuityViaEmailOk() (*bool, bool)`

GetContinuityViaEmailOk returns a tuple with the ContinuityViaEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinuityViaEmail

`func (o *CampaignInbox) SetContinuityViaEmail(v bool)`

SetContinuityViaEmail sets ContinuityViaEmail field to given value.

### HasContinuityViaEmail

`func (o *CampaignInbox) HasContinuityViaEmail() bool`

HasContinuityViaEmail returns a boolean if a field has been set.

### GetEnableInitialMessage

`func (o *CampaignInbox) GetEnableInitialMessage() bool`

GetEnableInitialMessage returns the EnableInitialMessage field if non-nil, zero value otherwise.

### GetEnableInitialMessageOk

`func (o *CampaignInbox) GetEnableInitialMessageOk() (*bool, bool)`

GetEnableInitialMessageOk returns a tuple with the EnableInitialMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableInitialMessage

`func (o *CampaignInbox) SetEnableInitialMessage(v bool)`

SetEnableInitialMessage sets EnableInitialMessage field to given value.

### HasEnableInitialMessage

`func (o *CampaignInbox) HasEnableInitialMessage() bool`

HasEnableInitialMessage returns a boolean if a field has been set.

### GetInitialMessageText

`func (o *CampaignInbox) GetInitialMessageText() string`

GetInitialMessageText returns the InitialMessageText field if non-nil, zero value otherwise.

### GetInitialMessageTextOk

`func (o *CampaignInbox) GetInitialMessageTextOk() (*string, bool)`

GetInitialMessageTextOk returns a tuple with the InitialMessageText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialMessageText

`func (o *CampaignInbox) SetInitialMessageText(v string)`

SetInitialMessageText sets InitialMessageText field to given value.

### HasInitialMessageText

`func (o *CampaignInbox) HasInitialMessageText() bool`

HasInitialMessageText returns a boolean if a field has been set.

### SetInitialMessageTextNil

`func (o *CampaignInbox) SetInitialMessageTextNil(b bool)`

 SetInitialMessageTextNil sets the value for InitialMessageText to be an explicit nil

### UnsetInitialMessageText
`func (o *CampaignInbox) UnsetInitialMessageText()`

UnsetInitialMessageText ensures that no value is present for InitialMessageText, not even an explicit nil
### GetInitialMessageButtons

`func (o *CampaignInbox) GetInitialMessageButtons() []interface{}`

GetInitialMessageButtons returns the InitialMessageButtons field if non-nil, zero value otherwise.

### GetInitialMessageButtonsOk

`func (o *CampaignInbox) GetInitialMessageButtonsOk() (*[]interface{}, bool)`

GetInitialMessageButtonsOk returns a tuple with the InitialMessageButtons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialMessageButtons

`func (o *CampaignInbox) SetInitialMessageButtons(v []interface{})`

SetInitialMessageButtons sets InitialMessageButtons field to given value.

### HasInitialMessageButtons

`func (o *CampaignInbox) HasInitialMessageButtons() bool`

HasInitialMessageButtons returns a boolean if a field has been set.

### GetMessagingServiceSid

`func (o *CampaignInbox) GetMessagingServiceSid() string`

GetMessagingServiceSid returns the MessagingServiceSid field if non-nil, zero value otherwise.

### GetMessagingServiceSidOk

`func (o *CampaignInbox) GetMessagingServiceSidOk() (*string, bool)`

GetMessagingServiceSidOk returns a tuple with the MessagingServiceSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServiceSid

`func (o *CampaignInbox) SetMessagingServiceSid(v string)`

SetMessagingServiceSid sets MessagingServiceSid field to given value.

### HasMessagingServiceSid

`func (o *CampaignInbox) HasMessagingServiceSid() bool`

HasMessagingServiceSid returns a boolean if a field has been set.

### SetMessagingServiceSidNil

`func (o *CampaignInbox) SetMessagingServiceSidNil(b bool)`

 SetMessagingServiceSidNil sets the value for MessagingServiceSid to be an explicit nil

### UnsetMessagingServiceSid
`func (o *CampaignInbox) UnsetMessagingServiceSid()`

UnsetMessagingServiceSid ensures that no value is present for MessagingServiceSid, not even an explicit nil
### GetPhoneNumber

`func (o *CampaignInbox) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *CampaignInbox) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *CampaignInbox) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *CampaignInbox) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *CampaignInbox) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *CampaignInbox) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetProvider

`func (o *CampaignInbox) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *CampaignInbox) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *CampaignInbox) SetProvider(v string)`

SetProvider sets Provider field to given value.

### HasProvider

`func (o *CampaignInbox) HasProvider() bool`

HasProvider returns a boolean if a field has been set.

### SetProviderNil

`func (o *CampaignInbox) SetProviderNil(b bool)`

 SetProviderNil sets the value for Provider to be an explicit nil

### UnsetProvider
`func (o *CampaignInbox) UnsetProvider()`

UnsetProvider ensures that no value is present for Provider, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


