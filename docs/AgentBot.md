# AgentBot

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Thumbnail** | Pointer to **string** |  | [optional] 
**OutgoingUrl** | Pointer to **string** |  | [optional] 
**BotType** | Pointer to **string** |  | [optional] 
**BotConfig** | Pointer to **map[string]interface{}** |  | [optional] 
**AccountId** | Pointer to **int32** |  | [optional] 
**AccessToken** | Pointer to **string** |  | [optional] 
**SystemBot** | Pointer to **bool** |  | [optional] 

## Methods

### NewAgentBot

`func NewAgentBot() *AgentBot`

NewAgentBot instantiates a new AgentBot object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAgentBotWithDefaults

`func NewAgentBotWithDefaults() *AgentBot`

NewAgentBotWithDefaults instantiates a new AgentBot object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AgentBot) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AgentBot) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AgentBot) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *AgentBot) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *AgentBot) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AgentBot) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AgentBot) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AgentBot) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *AgentBot) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AgentBot) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AgentBot) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AgentBot) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetThumbnail

`func (o *AgentBot) GetThumbnail() string`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *AgentBot) GetThumbnailOk() (*string, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *AgentBot) SetThumbnail(v string)`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *AgentBot) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### GetOutgoingUrl

`func (o *AgentBot) GetOutgoingUrl() string`

GetOutgoingUrl returns the OutgoingUrl field if non-nil, zero value otherwise.

### GetOutgoingUrlOk

`func (o *AgentBot) GetOutgoingUrlOk() (*string, bool)`

GetOutgoingUrlOk returns a tuple with the OutgoingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutgoingUrl

`func (o *AgentBot) SetOutgoingUrl(v string)`

SetOutgoingUrl sets OutgoingUrl field to given value.

### HasOutgoingUrl

`func (o *AgentBot) HasOutgoingUrl() bool`

HasOutgoingUrl returns a boolean if a field has been set.

### GetBotType

`func (o *AgentBot) GetBotType() string`

GetBotType returns the BotType field if non-nil, zero value otherwise.

### GetBotTypeOk

`func (o *AgentBot) GetBotTypeOk() (*string, bool)`

GetBotTypeOk returns a tuple with the BotType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotType

`func (o *AgentBot) SetBotType(v string)`

SetBotType sets BotType field to given value.

### HasBotType

`func (o *AgentBot) HasBotType() bool`

HasBotType returns a boolean if a field has been set.

### GetBotConfig

`func (o *AgentBot) GetBotConfig() map[string]interface{}`

GetBotConfig returns the BotConfig field if non-nil, zero value otherwise.

### GetBotConfigOk

`func (o *AgentBot) GetBotConfigOk() (*map[string]interface{}, bool)`

GetBotConfigOk returns a tuple with the BotConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotConfig

`func (o *AgentBot) SetBotConfig(v map[string]interface{})`

SetBotConfig sets BotConfig field to given value.

### HasBotConfig

`func (o *AgentBot) HasBotConfig() bool`

HasBotConfig returns a boolean if a field has been set.

### GetAccountId

`func (o *AgentBot) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *AgentBot) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *AgentBot) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *AgentBot) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAccessToken

`func (o *AgentBot) GetAccessToken() string`

GetAccessToken returns the AccessToken field if non-nil, zero value otherwise.

### GetAccessTokenOk

`func (o *AgentBot) GetAccessTokenOk() (*string, bool)`

GetAccessTokenOk returns a tuple with the AccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessToken

`func (o *AgentBot) SetAccessToken(v string)`

SetAccessToken sets AccessToken field to given value.

### HasAccessToken

`func (o *AgentBot) HasAccessToken() bool`

HasAccessToken returns a boolean if a field has been set.

### GetSystemBot

`func (o *AgentBot) GetSystemBot() bool`

GetSystemBot returns the SystemBot field if non-nil, zero value otherwise.

### GetSystemBotOk

`func (o *AgentBot) GetSystemBotOk() (*bool, bool)`

GetSystemBotOk returns a tuple with the SystemBot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSystemBot

`func (o *AgentBot) SetSystemBot(v bool)`

SetSystemBot sets SystemBot field to given value.

### HasSystemBot

`func (o *AgentBot) HasSystemBot() bool`

HasSystemBot returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


