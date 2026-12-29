# CreateTeamRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Team** | Pointer to [**CreateTeamRequestTeam**](CreateTeamRequestTeam.md) |  | [optional] 

## Methods

### NewCreateTeamRequest

`func NewCreateTeamRequest() *CreateTeamRequest`

NewCreateTeamRequest instantiates a new CreateTeamRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateTeamRequestWithDefaults

`func NewCreateTeamRequestWithDefaults() *CreateTeamRequest`

NewCreateTeamRequestWithDefaults instantiates a new CreateTeamRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTeam

`func (o *CreateTeamRequest) GetTeam() CreateTeamRequestTeam`

GetTeam returns the Team field if non-nil, zero value otherwise.

### GetTeamOk

`func (o *CreateTeamRequest) GetTeamOk() (*CreateTeamRequestTeam, bool)`

GetTeamOk returns a tuple with the Team field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeam

`func (o *CreateTeamRequest) SetTeam(v CreateTeamRequestTeam)`

SetTeam sets Team field to given value.

### HasTeam

`func (o *CreateTeamRequest) HasTeam() bool`

HasTeam returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


