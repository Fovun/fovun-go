# PortalConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowedLocales** | Pointer to [**[]PortalConfigAllowedLocalesInner**](PortalConfigAllowedLocalesInner.md) |  | [optional] 
**DefaultLocale** | Pointer to **string** |  | [optional] 
**Layout** | Pointer to **string** |  | [optional] 
**SocialProfiles** | Pointer to **map[string]interface{}** |  | [optional] 
**FooterText** | Pointer to **NullableString** |  | [optional] 
**FooterColumns** | Pointer to **[]interface{}** |  | [optional] 
**LocaleTranslations** | Pointer to **map[string]interface{}** |  | [optional] 
**PopularContent** | Pointer to **map[string]interface{}** |  | [optional] 
**Analytics** | Pointer to **map[string]interface{}** |  | [optional] 
**DisableSearchIndexing** | Pointer to **bool** |  | [optional] 

## Methods

### NewPortalConfig

`func NewPortalConfig() *PortalConfig`

NewPortalConfig instantiates a new PortalConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPortalConfigWithDefaults

`func NewPortalConfigWithDefaults() *PortalConfig`

NewPortalConfigWithDefaults instantiates a new PortalConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAllowedLocales

`func (o *PortalConfig) GetAllowedLocales() []PortalConfigAllowedLocalesInner`

GetAllowedLocales returns the AllowedLocales field if non-nil, zero value otherwise.

### GetAllowedLocalesOk

`func (o *PortalConfig) GetAllowedLocalesOk() (*[]PortalConfigAllowedLocalesInner, bool)`

GetAllowedLocalesOk returns a tuple with the AllowedLocales field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedLocales

`func (o *PortalConfig) SetAllowedLocales(v []PortalConfigAllowedLocalesInner)`

SetAllowedLocales sets AllowedLocales field to given value.

### HasAllowedLocales

`func (o *PortalConfig) HasAllowedLocales() bool`

HasAllowedLocales returns a boolean if a field has been set.

### GetDefaultLocale

`func (o *PortalConfig) GetDefaultLocale() string`

GetDefaultLocale returns the DefaultLocale field if non-nil, zero value otherwise.

### GetDefaultLocaleOk

`func (o *PortalConfig) GetDefaultLocaleOk() (*string, bool)`

GetDefaultLocaleOk returns a tuple with the DefaultLocale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultLocale

`func (o *PortalConfig) SetDefaultLocale(v string)`

SetDefaultLocale sets DefaultLocale field to given value.

### HasDefaultLocale

`func (o *PortalConfig) HasDefaultLocale() bool`

HasDefaultLocale returns a boolean if a field has been set.

### GetLayout

`func (o *PortalConfig) GetLayout() string`

GetLayout returns the Layout field if non-nil, zero value otherwise.

### GetLayoutOk

`func (o *PortalConfig) GetLayoutOk() (*string, bool)`

GetLayoutOk returns a tuple with the Layout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLayout

`func (o *PortalConfig) SetLayout(v string)`

SetLayout sets Layout field to given value.

### HasLayout

`func (o *PortalConfig) HasLayout() bool`

HasLayout returns a boolean if a field has been set.

### GetSocialProfiles

`func (o *PortalConfig) GetSocialProfiles() map[string]interface{}`

GetSocialProfiles returns the SocialProfiles field if non-nil, zero value otherwise.

### GetSocialProfilesOk

`func (o *PortalConfig) GetSocialProfilesOk() (*map[string]interface{}, bool)`

GetSocialProfilesOk returns a tuple with the SocialProfiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSocialProfiles

`func (o *PortalConfig) SetSocialProfiles(v map[string]interface{})`

SetSocialProfiles sets SocialProfiles field to given value.

### HasSocialProfiles

`func (o *PortalConfig) HasSocialProfiles() bool`

HasSocialProfiles returns a boolean if a field has been set.

### GetFooterText

`func (o *PortalConfig) GetFooterText() string`

GetFooterText returns the FooterText field if non-nil, zero value otherwise.

### GetFooterTextOk

`func (o *PortalConfig) GetFooterTextOk() (*string, bool)`

GetFooterTextOk returns a tuple with the FooterText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFooterText

`func (o *PortalConfig) SetFooterText(v string)`

SetFooterText sets FooterText field to given value.

### HasFooterText

`func (o *PortalConfig) HasFooterText() bool`

HasFooterText returns a boolean if a field has been set.

### SetFooterTextNil

`func (o *PortalConfig) SetFooterTextNil(b bool)`

 SetFooterTextNil sets the value for FooterText to be an explicit nil

### UnsetFooterText
`func (o *PortalConfig) UnsetFooterText()`

UnsetFooterText ensures that no value is present for FooterText, not even an explicit nil
### GetFooterColumns

`func (o *PortalConfig) GetFooterColumns() []interface{}`

GetFooterColumns returns the FooterColumns field if non-nil, zero value otherwise.

### GetFooterColumnsOk

`func (o *PortalConfig) GetFooterColumnsOk() (*[]interface{}, bool)`

GetFooterColumnsOk returns a tuple with the FooterColumns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFooterColumns

`func (o *PortalConfig) SetFooterColumns(v []interface{})`

SetFooterColumns sets FooterColumns field to given value.

### HasFooterColumns

`func (o *PortalConfig) HasFooterColumns() bool`

HasFooterColumns returns a boolean if a field has been set.

### GetLocaleTranslations

`func (o *PortalConfig) GetLocaleTranslations() map[string]interface{}`

GetLocaleTranslations returns the LocaleTranslations field if non-nil, zero value otherwise.

### GetLocaleTranslationsOk

`func (o *PortalConfig) GetLocaleTranslationsOk() (*map[string]interface{}, bool)`

GetLocaleTranslationsOk returns a tuple with the LocaleTranslations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocaleTranslations

`func (o *PortalConfig) SetLocaleTranslations(v map[string]interface{})`

SetLocaleTranslations sets LocaleTranslations field to given value.

### HasLocaleTranslations

`func (o *PortalConfig) HasLocaleTranslations() bool`

HasLocaleTranslations returns a boolean if a field has been set.

### GetPopularContent

`func (o *PortalConfig) GetPopularContent() map[string]interface{}`

GetPopularContent returns the PopularContent field if non-nil, zero value otherwise.

### GetPopularContentOk

`func (o *PortalConfig) GetPopularContentOk() (*map[string]interface{}, bool)`

GetPopularContentOk returns a tuple with the PopularContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopularContent

`func (o *PortalConfig) SetPopularContent(v map[string]interface{})`

SetPopularContent sets PopularContent field to given value.

### HasPopularContent

`func (o *PortalConfig) HasPopularContent() bool`

HasPopularContent returns a boolean if a field has been set.

### GetAnalytics

`func (o *PortalConfig) GetAnalytics() map[string]interface{}`

GetAnalytics returns the Analytics field if non-nil, zero value otherwise.

### GetAnalyticsOk

`func (o *PortalConfig) GetAnalyticsOk() (*map[string]interface{}, bool)`

GetAnalyticsOk returns a tuple with the Analytics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalytics

`func (o *PortalConfig) SetAnalytics(v map[string]interface{})`

SetAnalytics sets Analytics field to given value.

### HasAnalytics

`func (o *PortalConfig) HasAnalytics() bool`

HasAnalytics returns a boolean if a field has been set.

### GetDisableSearchIndexing

`func (o *PortalConfig) GetDisableSearchIndexing() bool`

GetDisableSearchIndexing returns the DisableSearchIndexing field if non-nil, zero value otherwise.

### GetDisableSearchIndexingOk

`func (o *PortalConfig) GetDisableSearchIndexingOk() (*bool, bool)`

GetDisableSearchIndexingOk returns a tuple with the DisableSearchIndexing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableSearchIndexing

`func (o *PortalConfig) SetDisableSearchIndexing(v bool)`

SetDisableSearchIndexing sets DisableSearchIndexing field to given value.

### HasDisableSearchIndexing

`func (o *PortalConfig) HasDisableSearchIndexing() bool`

HasDisableSearchIndexing returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


