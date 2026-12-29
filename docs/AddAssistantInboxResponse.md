# AddAssistantInboxResponse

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

### NewAddAssistantInboxResponse

`func NewAddAssistantInboxResponse() *AddAssistantInboxResponse`

NewAddAssistantInboxResponse instantiates a new AddAssistantInboxResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddAssistantInboxResponseWithDefaults

`func NewAddAssistantInboxResponseWithDefaults() *AddAssistantInboxResponse`

NewAddAssistantInboxResponseWithDefaults instantiates a new AddAssistantInboxResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AddAssistantInboxResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AddAssistantInboxResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AddAssistantInboxResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *AddAssistantInboxResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAvatarUrl

`func (o *AddAssistantInboxResponse) GetAvatarUrl() string`

GetAvatarUrl returns the AvatarUrl field if non-nil, zero value otherwise.

### GetAvatarUrlOk

`func (o *AddAssistantInboxResponse) GetAvatarUrlOk() (*string, bool)`

GetAvatarUrlOk returns a tuple with the AvatarUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvatarUrl

`func (o *AddAssistantInboxResponse) SetAvatarUrl(v string)`

SetAvatarUrl sets AvatarUrl field to given value.

### HasAvatarUrl

`func (o *AddAssistantInboxResponse) HasAvatarUrl() bool`

HasAvatarUrl returns a boolean if a field has been set.

### GetChannelId

`func (o *AddAssistantInboxResponse) GetChannelId() int32`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *AddAssistantInboxResponse) GetChannelIdOk() (*int32, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *AddAssistantInboxResponse) SetChannelId(v int32)`

SetChannelId sets ChannelId field to given value.

### HasChannelId

`func (o *AddAssistantInboxResponse) HasChannelId() bool`

HasChannelId returns a boolean if a field has been set.

### GetName

`func (o *AddAssistantInboxResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AddAssistantInboxResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AddAssistantInboxResponse) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AddAssistantInboxResponse) HasName() bool`

HasName returns a boolean if a field has been set.

### GetChannelType

`func (o *AddAssistantInboxResponse) GetChannelType() string`

GetChannelType returns the ChannelType field if non-nil, zero value otherwise.

### GetChannelTypeOk

`func (o *AddAssistantInboxResponse) GetChannelTypeOk() (*string, bool)`

GetChannelTypeOk returns a tuple with the ChannelType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelType

`func (o *AddAssistantInboxResponse) SetChannelType(v string)`

SetChannelType sets ChannelType field to given value.

### HasChannelType

`func (o *AddAssistantInboxResponse) HasChannelType() bool`

HasChannelType returns a boolean if a field has been set.

### GetContactLink

`func (o *AddAssistantInboxResponse) GetContactLink() string`

GetContactLink returns the ContactLink field if non-nil, zero value otherwise.

### GetContactLinkOk

`func (o *AddAssistantInboxResponse) GetContactLinkOk() (*string, bool)`

GetContactLinkOk returns a tuple with the ContactLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactLink

`func (o *AddAssistantInboxResponse) SetContactLink(v string)`

SetContactLink sets ContactLink field to given value.

### HasContactLink

`func (o *AddAssistantInboxResponse) HasContactLink() bool`

HasContactLink returns a boolean if a field has been set.

### SetContactLinkNil

`func (o *AddAssistantInboxResponse) SetContactLinkNil(b bool)`

 SetContactLinkNil sets the value for ContactLink to be an explicit nil

### UnsetContactLink
`func (o *AddAssistantInboxResponse) UnsetContactLink()`

UnsetContactLink ensures that no value is present for ContactLink, not even an explicit nil
### GetGreetingEnabled

`func (o *AddAssistantInboxResponse) GetGreetingEnabled() bool`

GetGreetingEnabled returns the GreetingEnabled field if non-nil, zero value otherwise.

### GetGreetingEnabledOk

`func (o *AddAssistantInboxResponse) GetGreetingEnabledOk() (*bool, bool)`

GetGreetingEnabledOk returns a tuple with the GreetingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingEnabled

`func (o *AddAssistantInboxResponse) SetGreetingEnabled(v bool)`

SetGreetingEnabled sets GreetingEnabled field to given value.

### HasGreetingEnabled

`func (o *AddAssistantInboxResponse) HasGreetingEnabled() bool`

HasGreetingEnabled returns a boolean if a field has been set.

### GetGreetingMessage

`func (o *AddAssistantInboxResponse) GetGreetingMessage() string`

GetGreetingMessage returns the GreetingMessage field if non-nil, zero value otherwise.

### GetGreetingMessageOk

`func (o *AddAssistantInboxResponse) GetGreetingMessageOk() (*string, bool)`

GetGreetingMessageOk returns a tuple with the GreetingMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGreetingMessage

`func (o *AddAssistantInboxResponse) SetGreetingMessage(v string)`

SetGreetingMessage sets GreetingMessage field to given value.

### HasGreetingMessage

`func (o *AddAssistantInboxResponse) HasGreetingMessage() bool`

HasGreetingMessage returns a boolean if a field has been set.

### SetGreetingMessageNil

`func (o *AddAssistantInboxResponse) SetGreetingMessageNil(b bool)`

 SetGreetingMessageNil sets the value for GreetingMessage to be an explicit nil

### UnsetGreetingMessage
`func (o *AddAssistantInboxResponse) UnsetGreetingMessage()`

UnsetGreetingMessage ensures that no value is present for GreetingMessage, not even an explicit nil
### GetWorkingHoursEnabled

`func (o *AddAssistantInboxResponse) GetWorkingHoursEnabled() bool`

GetWorkingHoursEnabled returns the WorkingHoursEnabled field if non-nil, zero value otherwise.

### GetWorkingHoursEnabledOk

`func (o *AddAssistantInboxResponse) GetWorkingHoursEnabledOk() (*bool, bool)`

GetWorkingHoursEnabledOk returns a tuple with the WorkingHoursEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHoursEnabled

`func (o *AddAssistantInboxResponse) SetWorkingHoursEnabled(v bool)`

SetWorkingHoursEnabled sets WorkingHoursEnabled field to given value.

### HasWorkingHoursEnabled

`func (o *AddAssistantInboxResponse) HasWorkingHoursEnabled() bool`

HasWorkingHoursEnabled returns a boolean if a field has been set.

### GetEnableEmailCollect

`func (o *AddAssistantInboxResponse) GetEnableEmailCollect() bool`

GetEnableEmailCollect returns the EnableEmailCollect field if non-nil, zero value otherwise.

### GetEnableEmailCollectOk

`func (o *AddAssistantInboxResponse) GetEnableEmailCollectOk() (*bool, bool)`

GetEnableEmailCollectOk returns a tuple with the EnableEmailCollect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableEmailCollect

`func (o *AddAssistantInboxResponse) SetEnableEmailCollect(v bool)`

SetEnableEmailCollect sets EnableEmailCollect field to given value.

### HasEnableEmailCollect

`func (o *AddAssistantInboxResponse) HasEnableEmailCollect() bool`

HasEnableEmailCollect returns a boolean if a field has been set.

### GetCsatSurveyEnabled

`func (o *AddAssistantInboxResponse) GetCsatSurveyEnabled() bool`

GetCsatSurveyEnabled returns the CsatSurveyEnabled field if non-nil, zero value otherwise.

### GetCsatSurveyEnabledOk

`func (o *AddAssistantInboxResponse) GetCsatSurveyEnabledOk() (*bool, bool)`

GetCsatSurveyEnabledOk returns a tuple with the CsatSurveyEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatSurveyEnabled

`func (o *AddAssistantInboxResponse) SetCsatSurveyEnabled(v bool)`

SetCsatSurveyEnabled sets CsatSurveyEnabled field to given value.

### HasCsatSurveyEnabled

`func (o *AddAssistantInboxResponse) HasCsatSurveyEnabled() bool`

HasCsatSurveyEnabled returns a boolean if a field has been set.

### GetCsatConfig

`func (o *AddAssistantInboxResponse) GetCsatConfig() map[string]interface{}`

GetCsatConfig returns the CsatConfig field if non-nil, zero value otherwise.

### GetCsatConfigOk

`func (o *AddAssistantInboxResponse) GetCsatConfigOk() (*map[string]interface{}, bool)`

GetCsatConfigOk returns a tuple with the CsatConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsatConfig

`func (o *AddAssistantInboxResponse) SetCsatConfig(v map[string]interface{})`

SetCsatConfig sets CsatConfig field to given value.

### HasCsatConfig

`func (o *AddAssistantInboxResponse) HasCsatConfig() bool`

HasCsatConfig returns a boolean if a field has been set.

### GetEnableAutoAssignment

`func (o *AddAssistantInboxResponse) GetEnableAutoAssignment() bool`

GetEnableAutoAssignment returns the EnableAutoAssignment field if non-nil, zero value otherwise.

### GetEnableAutoAssignmentOk

`func (o *AddAssistantInboxResponse) GetEnableAutoAssignmentOk() (*bool, bool)`

GetEnableAutoAssignmentOk returns a tuple with the EnableAutoAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAutoAssignment

`func (o *AddAssistantInboxResponse) SetEnableAutoAssignment(v bool)`

SetEnableAutoAssignment sets EnableAutoAssignment field to given value.

### HasEnableAutoAssignment

`func (o *AddAssistantInboxResponse) HasEnableAutoAssignment() bool`

HasEnableAutoAssignment returns a boolean if a field has been set.

### GetAutoAssignmentConfig

`func (o *AddAssistantInboxResponse) GetAutoAssignmentConfig() map[string]interface{}`

GetAutoAssignmentConfig returns the AutoAssignmentConfig field if non-nil, zero value otherwise.

### GetAutoAssignmentConfigOk

`func (o *AddAssistantInboxResponse) GetAutoAssignmentConfigOk() (*map[string]interface{}, bool)`

GetAutoAssignmentConfigOk returns a tuple with the AutoAssignmentConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoAssignmentConfig

`func (o *AddAssistantInboxResponse) SetAutoAssignmentConfig(v map[string]interface{})`

SetAutoAssignmentConfig sets AutoAssignmentConfig field to given value.

### HasAutoAssignmentConfig

`func (o *AddAssistantInboxResponse) HasAutoAssignmentConfig() bool`

HasAutoAssignmentConfig returns a boolean if a field has been set.

### GetOutOfOfficeMessage

`func (o *AddAssistantInboxResponse) GetOutOfOfficeMessage() string`

GetOutOfOfficeMessage returns the OutOfOfficeMessage field if non-nil, zero value otherwise.

### GetOutOfOfficeMessageOk

`func (o *AddAssistantInboxResponse) GetOutOfOfficeMessageOk() (*string, bool)`

GetOutOfOfficeMessageOk returns a tuple with the OutOfOfficeMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfOfficeMessage

`func (o *AddAssistantInboxResponse) SetOutOfOfficeMessage(v string)`

SetOutOfOfficeMessage sets OutOfOfficeMessage field to given value.

### HasOutOfOfficeMessage

`func (o *AddAssistantInboxResponse) HasOutOfOfficeMessage() bool`

HasOutOfOfficeMessage returns a boolean if a field has been set.

### SetOutOfOfficeMessageNil

`func (o *AddAssistantInboxResponse) SetOutOfOfficeMessageNil(b bool)`

 SetOutOfOfficeMessageNil sets the value for OutOfOfficeMessage to be an explicit nil

### UnsetOutOfOfficeMessage
`func (o *AddAssistantInboxResponse) UnsetOutOfOfficeMessage()`

UnsetOutOfOfficeMessage ensures that no value is present for OutOfOfficeMessage, not even an explicit nil
### GetWorkingHours

`func (o *AddAssistantInboxResponse) GetWorkingHours() []CampaignInboxWorkingHoursInner`

GetWorkingHours returns the WorkingHours field if non-nil, zero value otherwise.

### GetWorkingHoursOk

`func (o *AddAssistantInboxResponse) GetWorkingHoursOk() (*[]CampaignInboxWorkingHoursInner, bool)`

GetWorkingHoursOk returns a tuple with the WorkingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkingHours

`func (o *AddAssistantInboxResponse) SetWorkingHours(v []CampaignInboxWorkingHoursInner)`

SetWorkingHours sets WorkingHours field to given value.

### HasWorkingHours

`func (o *AddAssistantInboxResponse) HasWorkingHours() bool`

HasWorkingHours returns a boolean if a field has been set.

### GetTimezone

`func (o *AddAssistantInboxResponse) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *AddAssistantInboxResponse) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *AddAssistantInboxResponse) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *AddAssistantInboxResponse) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetCallbackWebhookUrl

`func (o *AddAssistantInboxResponse) GetCallbackWebhookUrl() string`

GetCallbackWebhookUrl returns the CallbackWebhookUrl field if non-nil, zero value otherwise.

### GetCallbackWebhookUrlOk

`func (o *AddAssistantInboxResponse) GetCallbackWebhookUrlOk() (*string, bool)`

GetCallbackWebhookUrlOk returns a tuple with the CallbackWebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackWebhookUrl

`func (o *AddAssistantInboxResponse) SetCallbackWebhookUrl(v string)`

SetCallbackWebhookUrl sets CallbackWebhookUrl field to given value.

### HasCallbackWebhookUrl

`func (o *AddAssistantInboxResponse) HasCallbackWebhookUrl() bool`

HasCallbackWebhookUrl returns a boolean if a field has been set.

### SetCallbackWebhookUrlNil

`func (o *AddAssistantInboxResponse) SetCallbackWebhookUrlNil(b bool)`

 SetCallbackWebhookUrlNil sets the value for CallbackWebhookUrl to be an explicit nil

### UnsetCallbackWebhookUrl
`func (o *AddAssistantInboxResponse) UnsetCallbackWebhookUrl()`

UnsetCallbackWebhookUrl ensures that no value is present for CallbackWebhookUrl, not even an explicit nil
### GetAllowMessagesAfterResolved

`func (o *AddAssistantInboxResponse) GetAllowMessagesAfterResolved() bool`

GetAllowMessagesAfterResolved returns the AllowMessagesAfterResolved field if non-nil, zero value otherwise.

### GetAllowMessagesAfterResolvedOk

`func (o *AddAssistantInboxResponse) GetAllowMessagesAfterResolvedOk() (*bool, bool)`

GetAllowMessagesAfterResolvedOk returns a tuple with the AllowMessagesAfterResolved field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowMessagesAfterResolved

`func (o *AddAssistantInboxResponse) SetAllowMessagesAfterResolved(v bool)`

SetAllowMessagesAfterResolved sets AllowMessagesAfterResolved field to given value.

### HasAllowMessagesAfterResolved

`func (o *AddAssistantInboxResponse) HasAllowMessagesAfterResolved() bool`

HasAllowMessagesAfterResolved returns a boolean if a field has been set.

### GetLockToSingleConversation

`func (o *AddAssistantInboxResponse) GetLockToSingleConversation() bool`

GetLockToSingleConversation returns the LockToSingleConversation field if non-nil, zero value otherwise.

### GetLockToSingleConversationOk

`func (o *AddAssistantInboxResponse) GetLockToSingleConversationOk() (*bool, bool)`

GetLockToSingleConversationOk returns a tuple with the LockToSingleConversation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockToSingleConversation

`func (o *AddAssistantInboxResponse) SetLockToSingleConversation(v bool)`

SetLockToSingleConversation sets LockToSingleConversation field to given value.

### HasLockToSingleConversation

`func (o *AddAssistantInboxResponse) HasLockToSingleConversation() bool`

HasLockToSingleConversation returns a boolean if a field has been set.

### GetSenderNameType

`func (o *AddAssistantInboxResponse) GetSenderNameType() string`

GetSenderNameType returns the SenderNameType field if non-nil, zero value otherwise.

### GetSenderNameTypeOk

`func (o *AddAssistantInboxResponse) GetSenderNameTypeOk() (*string, bool)`

GetSenderNameTypeOk returns a tuple with the SenderNameType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderNameType

`func (o *AddAssistantInboxResponse) SetSenderNameType(v string)`

SetSenderNameType sets SenderNameType field to given value.

### HasSenderNameType

`func (o *AddAssistantInboxResponse) HasSenderNameType() bool`

HasSenderNameType returns a boolean if a field has been set.

### GetBusinessName

`func (o *AddAssistantInboxResponse) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *AddAssistantInboxResponse) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *AddAssistantInboxResponse) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *AddAssistantInboxResponse) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.

### SetBusinessNameNil

`func (o *AddAssistantInboxResponse) SetBusinessNameNil(b bool)`

 SetBusinessNameNil sets the value for BusinessName to be an explicit nil

### UnsetBusinessName
`func (o *AddAssistantInboxResponse) UnsetBusinessName()`

UnsetBusinessName ensures that no value is present for BusinessName, not even an explicit nil
### GetWidgetColor

`func (o *AddAssistantInboxResponse) GetWidgetColor() string`

GetWidgetColor returns the WidgetColor field if non-nil, zero value otherwise.

### GetWidgetColorOk

`func (o *AddAssistantInboxResponse) GetWidgetColorOk() (*string, bool)`

GetWidgetColorOk returns a tuple with the WidgetColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetColor

`func (o *AddAssistantInboxResponse) SetWidgetColor(v string)`

SetWidgetColor sets WidgetColor field to given value.

### HasWidgetColor

`func (o *AddAssistantInboxResponse) HasWidgetColor() bool`

HasWidgetColor returns a boolean if a field has been set.

### GetWidgetStyle

`func (o *AddAssistantInboxResponse) GetWidgetStyle() string`

GetWidgetStyle returns the WidgetStyle field if non-nil, zero value otherwise.

### GetWidgetStyleOk

`func (o *AddAssistantInboxResponse) GetWidgetStyleOk() (*string, bool)`

GetWidgetStyleOk returns a tuple with the WidgetStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetStyle

`func (o *AddAssistantInboxResponse) SetWidgetStyle(v string)`

SetWidgetStyle sets WidgetStyle field to given value.

### HasWidgetStyle

`func (o *AddAssistantInboxResponse) HasWidgetStyle() bool`

HasWidgetStyle returns a boolean if a field has been set.

### GetContactChannels

`func (o *AddAssistantInboxResponse) GetContactChannels() []interface{}`

GetContactChannels returns the ContactChannels field if non-nil, zero value otherwise.

### GetContactChannelsOk

`func (o *AddAssistantInboxResponse) GetContactChannelsOk() (*[]interface{}, bool)`

GetContactChannelsOk returns a tuple with the ContactChannels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactChannels

`func (o *AddAssistantInboxResponse) SetContactChannels(v []interface{})`

SetContactChannels sets ContactChannels field to given value.

### HasContactChannels

`func (o *AddAssistantInboxResponse) HasContactChannels() bool`

HasContactChannels returns a boolean if a field has been set.

### GetLauncherSettings

`func (o *AddAssistantInboxResponse) GetLauncherSettings() map[string]interface{}`

GetLauncherSettings returns the LauncherSettings field if non-nil, zero value otherwise.

### GetLauncherSettingsOk

`func (o *AddAssistantInboxResponse) GetLauncherSettingsOk() (*map[string]interface{}, bool)`

GetLauncherSettingsOk returns a tuple with the LauncherSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLauncherSettings

`func (o *AddAssistantInboxResponse) SetLauncherSettings(v map[string]interface{})`

SetLauncherSettings sets LauncherSettings field to given value.

### HasLauncherSettings

`func (o *AddAssistantInboxResponse) HasLauncherSettings() bool`

HasLauncherSettings returns a boolean if a field has been set.

### GetWebsiteUrl

`func (o *AddAssistantInboxResponse) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *AddAssistantInboxResponse) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *AddAssistantInboxResponse) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *AddAssistantInboxResponse) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### GetHmacMandatory

`func (o *AddAssistantInboxResponse) GetHmacMandatory() bool`

GetHmacMandatory returns the HmacMandatory field if non-nil, zero value otherwise.

### GetHmacMandatoryOk

`func (o *AddAssistantInboxResponse) GetHmacMandatoryOk() (*bool, bool)`

GetHmacMandatoryOk returns a tuple with the HmacMandatory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHmacMandatory

`func (o *AddAssistantInboxResponse) SetHmacMandatory(v bool)`

SetHmacMandatory sets HmacMandatory field to given value.

### HasHmacMandatory

`func (o *AddAssistantInboxResponse) HasHmacMandatory() bool`

HasHmacMandatory returns a boolean if a field has been set.

### GetWelcomeTitle

`func (o *AddAssistantInboxResponse) GetWelcomeTitle() string`

GetWelcomeTitle returns the WelcomeTitle field if non-nil, zero value otherwise.

### GetWelcomeTitleOk

`func (o *AddAssistantInboxResponse) GetWelcomeTitleOk() (*string, bool)`

GetWelcomeTitleOk returns a tuple with the WelcomeTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTitle

`func (o *AddAssistantInboxResponse) SetWelcomeTitle(v string)`

SetWelcomeTitle sets WelcomeTitle field to given value.

### HasWelcomeTitle

`func (o *AddAssistantInboxResponse) HasWelcomeTitle() bool`

HasWelcomeTitle returns a boolean if a field has been set.

### SetWelcomeTitleNil

`func (o *AddAssistantInboxResponse) SetWelcomeTitleNil(b bool)`

 SetWelcomeTitleNil sets the value for WelcomeTitle to be an explicit nil

### UnsetWelcomeTitle
`func (o *AddAssistantInboxResponse) UnsetWelcomeTitle()`

UnsetWelcomeTitle ensures that no value is present for WelcomeTitle, not even an explicit nil
### GetWelcomeTagline

`func (o *AddAssistantInboxResponse) GetWelcomeTagline() string`

GetWelcomeTagline returns the WelcomeTagline field if non-nil, zero value otherwise.

### GetWelcomeTaglineOk

`func (o *AddAssistantInboxResponse) GetWelcomeTaglineOk() (*string, bool)`

GetWelcomeTaglineOk returns a tuple with the WelcomeTagline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWelcomeTagline

`func (o *AddAssistantInboxResponse) SetWelcomeTagline(v string)`

SetWelcomeTagline sets WelcomeTagline field to given value.

### HasWelcomeTagline

`func (o *AddAssistantInboxResponse) HasWelcomeTagline() bool`

HasWelcomeTagline returns a boolean if a field has been set.

### SetWelcomeTaglineNil

`func (o *AddAssistantInboxResponse) SetWelcomeTaglineNil(b bool)`

 SetWelcomeTaglineNil sets the value for WelcomeTagline to be an explicit nil

### UnsetWelcomeTagline
`func (o *AddAssistantInboxResponse) UnsetWelcomeTagline()`

UnsetWelcomeTagline ensures that no value is present for WelcomeTagline, not even an explicit nil
### GetWebWidgetScript

`func (o *AddAssistantInboxResponse) GetWebWidgetScript() string`

GetWebWidgetScript returns the WebWidgetScript field if non-nil, zero value otherwise.

### GetWebWidgetScriptOk

`func (o *AddAssistantInboxResponse) GetWebWidgetScriptOk() (*string, bool)`

GetWebWidgetScriptOk returns a tuple with the WebWidgetScript field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebWidgetScript

`func (o *AddAssistantInboxResponse) SetWebWidgetScript(v string)`

SetWebWidgetScript sets WebWidgetScript field to given value.

### HasWebWidgetScript

`func (o *AddAssistantInboxResponse) HasWebWidgetScript() bool`

HasWebWidgetScript returns a boolean if a field has been set.

### GetWebsiteToken

`func (o *AddAssistantInboxResponse) GetWebsiteToken() string`

GetWebsiteToken returns the WebsiteToken field if non-nil, zero value otherwise.

### GetWebsiteTokenOk

`func (o *AddAssistantInboxResponse) GetWebsiteTokenOk() (*string, bool)`

GetWebsiteTokenOk returns a tuple with the WebsiteToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteToken

`func (o *AddAssistantInboxResponse) SetWebsiteToken(v string)`

SetWebsiteToken sets WebsiteToken field to given value.

### HasWebsiteToken

`func (o *AddAssistantInboxResponse) HasWebsiteToken() bool`

HasWebsiteToken returns a boolean if a field has been set.

### GetSelectedFeatureFlags

`func (o *AddAssistantInboxResponse) GetSelectedFeatureFlags() []string`

GetSelectedFeatureFlags returns the SelectedFeatureFlags field if non-nil, zero value otherwise.

### GetSelectedFeatureFlagsOk

`func (o *AddAssistantInboxResponse) GetSelectedFeatureFlagsOk() (*[]string, bool)`

GetSelectedFeatureFlagsOk returns a tuple with the SelectedFeatureFlags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedFeatureFlags

`func (o *AddAssistantInboxResponse) SetSelectedFeatureFlags(v []string)`

SetSelectedFeatureFlags sets SelectedFeatureFlags field to given value.

### HasSelectedFeatureFlags

`func (o *AddAssistantInboxResponse) HasSelectedFeatureFlags() bool`

HasSelectedFeatureFlags returns a boolean if a field has been set.

### GetReplyTime

`func (o *AddAssistantInboxResponse) GetReplyTime() string`

GetReplyTime returns the ReplyTime field if non-nil, zero value otherwise.

### GetReplyTimeOk

`func (o *AddAssistantInboxResponse) GetReplyTimeOk() (*string, bool)`

GetReplyTimeOk returns a tuple with the ReplyTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyTime

`func (o *AddAssistantInboxResponse) SetReplyTime(v string)`

SetReplyTime sets ReplyTime field to given value.

### HasReplyTime

`func (o *AddAssistantInboxResponse) HasReplyTime() bool`

HasReplyTime returns a boolean if a field has been set.

### GetPreChatFormEnabled

`func (o *AddAssistantInboxResponse) GetPreChatFormEnabled() bool`

GetPreChatFormEnabled returns the PreChatFormEnabled field if non-nil, zero value otherwise.

### GetPreChatFormEnabledOk

`func (o *AddAssistantInboxResponse) GetPreChatFormEnabledOk() (*bool, bool)`

GetPreChatFormEnabledOk returns a tuple with the PreChatFormEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreChatFormEnabled

`func (o *AddAssistantInboxResponse) SetPreChatFormEnabled(v bool)`

SetPreChatFormEnabled sets PreChatFormEnabled field to given value.

### HasPreChatFormEnabled

`func (o *AddAssistantInboxResponse) HasPreChatFormEnabled() bool`

HasPreChatFormEnabled returns a boolean if a field has been set.

### GetPreChatFormOptions

`func (o *AddAssistantInboxResponse) GetPreChatFormOptions() CampaignInboxPreChatFormOptions`

GetPreChatFormOptions returns the PreChatFormOptions field if non-nil, zero value otherwise.

### GetPreChatFormOptionsOk

`func (o *AddAssistantInboxResponse) GetPreChatFormOptionsOk() (*CampaignInboxPreChatFormOptions, bool)`

GetPreChatFormOptionsOk returns a tuple with the PreChatFormOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreChatFormOptions

`func (o *AddAssistantInboxResponse) SetPreChatFormOptions(v CampaignInboxPreChatFormOptions)`

SetPreChatFormOptions sets PreChatFormOptions field to given value.

### HasPreChatFormOptions

`func (o *AddAssistantInboxResponse) HasPreChatFormOptions() bool`

HasPreChatFormOptions returns a boolean if a field has been set.

### GetContinuityViaEmail

`func (o *AddAssistantInboxResponse) GetContinuityViaEmail() bool`

GetContinuityViaEmail returns the ContinuityViaEmail field if non-nil, zero value otherwise.

### GetContinuityViaEmailOk

`func (o *AddAssistantInboxResponse) GetContinuityViaEmailOk() (*bool, bool)`

GetContinuityViaEmailOk returns a tuple with the ContinuityViaEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinuityViaEmail

`func (o *AddAssistantInboxResponse) SetContinuityViaEmail(v bool)`

SetContinuityViaEmail sets ContinuityViaEmail field to given value.

### HasContinuityViaEmail

`func (o *AddAssistantInboxResponse) HasContinuityViaEmail() bool`

HasContinuityViaEmail returns a boolean if a field has been set.

### GetEnableInitialMessage

`func (o *AddAssistantInboxResponse) GetEnableInitialMessage() bool`

GetEnableInitialMessage returns the EnableInitialMessage field if non-nil, zero value otherwise.

### GetEnableInitialMessageOk

`func (o *AddAssistantInboxResponse) GetEnableInitialMessageOk() (*bool, bool)`

GetEnableInitialMessageOk returns a tuple with the EnableInitialMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableInitialMessage

`func (o *AddAssistantInboxResponse) SetEnableInitialMessage(v bool)`

SetEnableInitialMessage sets EnableInitialMessage field to given value.

### HasEnableInitialMessage

`func (o *AddAssistantInboxResponse) HasEnableInitialMessage() bool`

HasEnableInitialMessage returns a boolean if a field has been set.

### GetInitialMessageText

`func (o *AddAssistantInboxResponse) GetInitialMessageText() string`

GetInitialMessageText returns the InitialMessageText field if non-nil, zero value otherwise.

### GetInitialMessageTextOk

`func (o *AddAssistantInboxResponse) GetInitialMessageTextOk() (*string, bool)`

GetInitialMessageTextOk returns a tuple with the InitialMessageText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialMessageText

`func (o *AddAssistantInboxResponse) SetInitialMessageText(v string)`

SetInitialMessageText sets InitialMessageText field to given value.

### HasInitialMessageText

`func (o *AddAssistantInboxResponse) HasInitialMessageText() bool`

HasInitialMessageText returns a boolean if a field has been set.

### SetInitialMessageTextNil

`func (o *AddAssistantInboxResponse) SetInitialMessageTextNil(b bool)`

 SetInitialMessageTextNil sets the value for InitialMessageText to be an explicit nil

### UnsetInitialMessageText
`func (o *AddAssistantInboxResponse) UnsetInitialMessageText()`

UnsetInitialMessageText ensures that no value is present for InitialMessageText, not even an explicit nil
### GetInitialMessageButtons

`func (o *AddAssistantInboxResponse) GetInitialMessageButtons() []interface{}`

GetInitialMessageButtons returns the InitialMessageButtons field if non-nil, zero value otherwise.

### GetInitialMessageButtonsOk

`func (o *AddAssistantInboxResponse) GetInitialMessageButtonsOk() (*[]interface{}, bool)`

GetInitialMessageButtonsOk returns a tuple with the InitialMessageButtons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialMessageButtons

`func (o *AddAssistantInboxResponse) SetInitialMessageButtons(v []interface{})`

SetInitialMessageButtons sets InitialMessageButtons field to given value.

### HasInitialMessageButtons

`func (o *AddAssistantInboxResponse) HasInitialMessageButtons() bool`

HasInitialMessageButtons returns a boolean if a field has been set.

### GetMessagingServiceSid

`func (o *AddAssistantInboxResponse) GetMessagingServiceSid() string`

GetMessagingServiceSid returns the MessagingServiceSid field if non-nil, zero value otherwise.

### GetMessagingServiceSidOk

`func (o *AddAssistantInboxResponse) GetMessagingServiceSidOk() (*string, bool)`

GetMessagingServiceSidOk returns a tuple with the MessagingServiceSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServiceSid

`func (o *AddAssistantInboxResponse) SetMessagingServiceSid(v string)`

SetMessagingServiceSid sets MessagingServiceSid field to given value.

### HasMessagingServiceSid

`func (o *AddAssistantInboxResponse) HasMessagingServiceSid() bool`

HasMessagingServiceSid returns a boolean if a field has been set.

### SetMessagingServiceSidNil

`func (o *AddAssistantInboxResponse) SetMessagingServiceSidNil(b bool)`

 SetMessagingServiceSidNil sets the value for MessagingServiceSid to be an explicit nil

### UnsetMessagingServiceSid
`func (o *AddAssistantInboxResponse) UnsetMessagingServiceSid()`

UnsetMessagingServiceSid ensures that no value is present for MessagingServiceSid, not even an explicit nil
### GetPhoneNumber

`func (o *AddAssistantInboxResponse) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *AddAssistantInboxResponse) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *AddAssistantInboxResponse) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *AddAssistantInboxResponse) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *AddAssistantInboxResponse) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *AddAssistantInboxResponse) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetProvider

`func (o *AddAssistantInboxResponse) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *AddAssistantInboxResponse) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *AddAssistantInboxResponse) SetProvider(v string)`

SetProvider sets Provider field to given value.

### HasProvider

`func (o *AddAssistantInboxResponse) HasProvider() bool`

HasProvider returns a boolean if a field has been set.

### SetProviderNil

`func (o *AddAssistantInboxResponse) SetProviderNil(b bool)`

 SetProviderNil sets the value for Provider to be an explicit nil

### UnsetProvider
`func (o *AddAssistantInboxResponse) UnsetProvider()`

UnsetProvider ensures that no value is present for Provider, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


