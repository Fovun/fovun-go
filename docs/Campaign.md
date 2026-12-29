# Campaign

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**Inbox** | Pointer to [**CampaignInbox**](CampaignInbox.md) |  | [optional] 
**Message** | Pointer to **string** |  | [optional] 
**TemplateParams** | Pointer to **NullableString** |  | [optional] 
**CampaignStatus** | Pointer to **string** |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**CampaignType** | Pointer to **string** |  | [optional] 
**TriggerRules** | Pointer to [**CampaignTriggerRules**](CampaignTriggerRules.md) |  | [optional] 
**TriggerOnlyDuringBusinessHours** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewCampaign

`func NewCampaign() *Campaign`

NewCampaign instantiates a new Campaign object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCampaignWithDefaults

`func NewCampaignWithDefaults() *Campaign`

NewCampaignWithDefaults instantiates a new Campaign object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Campaign) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Campaign) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Campaign) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *Campaign) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *Campaign) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *Campaign) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *Campaign) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *Campaign) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetDescription

`func (o *Campaign) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Campaign) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Campaign) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *Campaign) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAccountId

`func (o *Campaign) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *Campaign) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *Campaign) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *Campaign) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetInbox

`func (o *Campaign) GetInbox() CampaignInbox`

GetInbox returns the Inbox field if non-nil, zero value otherwise.

### GetInboxOk

`func (o *Campaign) GetInboxOk() (*CampaignInbox, bool)`

GetInboxOk returns a tuple with the Inbox field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInbox

`func (o *Campaign) SetInbox(v CampaignInbox)`

SetInbox sets Inbox field to given value.

### HasInbox

`func (o *Campaign) HasInbox() bool`

HasInbox returns a boolean if a field has been set.

### GetMessage

`func (o *Campaign) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *Campaign) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *Campaign) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *Campaign) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetTemplateParams

`func (o *Campaign) GetTemplateParams() string`

GetTemplateParams returns the TemplateParams field if non-nil, zero value otherwise.

### GetTemplateParamsOk

`func (o *Campaign) GetTemplateParamsOk() (*string, bool)`

GetTemplateParamsOk returns a tuple with the TemplateParams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateParams

`func (o *Campaign) SetTemplateParams(v string)`

SetTemplateParams sets TemplateParams field to given value.

### HasTemplateParams

`func (o *Campaign) HasTemplateParams() bool`

HasTemplateParams returns a boolean if a field has been set.

### SetTemplateParamsNil

`func (o *Campaign) SetTemplateParamsNil(b bool)`

 SetTemplateParamsNil sets the value for TemplateParams to be an explicit nil

### UnsetTemplateParams
`func (o *Campaign) UnsetTemplateParams()`

UnsetTemplateParams ensures that no value is present for TemplateParams, not even an explicit nil
### GetCampaignStatus

`func (o *Campaign) GetCampaignStatus() string`

GetCampaignStatus returns the CampaignStatus field if non-nil, zero value otherwise.

### GetCampaignStatusOk

`func (o *Campaign) GetCampaignStatusOk() (*string, bool)`

GetCampaignStatusOk returns a tuple with the CampaignStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignStatus

`func (o *Campaign) SetCampaignStatus(v string)`

SetCampaignStatus sets CampaignStatus field to given value.

### HasCampaignStatus

`func (o *Campaign) HasCampaignStatus() bool`

HasCampaignStatus returns a boolean if a field has been set.

### GetEnabled

`func (o *Campaign) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *Campaign) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *Campaign) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *Campaign) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetCampaignType

`func (o *Campaign) GetCampaignType() string`

GetCampaignType returns the CampaignType field if non-nil, zero value otherwise.

### GetCampaignTypeOk

`func (o *Campaign) GetCampaignTypeOk() (*string, bool)`

GetCampaignTypeOk returns a tuple with the CampaignType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCampaignType

`func (o *Campaign) SetCampaignType(v string)`

SetCampaignType sets CampaignType field to given value.

### HasCampaignType

`func (o *Campaign) HasCampaignType() bool`

HasCampaignType returns a boolean if a field has been set.

### GetTriggerRules

`func (o *Campaign) GetTriggerRules() CampaignTriggerRules`

GetTriggerRules returns the TriggerRules field if non-nil, zero value otherwise.

### GetTriggerRulesOk

`func (o *Campaign) GetTriggerRulesOk() (*CampaignTriggerRules, bool)`

GetTriggerRulesOk returns a tuple with the TriggerRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggerRules

`func (o *Campaign) SetTriggerRules(v CampaignTriggerRules)`

SetTriggerRules sets TriggerRules field to given value.

### HasTriggerRules

`func (o *Campaign) HasTriggerRules() bool`

HasTriggerRules returns a boolean if a field has been set.

### GetTriggerOnlyDuringBusinessHours

`func (o *Campaign) GetTriggerOnlyDuringBusinessHours() bool`

GetTriggerOnlyDuringBusinessHours returns the TriggerOnlyDuringBusinessHours field if non-nil, zero value otherwise.

### GetTriggerOnlyDuringBusinessHoursOk

`func (o *Campaign) GetTriggerOnlyDuringBusinessHoursOk() (*bool, bool)`

GetTriggerOnlyDuringBusinessHoursOk returns a tuple with the TriggerOnlyDuringBusinessHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggerOnlyDuringBusinessHours

`func (o *Campaign) SetTriggerOnlyDuringBusinessHours(v bool)`

SetTriggerOnlyDuringBusinessHours sets TriggerOnlyDuringBusinessHours field to given value.

### HasTriggerOnlyDuringBusinessHours

`func (o *Campaign) HasTriggerOnlyDuringBusinessHours() bool`

HasTriggerOnlyDuringBusinessHours returns a boolean if a field has been set.

### GetCreatedAt

`func (o *Campaign) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Campaign) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Campaign) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *Campaign) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *Campaign) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Campaign) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Campaign) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *Campaign) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


