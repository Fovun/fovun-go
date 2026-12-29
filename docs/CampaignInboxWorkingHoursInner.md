# CampaignInboxWorkingHoursInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DayOfWeek** | Pointer to **int32** |  | [optional] 
**ClosedAllDay** | Pointer to **bool** |  | [optional] 
**OpenHour** | Pointer to **NullableString** |  | [optional] 
**OpenMinutes** | Pointer to **NullableString** |  | [optional] 
**CloseHour** | Pointer to **NullableString** |  | [optional] 
**CloseMinutes** | Pointer to **NullableString** |  | [optional] 
**OpenAllDay** | Pointer to **bool** |  | [optional] 

## Methods

### NewCampaignInboxWorkingHoursInner

`func NewCampaignInboxWorkingHoursInner() *CampaignInboxWorkingHoursInner`

NewCampaignInboxWorkingHoursInner instantiates a new CampaignInboxWorkingHoursInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCampaignInboxWorkingHoursInnerWithDefaults

`func NewCampaignInboxWorkingHoursInnerWithDefaults() *CampaignInboxWorkingHoursInner`

NewCampaignInboxWorkingHoursInnerWithDefaults instantiates a new CampaignInboxWorkingHoursInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDayOfWeek

`func (o *CampaignInboxWorkingHoursInner) GetDayOfWeek() int32`

GetDayOfWeek returns the DayOfWeek field if non-nil, zero value otherwise.

### GetDayOfWeekOk

`func (o *CampaignInboxWorkingHoursInner) GetDayOfWeekOk() (*int32, bool)`

GetDayOfWeekOk returns a tuple with the DayOfWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDayOfWeek

`func (o *CampaignInboxWorkingHoursInner) SetDayOfWeek(v int32)`

SetDayOfWeek sets DayOfWeek field to given value.

### HasDayOfWeek

`func (o *CampaignInboxWorkingHoursInner) HasDayOfWeek() bool`

HasDayOfWeek returns a boolean if a field has been set.

### GetClosedAllDay

`func (o *CampaignInboxWorkingHoursInner) GetClosedAllDay() bool`

GetClosedAllDay returns the ClosedAllDay field if non-nil, zero value otherwise.

### GetClosedAllDayOk

`func (o *CampaignInboxWorkingHoursInner) GetClosedAllDayOk() (*bool, bool)`

GetClosedAllDayOk returns a tuple with the ClosedAllDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosedAllDay

`func (o *CampaignInboxWorkingHoursInner) SetClosedAllDay(v bool)`

SetClosedAllDay sets ClosedAllDay field to given value.

### HasClosedAllDay

`func (o *CampaignInboxWorkingHoursInner) HasClosedAllDay() bool`

HasClosedAllDay returns a boolean if a field has been set.

### GetOpenHour

`func (o *CampaignInboxWorkingHoursInner) GetOpenHour() string`

GetOpenHour returns the OpenHour field if non-nil, zero value otherwise.

### GetOpenHourOk

`func (o *CampaignInboxWorkingHoursInner) GetOpenHourOk() (*string, bool)`

GetOpenHourOk returns a tuple with the OpenHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpenHour

`func (o *CampaignInboxWorkingHoursInner) SetOpenHour(v string)`

SetOpenHour sets OpenHour field to given value.

### HasOpenHour

`func (o *CampaignInboxWorkingHoursInner) HasOpenHour() bool`

HasOpenHour returns a boolean if a field has been set.

### SetOpenHourNil

`func (o *CampaignInboxWorkingHoursInner) SetOpenHourNil(b bool)`

 SetOpenHourNil sets the value for OpenHour to be an explicit nil

### UnsetOpenHour
`func (o *CampaignInboxWorkingHoursInner) UnsetOpenHour()`

UnsetOpenHour ensures that no value is present for OpenHour, not even an explicit nil
### GetOpenMinutes

`func (o *CampaignInboxWorkingHoursInner) GetOpenMinutes() string`

GetOpenMinutes returns the OpenMinutes field if non-nil, zero value otherwise.

### GetOpenMinutesOk

`func (o *CampaignInboxWorkingHoursInner) GetOpenMinutesOk() (*string, bool)`

GetOpenMinutesOk returns a tuple with the OpenMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpenMinutes

`func (o *CampaignInboxWorkingHoursInner) SetOpenMinutes(v string)`

SetOpenMinutes sets OpenMinutes field to given value.

### HasOpenMinutes

`func (o *CampaignInboxWorkingHoursInner) HasOpenMinutes() bool`

HasOpenMinutes returns a boolean if a field has been set.

### SetOpenMinutesNil

`func (o *CampaignInboxWorkingHoursInner) SetOpenMinutesNil(b bool)`

 SetOpenMinutesNil sets the value for OpenMinutes to be an explicit nil

### UnsetOpenMinutes
`func (o *CampaignInboxWorkingHoursInner) UnsetOpenMinutes()`

UnsetOpenMinutes ensures that no value is present for OpenMinutes, not even an explicit nil
### GetCloseHour

`func (o *CampaignInboxWorkingHoursInner) GetCloseHour() string`

GetCloseHour returns the CloseHour field if non-nil, zero value otherwise.

### GetCloseHourOk

`func (o *CampaignInboxWorkingHoursInner) GetCloseHourOk() (*string, bool)`

GetCloseHourOk returns a tuple with the CloseHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloseHour

`func (o *CampaignInboxWorkingHoursInner) SetCloseHour(v string)`

SetCloseHour sets CloseHour field to given value.

### HasCloseHour

`func (o *CampaignInboxWorkingHoursInner) HasCloseHour() bool`

HasCloseHour returns a boolean if a field has been set.

### SetCloseHourNil

`func (o *CampaignInboxWorkingHoursInner) SetCloseHourNil(b bool)`

 SetCloseHourNil sets the value for CloseHour to be an explicit nil

### UnsetCloseHour
`func (o *CampaignInboxWorkingHoursInner) UnsetCloseHour()`

UnsetCloseHour ensures that no value is present for CloseHour, not even an explicit nil
### GetCloseMinutes

`func (o *CampaignInboxWorkingHoursInner) GetCloseMinutes() string`

GetCloseMinutes returns the CloseMinutes field if non-nil, zero value otherwise.

### GetCloseMinutesOk

`func (o *CampaignInboxWorkingHoursInner) GetCloseMinutesOk() (*string, bool)`

GetCloseMinutesOk returns a tuple with the CloseMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloseMinutes

`func (o *CampaignInboxWorkingHoursInner) SetCloseMinutes(v string)`

SetCloseMinutes sets CloseMinutes field to given value.

### HasCloseMinutes

`func (o *CampaignInboxWorkingHoursInner) HasCloseMinutes() bool`

HasCloseMinutes returns a boolean if a field has been set.

### SetCloseMinutesNil

`func (o *CampaignInboxWorkingHoursInner) SetCloseMinutesNil(b bool)`

 SetCloseMinutesNil sets the value for CloseMinutes to be an explicit nil

### UnsetCloseMinutes
`func (o *CampaignInboxWorkingHoursInner) UnsetCloseMinutes()`

UnsetCloseMinutes ensures that no value is present for CloseMinutes, not even an explicit nil
### GetOpenAllDay

`func (o *CampaignInboxWorkingHoursInner) GetOpenAllDay() bool`

GetOpenAllDay returns the OpenAllDay field if non-nil, zero value otherwise.

### GetOpenAllDayOk

`func (o *CampaignInboxWorkingHoursInner) GetOpenAllDayOk() (*bool, bool)`

GetOpenAllDayOk returns a tuple with the OpenAllDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpenAllDay

`func (o *CampaignInboxWorkingHoursInner) SetOpenAllDay(v bool)`

SetOpenAllDay sets OpenAllDay field to given value.

### HasOpenAllDay

`func (o *CampaignInboxWorkingHoursInner) HasOpenAllDay() bool`

HasOpenAllDay returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


