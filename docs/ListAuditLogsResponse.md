# ListAuditLogsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PerPage** | Pointer to **int32** |  | [optional] 
**TotalEntries** | Pointer to **int32** |  | [optional] 
**CurrentPage** | Pointer to **int32** |  | [optional] 
**AuditLogs** | Pointer to [**[]ListAuditLogsResponseAuditLogsInner**](ListAuditLogsResponseAuditLogsInner.md) |  | [optional] 

## Methods

### NewListAuditLogsResponse

`func NewListAuditLogsResponse() *ListAuditLogsResponse`

NewListAuditLogsResponse instantiates a new ListAuditLogsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAuditLogsResponseWithDefaults

`func NewListAuditLogsResponseWithDefaults() *ListAuditLogsResponse`

NewListAuditLogsResponseWithDefaults instantiates a new ListAuditLogsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPerPage

`func (o *ListAuditLogsResponse) GetPerPage() int32`

GetPerPage returns the PerPage field if non-nil, zero value otherwise.

### GetPerPageOk

`func (o *ListAuditLogsResponse) GetPerPageOk() (*int32, bool)`

GetPerPageOk returns a tuple with the PerPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerPage

`func (o *ListAuditLogsResponse) SetPerPage(v int32)`

SetPerPage sets PerPage field to given value.

### HasPerPage

`func (o *ListAuditLogsResponse) HasPerPage() bool`

HasPerPage returns a boolean if a field has been set.

### GetTotalEntries

`func (o *ListAuditLogsResponse) GetTotalEntries() int32`

GetTotalEntries returns the TotalEntries field if non-nil, zero value otherwise.

### GetTotalEntriesOk

`func (o *ListAuditLogsResponse) GetTotalEntriesOk() (*int32, bool)`

GetTotalEntriesOk returns a tuple with the TotalEntries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEntries

`func (o *ListAuditLogsResponse) SetTotalEntries(v int32)`

SetTotalEntries sets TotalEntries field to given value.

### HasTotalEntries

`func (o *ListAuditLogsResponse) HasTotalEntries() bool`

HasTotalEntries returns a boolean if a field has been set.

### GetCurrentPage

`func (o *ListAuditLogsResponse) GetCurrentPage() int32`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *ListAuditLogsResponse) GetCurrentPageOk() (*int32, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *ListAuditLogsResponse) SetCurrentPage(v int32)`

SetCurrentPage sets CurrentPage field to given value.

### HasCurrentPage

`func (o *ListAuditLogsResponse) HasCurrentPage() bool`

HasCurrentPage returns a boolean if a field has been set.

### GetAuditLogs

`func (o *ListAuditLogsResponse) GetAuditLogs() []ListAuditLogsResponseAuditLogsInner`

GetAuditLogs returns the AuditLogs field if non-nil, zero value otherwise.

### GetAuditLogsOk

`func (o *ListAuditLogsResponse) GetAuditLogsOk() (*[]ListAuditLogsResponseAuditLogsInner, bool)`

GetAuditLogsOk returns a tuple with the AuditLogs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditLogs

`func (o *ListAuditLogsResponse) SetAuditLogs(v []ListAuditLogsResponseAuditLogsInner)`

SetAuditLogs sets AuditLogs field to given value.

### HasAuditLogs

`func (o *ListAuditLogsResponse) HasAuditLogs() bool`

HasAuditLogs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


