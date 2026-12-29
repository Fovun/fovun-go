# CreateCopilotUploadResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Key** | Pointer to **string** |  | [optional] 
**Filename** | Pointer to **string** |  | [optional] 
**ContentType** | Pointer to **string** |  | [optional] 
**ByteSize** | Pointer to **int32** |  | [optional] 
**Checksum** | Pointer to **string** |  | [optional] 
**SignedId** | Pointer to **string** |  | [optional] 
**DirectUpload** | Pointer to [**CreateCopilotUploadResponseDirectUpload**](CreateCopilotUploadResponseDirectUpload.md) |  | [optional] 

## Methods

### NewCreateCopilotUploadResponse

`func NewCreateCopilotUploadResponse() *CreateCopilotUploadResponse`

NewCreateCopilotUploadResponse instantiates a new CreateCopilotUploadResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCopilotUploadResponseWithDefaults

`func NewCreateCopilotUploadResponseWithDefaults() *CreateCopilotUploadResponse`

NewCreateCopilotUploadResponseWithDefaults instantiates a new CreateCopilotUploadResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateCopilotUploadResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateCopilotUploadResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateCopilotUploadResponse) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CreateCopilotUploadResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetKey

`func (o *CreateCopilotUploadResponse) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *CreateCopilotUploadResponse) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *CreateCopilotUploadResponse) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *CreateCopilotUploadResponse) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetFilename

`func (o *CreateCopilotUploadResponse) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *CreateCopilotUploadResponse) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *CreateCopilotUploadResponse) SetFilename(v string)`

SetFilename sets Filename field to given value.

### HasFilename

`func (o *CreateCopilotUploadResponse) HasFilename() bool`

HasFilename returns a boolean if a field has been set.

### GetContentType

`func (o *CreateCopilotUploadResponse) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *CreateCopilotUploadResponse) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *CreateCopilotUploadResponse) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *CreateCopilotUploadResponse) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetByteSize

`func (o *CreateCopilotUploadResponse) GetByteSize() int32`

GetByteSize returns the ByteSize field if non-nil, zero value otherwise.

### GetByteSizeOk

`func (o *CreateCopilotUploadResponse) GetByteSizeOk() (*int32, bool)`

GetByteSizeOk returns a tuple with the ByteSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByteSize

`func (o *CreateCopilotUploadResponse) SetByteSize(v int32)`

SetByteSize sets ByteSize field to given value.

### HasByteSize

`func (o *CreateCopilotUploadResponse) HasByteSize() bool`

HasByteSize returns a boolean if a field has been set.

### GetChecksum

`func (o *CreateCopilotUploadResponse) GetChecksum() string`

GetChecksum returns the Checksum field if non-nil, zero value otherwise.

### GetChecksumOk

`func (o *CreateCopilotUploadResponse) GetChecksumOk() (*string, bool)`

GetChecksumOk returns a tuple with the Checksum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksum

`func (o *CreateCopilotUploadResponse) SetChecksum(v string)`

SetChecksum sets Checksum field to given value.

### HasChecksum

`func (o *CreateCopilotUploadResponse) HasChecksum() bool`

HasChecksum returns a boolean if a field has been set.

### GetSignedId

`func (o *CreateCopilotUploadResponse) GetSignedId() string`

GetSignedId returns the SignedId field if non-nil, zero value otherwise.

### GetSignedIdOk

`func (o *CreateCopilotUploadResponse) GetSignedIdOk() (*string, bool)`

GetSignedIdOk returns a tuple with the SignedId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignedId

`func (o *CreateCopilotUploadResponse) SetSignedId(v string)`

SetSignedId sets SignedId field to given value.

### HasSignedId

`func (o *CreateCopilotUploadResponse) HasSignedId() bool`

HasSignedId returns a boolean if a field has been set.

### GetDirectUpload

`func (o *CreateCopilotUploadResponse) GetDirectUpload() CreateCopilotUploadResponseDirectUpload`

GetDirectUpload returns the DirectUpload field if non-nil, zero value otherwise.

### GetDirectUploadOk

`func (o *CreateCopilotUploadResponse) GetDirectUploadOk() (*CreateCopilotUploadResponseDirectUpload, bool)`

GetDirectUploadOk returns a tuple with the DirectUpload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirectUpload

`func (o *CreateCopilotUploadResponse) SetDirectUpload(v CreateCopilotUploadResponseDirectUpload)`

SetDirectUpload sets DirectUpload field to given value.

### HasDirectUpload

`func (o *CreateCopilotUploadResponse) HasDirectUpload() bool`

HasDirectUpload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


