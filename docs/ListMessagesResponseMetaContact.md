# ListMessagesResponseMetaContact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**CustomAttributes** | Pointer to **map[string]interface{}** |  | [optional] 
**Email** | Pointer to **string** |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**Identifier** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**PhoneNumber** | Pointer to **NullableString** |  | [optional] 
**Thumbnail** | Pointer to **string** |  | [optional] 
**Blocked** | Pointer to **bool** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 

## Methods

### NewListMessagesResponseMetaContact

`func NewListMessagesResponseMetaContact() *ListMessagesResponseMetaContact`

NewListMessagesResponseMetaContact instantiates a new ListMessagesResponseMetaContact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListMessagesResponseMetaContactWithDefaults

`func NewListMessagesResponseMetaContactWithDefaults() *ListMessagesResponseMetaContact`

NewListMessagesResponseMetaContactWithDefaults instantiates a new ListMessagesResponseMetaContact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalAttributes

`func (o *ListMessagesResponseMetaContact) GetAdditionalAttributes() map[string]interface{}`

GetAdditionalAttributes returns the AdditionalAttributes field if non-nil, zero value otherwise.

### GetAdditionalAttributesOk

`func (o *ListMessagesResponseMetaContact) GetAdditionalAttributesOk() (*map[string]interface{}, bool)`

GetAdditionalAttributesOk returns a tuple with the AdditionalAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalAttributes

`func (o *ListMessagesResponseMetaContact) SetAdditionalAttributes(v map[string]interface{})`

SetAdditionalAttributes sets AdditionalAttributes field to given value.

### HasAdditionalAttributes

`func (o *ListMessagesResponseMetaContact) HasAdditionalAttributes() bool`

HasAdditionalAttributes returns a boolean if a field has been set.

### GetCustomAttributes

`func (o *ListMessagesResponseMetaContact) GetCustomAttributes() map[string]interface{}`

GetCustomAttributes returns the CustomAttributes field if non-nil, zero value otherwise.

### GetCustomAttributesOk

`func (o *ListMessagesResponseMetaContact) GetCustomAttributesOk() (*map[string]interface{}, bool)`

GetCustomAttributesOk returns a tuple with the CustomAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomAttributes

`func (o *ListMessagesResponseMetaContact) SetCustomAttributes(v map[string]interface{})`

SetCustomAttributes sets CustomAttributes field to given value.

### HasCustomAttributes

`func (o *ListMessagesResponseMetaContact) HasCustomAttributes() bool`

HasCustomAttributes returns a boolean if a field has been set.

### GetEmail

`func (o *ListMessagesResponseMetaContact) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *ListMessagesResponseMetaContact) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *ListMessagesResponseMetaContact) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *ListMessagesResponseMetaContact) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetId

`func (o *ListMessagesResponseMetaContact) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListMessagesResponseMetaContact) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListMessagesResponseMetaContact) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListMessagesResponseMetaContact) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIdentifier

`func (o *ListMessagesResponseMetaContact) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ListMessagesResponseMetaContact) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ListMessagesResponseMetaContact) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ListMessagesResponseMetaContact) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### GetName

`func (o *ListMessagesResponseMetaContact) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListMessagesResponseMetaContact) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListMessagesResponseMetaContact) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListMessagesResponseMetaContact) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPhoneNumber

`func (o *ListMessagesResponseMetaContact) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *ListMessagesResponseMetaContact) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *ListMessagesResponseMetaContact) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *ListMessagesResponseMetaContact) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *ListMessagesResponseMetaContact) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *ListMessagesResponseMetaContact) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetThumbnail

`func (o *ListMessagesResponseMetaContact) GetThumbnail() string`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *ListMessagesResponseMetaContact) GetThumbnailOk() (*string, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *ListMessagesResponseMetaContact) SetThumbnail(v string)`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *ListMessagesResponseMetaContact) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### GetBlocked

`func (o *ListMessagesResponseMetaContact) GetBlocked() bool`

GetBlocked returns the Blocked field if non-nil, zero value otherwise.

### GetBlockedOk

`func (o *ListMessagesResponseMetaContact) GetBlockedOk() (*bool, bool)`

GetBlockedOk returns a tuple with the Blocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBlocked

`func (o *ListMessagesResponseMetaContact) SetBlocked(v bool)`

SetBlocked sets Blocked field to given value.

### HasBlocked

`func (o *ListMessagesResponseMetaContact) HasBlocked() bool`

HasBlocked returns a boolean if a field has been set.

### GetType

`func (o *ListMessagesResponseMetaContact) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ListMessagesResponseMetaContact) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ListMessagesResponseMetaContact) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ListMessagesResponseMetaContact) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


