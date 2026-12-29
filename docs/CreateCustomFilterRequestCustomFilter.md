# CreateCustomFilterRequestCustomFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**FilterType** | Pointer to **string** |  | [optional] 
**Query** | Pointer to [**CreateCustomFilterRequestCustomFilterQuery**](CreateCustomFilterRequestCustomFilterQuery.md) |  | [optional] 

## Methods

### NewCreateCustomFilterRequestCustomFilter

`func NewCreateCustomFilterRequestCustomFilter() *CreateCustomFilterRequestCustomFilter`

NewCreateCustomFilterRequestCustomFilter instantiates a new CreateCustomFilterRequestCustomFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCustomFilterRequestCustomFilterWithDefaults

`func NewCreateCustomFilterRequestCustomFilterWithDefaults() *CreateCustomFilterRequestCustomFilter`

NewCreateCustomFilterRequestCustomFilterWithDefaults instantiates a new CreateCustomFilterRequestCustomFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateCustomFilterRequestCustomFilter) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateCustomFilterRequestCustomFilter) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateCustomFilterRequestCustomFilter) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateCustomFilterRequestCustomFilter) HasName() bool`

HasName returns a boolean if a field has been set.

### GetFilterType

`func (o *CreateCustomFilterRequestCustomFilter) GetFilterType() string`

GetFilterType returns the FilterType field if non-nil, zero value otherwise.

### GetFilterTypeOk

`func (o *CreateCustomFilterRequestCustomFilter) GetFilterTypeOk() (*string, bool)`

GetFilterTypeOk returns a tuple with the FilterType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterType

`func (o *CreateCustomFilterRequestCustomFilter) SetFilterType(v string)`

SetFilterType sets FilterType field to given value.

### HasFilterType

`func (o *CreateCustomFilterRequestCustomFilter) HasFilterType() bool`

HasFilterType returns a boolean if a field has been set.

### GetQuery

`func (o *CreateCustomFilterRequestCustomFilter) GetQuery() CreateCustomFilterRequestCustomFilterQuery`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *CreateCustomFilterRequestCustomFilter) GetQueryOk() (*CreateCustomFilterRequestCustomFilterQuery, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *CreateCustomFilterRequestCustomFilter) SetQuery(v CreateCustomFilterRequestCustomFilterQuery)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *CreateCustomFilterRequestCustomFilter) HasQuery() bool`

HasQuery returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


