# CreateContactResponsePayloadContact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**AvailabilityStatus** | Pointer to **string** |  | [optional] 
**Email** | Pointer to **string** |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**PhoneNumber** | Pointer to **NullableString** |  | [optional] 
**Blocked** | Pointer to **bool** |  | [optional] 
**Identifier** | Pointer to **string** |  | [optional] 
**Thumbnail** | Pointer to **string** |  | [optional] 
**CustomAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**ContactInboxes** | Pointer to **[]interface{}** |  | [optional] 

## Methods

### NewCreateContactResponsePayloadContact

`func NewCreateContactResponsePayloadContact() *CreateContactResponsePayloadContact`

NewCreateContactResponsePayloadContact instantiates a new CreateContactResponsePayloadContact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateContactResponsePayloadContactWithDefaults

`func NewCreateContactResponsePayloadContactWithDefaults() *CreateContactResponsePayloadContact`

NewCreateContactResponsePayloadContactWithDefaults instantiates a new CreateContactResponsePayloadContact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalAttributes

`func (o *CreateContactResponsePayloadContact) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *CreateContactResponsePayloadContact) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *CreateContactResponsePayloadContact) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *CreateContactResponsePayloadContact) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetAvailabilityStatus

`func (o *CreateContactResponsePayloadContact) GetAvailabilityStatus() string`

GetAvailabilityStatus returns the AvailabilityStatus field if non-nil, zero value otherwise.

### GetAvailabilityStatusOk

`func (o *CreateContactResponsePayloadContact) GetAvailabilityStatusOk() (*string, bool)`

GetAvailabilityStatusOk returns a tuple with the AvailabilityStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailabilityStatus

`func (o *CreateContactResponsePayloadContact) SetAvailabilityStatus(v string)`

SetAvailabilityStatus sets AvailabilityStatus field to given value.

### HasAvailabilityStatus

`func (o *CreateContactResponsePayloadContact) HasAvailabilityStatus() bool`

HasAvailabilityStatus returns a boolean if a field has been set.

### GetEmail

`func (o *CreateContactResponsePayloadContact) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *CreateContactResponsePayloadContact) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *CreateContactResponsePayloadContact) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *CreateContactResponsePayloadContact) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetId

`func (o *CreateContactResponsePayloadContact) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateContactResponsePayloadContact) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateContactResponsePayloadContact) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateContactResponsePayloadContact) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *CreateContactResponsePayloadContact) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateContactResponsePayloadContact) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateContactResponsePayloadContact) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateContactResponsePayloadContact) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPhoneNumber

`func (o *CreateContactResponsePayloadContact) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *CreateContactResponsePayloadContact) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *CreateContactResponsePayloadContact) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *CreateContactResponsePayloadContact) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *CreateContactResponsePayloadContact) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *CreateContactResponsePayloadContact) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetBlocked

`func (o *CreateContactResponsePayloadContact) GetBlocked() bool`

GetBlocked returns the Blocked field if non-nil, zero value otherwise.

### GetBlockedOk

`func (o *CreateContactResponsePayloadContact) GetBlockedOk() (*bool, bool)`

GetBlockedOk returns a tuple with the Blocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlocked

`func (o *CreateContactResponsePayloadContact) SetBlocked(v bool)`

SetBlocked sets Blocked field to given value.

### HasBlocked

`func (o *CreateContactResponsePayloadContact) HasBlocked() bool`

HasBlocked returns a boolean if a field has been set.

### GetIdentifier

`func (o *CreateContactResponsePayloadContact) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *CreateContactResponsePayloadContact) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *CreateContactResponsePayloadContact) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *CreateContactResponsePayloadContact) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### GetThumbnail

`func (o *CreateContactResponsePayloadContact) GetThumbnail() string`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *CreateContactResponsePayloadContact) GetThumbnailOk() (*string, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *CreateContactResponsePayloadContact) SetThumbnail(v string)`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *CreateContactResponsePayloadContact) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### GetCustomAttributes

`func (o *CreateContactResponsePayloadContact) GetCustomAttributes() map[string]interface{}`

GetCustomAttributes returns the CustomAttributes field if non-nil, zero value otherwise.

### GetCustomAttributesOk

`func (o *CreateContactResponsePayloadContact) GetCustomAttributesOk() (*map[string]interface{}, bool)`

GetCustomAttributesOk returns a tuple with the CustomAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomAttributes

`func (o *CreateContactResponsePayloadContact) SetCustomAttributes(v map[string]interface{})`

SetCustomAttributes sets CustomAttributes field to given value.

### HasCustomAttributes

`func (o *CreateContactResponsePayloadContact) HasCustomAttributes() bool`

HasCustomAttributes returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateContactResponsePayloadContact) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateContactResponsePayloadContact) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateContactResponsePayloadContact) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateContactResponsePayloadContact) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetContactInboxes

`func (o *CreateContactResponsePayloadContact) GetContactInboxes() []interface{}`

GetContactInboxes returns the ContactInboxes field if non-nil, zero value otherwise.

### GetContactInboxesOk

`func (o *CreateContactResponsePayloadContact) GetContactInboxesOk() (*[]interface{}, bool)`

GetContactInboxesOk returns a tuple with the ContactInboxes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactInboxes

`func (o *CreateContactResponsePayloadContact) SetContactInboxes(v []interface{})`

SetContactInboxes sets ContactInboxes field to given value.

### HasContactInboxes

`func (o *CreateContactResponsePayloadContact) HasContactInboxes() bool`

HasContactInboxes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


