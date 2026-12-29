# CustomAttributeDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**AttributeDisplayName** | Pointer to **string** |  | [optional] 
**AttributeDisplayType** | Pointer to **string** |  | [optional] 
**AttributeDescription** | Pointer to **string** |  | [optional] 
**AttributeKey** | Pointer to **string** |  | [optional] 
**RegexPattern** | Pointer to **NullableString** |  | [optional] 
**RegexCue** | Pointer to **NullableString** |  | [optional] 
**AttributeValues** | Pointer to **[]interface{}** |  | [optional] 
**AttributeModel** | Pointer to **string** |  | [optional] 
**DefaultValue** | Pointer to **NullableString** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewCustomAttributeDefinition

`func NewCustomAttributeDefinition() *CustomAttributeDefinition`

NewCustomAttributeDefinition instantiates a new CustomAttributeDefinition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCustomAttributeDefinitionWithDefaults

`func NewCustomAttributeDefinitionWithDefaults() *CustomAttributeDefinition`

NewCustomAttributeDefinitionWithDefaults instantiates a new CustomAttributeDefinition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CustomAttributeDefinition) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CustomAttributeDefinition) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CustomAttributeDefinition) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *CustomAttributeDefinition) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAttributeDisplayName

`func (o *CustomAttributeDefinition) GetAttributeDisplayName() string`

GetAttributeDisplayName returns the AttributeDisplayName field if non-nil, zero value otherwise.

### GetAttributeDisplayNameOk

`func (o *CustomAttributeDefinition) GetAttributeDisplayNameOk() (*string, bool)`

GetAttributeDisplayNameOk returns a tuple with the AttributeDisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeDisplayName

`func (o *CustomAttributeDefinition) SetAttributeDisplayName(v string)`

SetAttributeDisplayName sets AttributeDisplayName field to given value.

### HasAttributeDisplayName

`func (o *CustomAttributeDefinition) HasAttributeDisplayName() bool`

HasAttributeDisplayName returns a boolean if a field has been set.

### GetAttributeDisplayType

`func (o *CustomAttributeDefinition) GetAttributeDisplayType() string`

GetAttributeDisplayType returns the AttributeDisplayType field if non-nil, zero value otherwise.

### GetAttributeDisplayTypeOk

`func (o *CustomAttributeDefinition) GetAttributeDisplayTypeOk() (*string, bool)`

GetAttributeDisplayTypeOk returns a tuple with the AttributeDisplayType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeDisplayType

`func (o *CustomAttributeDefinition) SetAttributeDisplayType(v string)`

SetAttributeDisplayType sets AttributeDisplayType field to given value.

### HasAttributeDisplayType

`func (o *CustomAttributeDefinition) HasAttributeDisplayType() bool`

HasAttributeDisplayType returns a boolean if a field has been set.

### GetAttributeDescription

`func (o *CustomAttributeDefinition) GetAttributeDescription() string`

GetAttributeDescription returns the AttributeDescription field if non-nil, zero value otherwise.

### GetAttributeDescriptionOk

`func (o *CustomAttributeDefinition) GetAttributeDescriptionOk() (*string, bool)`

GetAttributeDescriptionOk returns a tuple with the AttributeDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeDescription

`func (o *CustomAttributeDefinition) SetAttributeDescription(v string)`

SetAttributeDescription sets AttributeDescription field to given value.

### HasAttributeDescription

`func (o *CustomAttributeDefinition) HasAttributeDescription() bool`

HasAttributeDescription returns a boolean if a field has been set.

### GetAttributeKey

`func (o *CustomAttributeDefinition) GetAttributeKey() string`

GetAttributeKey returns the AttributeKey field if non-nil, zero value otherwise.

### GetAttributeKeyOk

`func (o *CustomAttributeDefinition) GetAttributeKeyOk() (*string, bool)`

GetAttributeKeyOk returns a tuple with the AttributeKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeKey

`func (o *CustomAttributeDefinition) SetAttributeKey(v string)`

SetAttributeKey sets AttributeKey field to given value.

### HasAttributeKey

`func (o *CustomAttributeDefinition) HasAttributeKey() bool`

HasAttributeKey returns a boolean if a field has been set.

### GetRegexPattern

`func (o *CustomAttributeDefinition) GetRegexPattern() string`

GetRegexPattern returns the RegexPattern field if non-nil, zero value otherwise.

### GetRegexPatternOk

`func (o *CustomAttributeDefinition) GetRegexPatternOk() (*string, bool)`

GetRegexPatternOk returns a tuple with the RegexPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegexPattern

`func (o *CustomAttributeDefinition) SetRegexPattern(v string)`

SetRegexPattern sets RegexPattern field to given value.

### HasRegexPattern

`func (o *CustomAttributeDefinition) HasRegexPattern() bool`

HasRegexPattern returns a boolean if a field has been set.

### SetRegexPatternNil

`func (o *CustomAttributeDefinition) SetRegexPatternNil(b bool)`

 SetRegexPatternNil sets the value for RegexPattern to be an explicit nil

### UnsetRegexPattern
`func (o *CustomAttributeDefinition) UnsetRegexPattern()`

UnsetRegexPattern ensures that no value is present for RegexPattern, not even an explicit nil
### GetRegexCue

`func (o *CustomAttributeDefinition) GetRegexCue() string`

GetRegexCue returns the RegexCue field if non-nil, zero value otherwise.

### GetRegexCueOk

`func (o *CustomAttributeDefinition) GetRegexCueOk() (*string, bool)`

GetRegexCueOk returns a tuple with the RegexCue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegexCue

`func (o *CustomAttributeDefinition) SetRegexCue(v string)`

SetRegexCue sets RegexCue field to given value.

### HasRegexCue

`func (o *CustomAttributeDefinition) HasRegexCue() bool`

HasRegexCue returns a boolean if a field has been set.

### SetRegexCueNil

`func (o *CustomAttributeDefinition) SetRegexCueNil(b bool)`

 SetRegexCueNil sets the value for RegexCue to be an explicit nil

### UnsetRegexCue
`func (o *CustomAttributeDefinition) UnsetRegexCue()`

UnsetRegexCue ensures that no value is present for RegexCue, not even an explicit nil
### GetAttributeValues

`func (o *CustomAttributeDefinition) GetAttributeValues() []interface{}`

GetAttributeValues returns the AttributeValues field if non-nil, zero value otherwise.

### GetAttributeValuesOk

`func (o *CustomAttributeDefinition) GetAttributeValuesOk() (*[]interface{}, bool)`

GetAttributeValuesOk returns a tuple with the AttributeValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeValues

`func (o *CustomAttributeDefinition) SetAttributeValues(v []interface{})`

SetAttributeValues sets AttributeValues field to given value.

### HasAttributeValues

`func (o *CustomAttributeDefinition) HasAttributeValues() bool`

HasAttributeValues returns a boolean if a field has been set.

### GetAttributeModel

`func (o *CustomAttributeDefinition) GetAttributeModel() string`

GetAttributeModel returns the AttributeModel field if non-nil, zero value otherwise.

### GetAttributeModelOk

`func (o *CustomAttributeDefinition) GetAttributeModelOk() (*string, bool)`

GetAttributeModelOk returns a tuple with the AttributeModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeModel

`func (o *CustomAttributeDefinition) SetAttributeModel(v string)`

SetAttributeModel sets AttributeModel field to given value.

### HasAttributeModel

`func (o *CustomAttributeDefinition) HasAttributeModel() bool`

HasAttributeModel returns a boolean if a field has been set.

### GetDefaultValue

`func (o *CustomAttributeDefinition) GetDefaultValue() string`

GetDefaultValue returns the DefaultValue field if non-nil, zero value otherwise.

### GetDefaultValueOk

`func (o *CustomAttributeDefinition) GetDefaultValueOk() (*string, bool)`

GetDefaultValueOk returns a tuple with the DefaultValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultValue

`func (o *CustomAttributeDefinition) SetDefaultValue(v string)`

SetDefaultValue sets DefaultValue field to given value.

### HasDefaultValue

`func (o *CustomAttributeDefinition) HasDefaultValue() bool`

HasDefaultValue returns a boolean if a field has been set.

### SetDefaultValueNil

`func (o *CustomAttributeDefinition) SetDefaultValueNil(b bool)`

 SetDefaultValueNil sets the value for DefaultValue to be an explicit nil

### UnsetDefaultValue
`func (o *CustomAttributeDefinition) UnsetDefaultValue()`

UnsetDefaultValue ensures that no value is present for DefaultValue, not even an explicit nil
### GetCreatedAt

`func (o *CustomAttributeDefinition) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CustomAttributeDefinition) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CustomAttributeDefinition) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CustomAttributeDefinition) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *CustomAttributeDefinition) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CustomAttributeDefinition) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CustomAttributeDefinition) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CustomAttributeDefinition) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


