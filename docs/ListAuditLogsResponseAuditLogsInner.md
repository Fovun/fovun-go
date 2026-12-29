# ListAuditLogsResponseAuditLogsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AuditableId** | Pointer to **int32** |  | [optional] 
**AuditableType** | Pointer to **string** |  | [optional] 
**Auditable** | Pointer to **NullableString** |  | [optional] 
**AssociatedId** | Pointer to **int32** |  | [optional] 
**AssociatedType** | Pointer to **string** |  | [optional] 
**UserId** | Pointer to **NullableString** |  | [optional] 
**UserType** | Pointer to **NullableString** |  | [optional] 
**Username** | Pointer to **NullableString** |  | [optional] 
**Action** | Pointer to **string** |  | [optional] 
**AuditedChanges** | Pointer to [**ListAuditLogsResponseAuditLogsInnerAuditedChanges**](ListAuditLogsResponseAuditLogsInnerAuditedChanges.md) |  | [optional] 
**Version** | Pointer to **int32** |  | [optional] 
**Comment** | Pointer to **NullableString** |  | [optional] 
**RequestUuid** | Pointer to **string** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**RemoteAddress** | Pointer to **string** |  | [optional] 

## Methods

### NewListAuditLogsResponseAuditLogsInner

`func NewListAuditLogsResponseAuditLogsInner() *ListAuditLogsResponseAuditLogsInner`

NewListAuditLogsResponseAuditLogsInner instantiates a new ListAuditLogsResponseAuditLogsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAuditLogsResponseAuditLogsInnerWithDefaults

`func NewListAuditLogsResponseAuditLogsInnerWithDefaults() *ListAuditLogsResponseAuditLogsInner`

NewListAuditLogsResponseAuditLogsInnerWithDefaults instantiates a new ListAuditLogsResponseAuditLogsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListAuditLogsResponseAuditLogsInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListAuditLogsResponseAuditLogsInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListAuditLogsResponseAuditLogsInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAuditableId

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditableId() int32`

GetAuditableId returns the AuditableId field if non-nil, zero value otherwise.

### GetAuditableIdOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditableIdOk() (*int32, bool)`

GetAuditableIdOk returns a tuple with the AuditableId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditableId

`func (o *ListAuditLogsResponseAuditLogsInner) SetAuditableId(v int32)`

SetAuditableId sets AuditableId field to given value.

### HasAuditableId

`func (o *ListAuditLogsResponseAuditLogsInner) HasAuditableId() bool`

HasAuditableId returns a boolean if a field has been set.

### GetAuditableType

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditableType() string`

GetAuditableType returns the AuditableType field if non-nil, zero value otherwise.

### GetAuditableTypeOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditableTypeOk() (*string, bool)`

GetAuditableTypeOk returns a tuple with the AuditableType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditableType

`func (o *ListAuditLogsResponseAuditLogsInner) SetAuditableType(v string)`

SetAuditableType sets AuditableType field to given value.

### HasAuditableType

`func (o *ListAuditLogsResponseAuditLogsInner) HasAuditableType() bool`

HasAuditableType returns a boolean if a field has been set.

### GetAuditable

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditable() string`

GetAuditable returns the Auditable field if non-nil, zero value otherwise.

### GetAuditableOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditableOk() (*string, bool)`

GetAuditableOk returns a tuple with the Auditable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditable

`func (o *ListAuditLogsResponseAuditLogsInner) SetAuditable(v string)`

SetAuditable sets Auditable field to given value.

### HasAuditable

`func (o *ListAuditLogsResponseAuditLogsInner) HasAuditable() bool`

HasAuditable returns a boolean if a field has been set.

### SetAuditableNil

`func (o *ListAuditLogsResponseAuditLogsInner) SetAuditableNil(b bool)`

 SetAuditableNil sets the value for Auditable to be an explicit nil

### UnsetAuditable
`func (o *ListAuditLogsResponseAuditLogsInner) UnsetAuditable()`

UnsetAuditable ensures that no value is present for Auditable, not even an explicit nil
### GetAssociatedId

`func (o *ListAuditLogsResponseAuditLogsInner) GetAssociatedId() int32`

GetAssociatedId returns the AssociatedId field if non-nil, zero value otherwise.

### GetAssociatedIdOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAssociatedIdOk() (*int32, bool)`

GetAssociatedIdOk returns a tuple with the AssociatedId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssociatedId

`func (o *ListAuditLogsResponseAuditLogsInner) SetAssociatedId(v int32)`

SetAssociatedId sets AssociatedId field to given value.

### HasAssociatedId

`func (o *ListAuditLogsResponseAuditLogsInner) HasAssociatedId() bool`

HasAssociatedId returns a boolean if a field has been set.

### GetAssociatedType

`func (o *ListAuditLogsResponseAuditLogsInner) GetAssociatedType() string`

GetAssociatedType returns the AssociatedType field if non-nil, zero value otherwise.

### GetAssociatedTypeOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAssociatedTypeOk() (*string, bool)`

GetAssociatedTypeOk returns a tuple with the AssociatedType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssociatedType

`func (o *ListAuditLogsResponseAuditLogsInner) SetAssociatedType(v string)`

SetAssociatedType sets AssociatedType field to given value.

### HasAssociatedType

`func (o *ListAuditLogsResponseAuditLogsInner) HasAssociatedType() bool`

HasAssociatedType returns a boolean if a field has been set.

### GetUserId

`func (o *ListAuditLogsResponseAuditLogsInner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *ListAuditLogsResponseAuditLogsInner) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *ListAuditLogsResponseAuditLogsInner) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### SetUserIdNil

`func (o *ListAuditLogsResponseAuditLogsInner) SetUserIdNil(b bool)`

 SetUserIdNil sets the value for UserId to be an explicit nil

### UnsetUserId
`func (o *ListAuditLogsResponseAuditLogsInner) UnsetUserId()`

UnsetUserId ensures that no value is present for UserId, not even an explicit nil
### GetUserType

`func (o *ListAuditLogsResponseAuditLogsInner) GetUserType() string`

GetUserType returns the UserType field if non-nil, zero value otherwise.

### GetUserTypeOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetUserTypeOk() (*string, bool)`

GetUserTypeOk returns a tuple with the UserType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserType

`func (o *ListAuditLogsResponseAuditLogsInner) SetUserType(v string)`

SetUserType sets UserType field to given value.

### HasUserType

`func (o *ListAuditLogsResponseAuditLogsInner) HasUserType() bool`

HasUserType returns a boolean if a field has been set.

### SetUserTypeNil

`func (o *ListAuditLogsResponseAuditLogsInner) SetUserTypeNil(b bool)`

 SetUserTypeNil sets the value for UserType to be an explicit nil

### UnsetUserType
`func (o *ListAuditLogsResponseAuditLogsInner) UnsetUserType()`

UnsetUserType ensures that no value is present for UserType, not even an explicit nil
### GetUsername

`func (o *ListAuditLogsResponseAuditLogsInner) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ListAuditLogsResponseAuditLogsInner) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ListAuditLogsResponseAuditLogsInner) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### SetUsernameNil

`func (o *ListAuditLogsResponseAuditLogsInner) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *ListAuditLogsResponseAuditLogsInner) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil
### GetAction

`func (o *ListAuditLogsResponseAuditLogsInner) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ListAuditLogsResponseAuditLogsInner) SetAction(v string)`

SetAction sets Action field to given value.

### HasAction

`func (o *ListAuditLogsResponseAuditLogsInner) HasAction() bool`

HasAction returns a boolean if a field has been set.

### GetAuditedChanges

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditedChanges() ListAuditLogsResponseAuditLogsInnerAuditedChanges`

GetAuditedChanges returns the AuditedChanges field if non-nil, zero value otherwise.

### GetAuditedChangesOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetAuditedChangesOk() (*ListAuditLogsResponseAuditLogsInnerAuditedChanges, bool)`

GetAuditedChangesOk returns a tuple with the AuditedChanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditedChanges

`func (o *ListAuditLogsResponseAuditLogsInner) SetAuditedChanges(v ListAuditLogsResponseAuditLogsInnerAuditedChanges)`

SetAuditedChanges sets AuditedChanges field to given value.

### HasAuditedChanges

`func (o *ListAuditLogsResponseAuditLogsInner) HasAuditedChanges() bool`

HasAuditedChanges returns a boolean if a field has been set.

### GetVersion

`func (o *ListAuditLogsResponseAuditLogsInner) GetVersion() int32`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetVersionOk() (*int32, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ListAuditLogsResponseAuditLogsInner) SetVersion(v int32)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *ListAuditLogsResponseAuditLogsInner) HasVersion() bool`

HasVersion returns a boolean if a field has been set.

### GetComment

`func (o *ListAuditLogsResponseAuditLogsInner) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *ListAuditLogsResponseAuditLogsInner) SetComment(v string)`

SetComment sets Comment field to given value.

### HasComment

`func (o *ListAuditLogsResponseAuditLogsInner) HasComment() bool`

HasComment returns a boolean if a field has been set.

### SetCommentNil

`func (o *ListAuditLogsResponseAuditLogsInner) SetCommentNil(b bool)`

 SetCommentNil sets the value for Comment to be an explicit nil

### UnsetComment
`func (o *ListAuditLogsResponseAuditLogsInner) UnsetComment()`

UnsetComment ensures that no value is present for Comment, not even an explicit nil
### GetRequestUuid

`func (o *ListAuditLogsResponseAuditLogsInner) GetRequestUuid() string`

GetRequestUuid returns the RequestUuid field if non-nil, zero value otherwise.

### GetRequestUuidOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetRequestUuidOk() (*string, bool)`

GetRequestUuidOk returns a tuple with the RequestUuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestUuid

`func (o *ListAuditLogsResponseAuditLogsInner) SetRequestUuid(v string)`

SetRequestUuid sets RequestUuid field to given value.

### HasRequestUuid

`func (o *ListAuditLogsResponseAuditLogsInner) HasRequestUuid() bool`

HasRequestUuid returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListAuditLogsResponseAuditLogsInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListAuditLogsResponseAuditLogsInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListAuditLogsResponseAuditLogsInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetRemoteAddress

`func (o *ListAuditLogsResponseAuditLogsInner) GetRemoteAddress() string`

GetRemoteAddress returns the RemoteAddress field if non-nil, zero value otherwise.

### GetRemoteAddressOk

`func (o *ListAuditLogsResponseAuditLogsInner) GetRemoteAddressOk() (*string, bool)`

GetRemoteAddressOk returns a tuple with the RemoteAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoteAddress

`func (o *ListAuditLogsResponseAuditLogsInner) SetRemoteAddress(v string)`

SetRemoteAddress sets RemoteAddress field to given value.

### HasRemoteAddress

`func (o *ListAuditLogsResponseAuditLogsInner) HasRemoteAddress() bool`

HasRemoteAddress returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


