# UpdateTeamRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Team** | Pointer to [**UpdateCampaignRequestCampaign**](UpdateCampaignRequestCampaign.md) |  | [optional] 

## Methods

### NewUpdateTeamRequest

`func NewUpdateTeamRequest() *UpdateTeamRequest`

NewUpdateTeamRequest instantiates a new UpdateTeamRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateTeamRequestWithDefaults

`func NewUpdateTeamRequestWithDefaults() *UpdateTeamRequest`

NewUpdateTeamRequestWithDefaults instantiates a new UpdateTeamRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTeam

`func (o *UpdateTeamRequest) GetTeam() UpdateCampaignRequestCampaign`

GetTeam returns the Team field if non-nil, zero value otherwise.

### GetTeamOk

`func (o *UpdateTeamRequest) GetTeamOk() (*UpdateCampaignRequestCampaign, bool)`

GetTeamOk returns a tuple with the Team field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeam

`func (o *UpdateTeamRequest) SetTeam(v UpdateCampaignRequestCampaign)`

SetTeam sets Team field to given value.

### HasTeam

`func (o *UpdateTeamRequest) HasTeam() bool`

HasTeam returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


