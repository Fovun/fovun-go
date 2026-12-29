# GetPostStatisticsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Clicks** | Pointer to **[]interface{}** |  | [optional] 
**Engagement** | Pointer to [**GetPostStatisticsResponseEngagement**](GetPostStatisticsResponseEngagement.md) |  | [optional] 
**EngagementError** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewGetPostStatisticsResponse

`func NewGetPostStatisticsResponse() *GetPostStatisticsResponse`

NewGetPostStatisticsResponse instantiates a new GetPostStatisticsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetPostStatisticsResponseWithDefaults

`func NewGetPostStatisticsResponseWithDefaults() *GetPostStatisticsResponse`

NewGetPostStatisticsResponseWithDefaults instantiates a new GetPostStatisticsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClicks

`func (o *GetPostStatisticsResponse) GetClicks() []interface{}`

GetClicks returns the Clicks field if non-nil, zero value otherwise.

### GetClicksOk

`func (o *GetPostStatisticsResponse) GetClicksOk() (*[]interface{}, bool)`

GetClicksOk returns a tuple with the Clicks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClicks

`func (o *GetPostStatisticsResponse) SetClicks(v []interface{})`

SetClicks sets Clicks field to given value.

### HasClicks

`func (o *GetPostStatisticsResponse) HasClicks() bool`

HasClicks returns a boolean if a field has been set.

### GetEngagement

`func (o *GetPostStatisticsResponse) GetEngagement() GetPostStatisticsResponseEngagement`

GetEngagement returns the Engagement field if non-nil, zero value otherwise.

### GetEngagementOk

`func (o *GetPostStatisticsResponse) GetEngagementOk() (*GetPostStatisticsResponseEngagement, bool)`

GetEngagementOk returns a tuple with the Engagement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngagement

`func (o *GetPostStatisticsResponse) SetEngagement(v GetPostStatisticsResponseEngagement)`

SetEngagement sets Engagement field to given value.

### HasEngagement

`func (o *GetPostStatisticsResponse) HasEngagement() bool`

HasEngagement returns a boolean if a field has been set.

### GetEngagementError

`func (o *GetPostStatisticsResponse) GetEngagementError() string`

GetEngagementError returns the EngagementError field if non-nil, zero value otherwise.

### GetEngagementErrorOk

`func (o *GetPostStatisticsResponse) GetEngagementErrorOk() (*string, bool)`

GetEngagementErrorOk returns a tuple with the EngagementError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngagementError

`func (o *GetPostStatisticsResponse) SetEngagementError(v string)`

SetEngagementError sets EngagementError field to given value.

### HasEngagementError

`func (o *GetPostStatisticsResponse) HasEngagementError() bool`

HasEngagementError returns a boolean if a field has been set.

### SetEngagementErrorNil

`func (o *GetPostStatisticsResponse) SetEngagementErrorNil(b bool)`

 SetEngagementErrorNil sets the value for EngagementError to be an explicit nil

### UnsetEngagementError
`func (o *GetPostStatisticsResponse) UnsetEngagementError()`

UnsetEngagementError ensures that no value is present for EngagementError, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


