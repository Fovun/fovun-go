# ListMediaResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pages** | Pointer to **int32** |  | [optional] 
**Results** | Pointer to [**[]ListMediaResponseResultsInner**](ListMediaResponseResultsInner.md) |  | [optional] 

## Methods

### NewListMediaResponse

`func NewListMediaResponse() *ListMediaResponse`

NewListMediaResponse instantiates a new ListMediaResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListMediaResponseWithDefaults

`func NewListMediaResponseWithDefaults() *ListMediaResponse`

NewListMediaResponseWithDefaults instantiates a new ListMediaResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPages

`func (o *ListMediaResponse) GetPages() int32`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *ListMediaResponse) GetPagesOk() (*int32, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *ListMediaResponse) SetPages(v int32)`

SetPages sets Pages field to given value.

### HasPages

`func (o *ListMediaResponse) HasPages() bool`

HasPages returns a boolean if a field has been set.

### GetResults

`func (o *ListMediaResponse) GetResults() []ListMediaResponseResultsInner`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *ListMediaResponse) GetResultsOk() (*[]ListMediaResponseResultsInner, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *ListMediaResponse) SetResults(v []ListMediaResponseResultsInner)`

SetResults sets Results field to given value.

### HasResults

`func (o *ListMediaResponse) HasResults() bool`

HasResults returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


