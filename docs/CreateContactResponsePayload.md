# CreateContactResponsePayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contact** | Pointer to [**CreateContactResponsePayloadContact**](CreateContactResponsePayloadContact.md) |  | [optional] 
**ContactInbox** | Pointer to [**CreateContactResponsePayloadContactInbox**](CreateContactResponsePayloadContactInbox.md) |  | [optional] 

## Methods

### NewCreateContactResponsePayload

`func NewCreateContactResponsePayload() *CreateContactResponsePayload`

NewCreateContactResponsePayload instantiates a new CreateContactResponsePayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateContactResponsePayloadWithDefaults

`func NewCreateContactResponsePayloadWithDefaults() *CreateContactResponsePayload`

NewCreateContactResponsePayloadWithDefaults instantiates a new CreateContactResponsePayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContact

`func (o *CreateContactResponsePayload) GetContact() CreateContactResponsePayloadContact`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *CreateContactResponsePayload) GetContactOk() (*CreateContactResponsePayloadContact, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *CreateContactResponsePayload) SetContact(v CreateContactResponsePayloadContact)`

SetContact sets Contact field to given value.

### HasContact

`func (o *CreateContactResponsePayload) HasContact() bool`

HasContact returns a boolean if a field has been set.

### GetContactInbox

`func (o *CreateContactResponsePayload) GetContactInbox() CreateContactResponsePayloadContactInbox`

GetContactInbox returns the ContactInbox field if non-nil, zero value otherwise.

### GetContactInboxOk

`func (o *CreateContactResponsePayload) GetContactInboxOk() (*CreateContactResponsePayloadContactInbox, bool)`

GetContactInboxOk returns a tuple with the ContactInbox field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContactInbox

`func (o *CreateContactResponsePayload) SetContactInbox(v CreateContactResponsePayloadContactInbox)`

SetContactInbox sets ContactInbox field to given value.

### HasContactInbox

`func (o *CreateContactResponsePayload) HasContactInbox() bool`

HasContactInbox returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


