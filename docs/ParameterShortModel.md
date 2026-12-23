# ParameterShortModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**SharedStepId** | Pointer to **NullableString** |  | [optional] 
**ParameterKeyId** | **string** |  | 
**IsDeleted** | **bool** | Indicates that the parameter option is deleted | 
**Value** | **string** | Value of the parameter | 
**Name** | **string** | Key of the parameter | 
**ProjectIds** | **[]string** |  | 

## Methods

### NewParameterShortModel

`func NewParameterShortModel(id string, parameterKeyId string, isDeleted bool, value string, name string, projectIds []string, ) *ParameterShortModel`

NewParameterShortModel instantiates a new ParameterShortModel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewParameterShortModelWithDefaults

`func NewParameterShortModelWithDefaults() *ParameterShortModel`

NewParameterShortModelWithDefaults instantiates a new ParameterShortModel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ParameterShortModel) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ParameterShortModel) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ParameterShortModel) SetId(v string)`

SetId sets Id field to given value.


### GetSharedStepId

`func (o *ParameterShortModel) GetSharedStepId() string`

GetSharedStepId returns the SharedStepId field if non-nil, zero value otherwise.

### GetSharedStepIdOk

`func (o *ParameterShortModel) GetSharedStepIdOk() (*string, bool)`

GetSharedStepIdOk returns a tuple with the SharedStepId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedStepId

`func (o *ParameterShortModel) SetSharedStepId(v string)`

SetSharedStepId sets SharedStepId field to given value.

### HasSharedStepId

`func (o *ParameterShortModel) HasSharedStepId() bool`

HasSharedStepId returns a boolean if a field has been set.

### SetSharedStepIdNil

`func (o *ParameterShortModel) SetSharedStepIdNil(b bool)`

 SetSharedStepIdNil sets the value for SharedStepId to be an explicit nil

### UnsetSharedStepId
`func (o *ParameterShortModel) UnsetSharedStepId()`

UnsetSharedStepId ensures that no value is present for SharedStepId, not even an explicit nil
### GetParameterKeyId

`func (o *ParameterShortModel) GetParameterKeyId() string`

GetParameterKeyId returns the ParameterKeyId field if non-nil, zero value otherwise.

### GetParameterKeyIdOk

`func (o *ParameterShortModel) GetParameterKeyIdOk() (*string, bool)`

GetParameterKeyIdOk returns a tuple with the ParameterKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameterKeyId

`func (o *ParameterShortModel) SetParameterKeyId(v string)`

SetParameterKeyId sets ParameterKeyId field to given value.


### GetIsDeleted

`func (o *ParameterShortModel) GetIsDeleted() bool`

GetIsDeleted returns the IsDeleted field if non-nil, zero value otherwise.

### GetIsDeletedOk

`func (o *ParameterShortModel) GetIsDeletedOk() (*bool, bool)`

GetIsDeletedOk returns a tuple with the IsDeleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDeleted

`func (o *ParameterShortModel) SetIsDeleted(v bool)`

SetIsDeleted sets IsDeleted field to given value.


### GetValue

`func (o *ParameterShortModel) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ParameterShortModel) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ParameterShortModel) SetValue(v string)`

SetValue sets Value field to given value.


### GetName

`func (o *ParameterShortModel) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ParameterShortModel) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ParameterShortModel) SetName(v string)`

SetName sets Name field to given value.


### GetProjectIds

`func (o *ParameterShortModel) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *ParameterShortModel) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *ParameterShortModel) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


