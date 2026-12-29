# ListDocumentsResponsePayloadInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **int32** |  | [optional] 
**Assistant** | Pointer to [**CreateAssistantResponseResponseAssistant**](CreateAssistantResponseResponseAssistant.md) |  | [optional] 
**Content** | Pointer to **NullableString** |  | [optional] 
**ContentType** | Pointer to **NullableString** |  | [optional] 
**CreatedAt** | Pointer to **int32** |  | [optional] 
**ExternalLink** | Pointer to **string** |  | [optional] 
**DisplayUrl** | Pointer to **string** |  | [optional] 
**FileSize** | Pointer to **NullableString** |  | [optional] 
**Id** | Pointer to **int32** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **int32** |  | [optional] 

## Methods

### NewListDocumentsResponsePayloadInner

`func NewListDocumentsResponsePayloadInner() *ListDocumentsResponsePayloadInner`

NewListDocumentsResponsePayloadInner instantiates a new ListDocumentsResponsePayloadInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListDocumentsResponsePayloadInnerWithDefaults

`func NewListDocumentsResponsePayloadInnerWithDefaults() *ListDocumentsResponsePayloadInner`

NewListDocumentsResponsePayloadInnerWithDefaults instantiates a new ListDocumentsResponsePayloadInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListDocumentsResponsePayloadInner) GetAccountId() int32`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListDocumentsResponsePayloadInner) GetAccountIdOk() (*int32, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListDocumentsResponsePayloadInner) SetAccountId(v int32)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListDocumentsResponsePayloadInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetAssistant

`func (o *ListDocumentsResponsePayloadInner) GetAssistant() CreateAssistantResponseResponseAssistant`

GetAssistant returns the Assistant field if non-nil, zero value otherwise.

### GetAssistantOk

`func (o *ListDocumentsResponsePayloadInner) GetAssistantOk() (*CreateAssistantResponseResponseAssistant, bool)`

GetAssistantOk returns a tuple with the Assistant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssistant

`func (o *ListDocumentsResponsePayloadInner) SetAssistant(v CreateAssistantResponseResponseAssistant)`

SetAssistant sets Assistant field to given value.

### HasAssistant

`func (o *ListDocumentsResponsePayloadInner) HasAssistant() bool`

HasAssistant returns a boolean if a field has been set.

### GetContent

`func (o *ListDocumentsResponsePayloadInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListDocumentsResponsePayloadInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListDocumentsResponsePayloadInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListDocumentsResponsePayloadInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### SetContentNil

`func (o *ListDocumentsResponsePayloadInner) SetContentNil(b bool)`

 SetContentNil sets the value for Content to be an explicit nil

### UnsetContent
`func (o *ListDocumentsResponsePayloadInner) UnsetContent()`

UnsetContent ensures that no value is present for Content, not even an explicit nil
### GetContentType

`func (o *ListDocumentsResponsePayloadInner) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ListDocumentsResponsePayloadInner) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ListDocumentsResponsePayloadInner) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ListDocumentsResponsePayloadInner) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### SetContentTypeNil

`func (o *ListDocumentsResponsePayloadInner) SetContentTypeNil(b bool)`

 SetContentTypeNil sets the value for ContentType to be an explicit nil

### UnsetContentType
`func (o *ListDocumentsResponsePayloadInner) UnsetContentType()`

UnsetContentType ensures that no value is present for ContentType, not even an explicit nil
### GetCreatedAt

`func (o *ListDocumentsResponsePayloadInner) GetCreatedAt() int32`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListDocumentsResponsePayloadInner) GetCreatedAtOk() (*int32, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListDocumentsResponsePayloadInner) SetCreatedAt(v int32)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ListDocumentsResponsePayloadInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetExternalLink

`func (o *ListDocumentsResponsePayloadInner) GetExternalLink() string`

GetExternalLink returns the ExternalLink field if non-nil, zero value otherwise.

### GetExternalLinkOk

`func (o *ListDocumentsResponsePayloadInner) GetExternalLinkOk() (*string, bool)`

GetExternalLinkOk returns a tuple with the ExternalLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalLink

`func (o *ListDocumentsResponsePayloadInner) SetExternalLink(v string)`

SetExternalLink sets ExternalLink field to given value.

### HasExternalLink

`func (o *ListDocumentsResponsePayloadInner) HasExternalLink() bool`

HasExternalLink returns a boolean if a field has been set.

### GetDisplayUrl

`func (o *ListDocumentsResponsePayloadInner) GetDisplayUrl() string`

GetDisplayUrl returns the DisplayUrl field if non-nil, zero value otherwise.

### GetDisplayUrlOk

`func (o *ListDocumentsResponsePayloadInner) GetDisplayUrlOk() (*string, bool)`

GetDisplayUrlOk returns a tuple with the DisplayUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayUrl

`func (o *ListDocumentsResponsePayloadInner) SetDisplayUrl(v string)`

SetDisplayUrl sets DisplayUrl field to given value.

### HasDisplayUrl

`func (o *ListDocumentsResponsePayloadInner) HasDisplayUrl() bool`

HasDisplayUrl returns a boolean if a field has been set.

### GetFileSize

`func (o *ListDocumentsResponsePayloadInner) GetFileSize() string`

GetFileSize returns the FileSize field if non-nil, zero value otherwise.

### GetFileSizeOk

`func (o *ListDocumentsResponsePayloadInner) GetFileSizeOk() (*string, bool)`

GetFileSizeOk returns a tuple with the FileSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileSize

`func (o *ListDocumentsResponsePayloadInner) SetFileSize(v string)`

SetFileSize sets FileSize field to given value.

### HasFileSize

`func (o *ListDocumentsResponsePayloadInner) HasFileSize() bool`

HasFileSize returns a boolean if a field has been set.

### SetFileSizeNil

`func (o *ListDocumentsResponsePayloadInner) SetFileSizeNil(b bool)`

 SetFileSizeNil sets the value for FileSize to be an explicit nil

### UnsetFileSize
`func (o *ListDocumentsResponsePayloadInner) UnsetFileSize()`

UnsetFileSize ensures that no value is present for FileSize, not even an explicit nil
### GetId

`func (o *ListDocumentsResponsePayloadInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListDocumentsResponsePayloadInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListDocumentsResponsePayloadInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *ListDocumentsResponsePayloadInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *ListDocumentsResponsePayloadInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListDocumentsResponsePayloadInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListDocumentsResponsePayloadInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ListDocumentsResponsePayloadInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetStatus

`func (o *ListDocumentsResponsePayloadInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListDocumentsResponsePayloadInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListDocumentsResponsePayloadInner) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ListDocumentsResponsePayloadInner) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ListDocumentsResponsePayloadInner) GetUpdatedAt() int32`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListDocumentsResponsePayloadInner) GetUpdatedAtOk() (*int32, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListDocumentsResponsePayloadInner) SetUpdatedAt(v int32)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ListDocumentsResponsePayloadInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


