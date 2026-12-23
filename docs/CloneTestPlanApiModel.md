# CloneTestPlanApiModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**KeepTesters** | **bool** | Transfer testers of the source test plan test points to the copy. Inactive users (deleted or blocked) are not transferred. Defaults to false — testers are reset | 

## Methods

### NewCloneTestPlanApiModel

`func NewCloneTestPlanApiModel(keepTesters bool, ) *CloneTestPlanApiModel`

NewCloneTestPlanApiModel instantiates a new CloneTestPlanApiModel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCloneTestPlanApiModelWithDefaults

`func NewCloneTestPlanApiModelWithDefaults() *CloneTestPlanApiModel`

NewCloneTestPlanApiModelWithDefaults instantiates a new CloneTestPlanApiModel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKeepTesters

`func (o *CloneTestPlanApiModel) GetKeepTesters() bool`

GetKeepTesters returns the KeepTesters field if non-nil, zero value otherwise.

### GetKeepTestersOk

`func (o *CloneTestPlanApiModel) GetKeepTestersOk() (*bool, bool)`

GetKeepTestersOk returns a tuple with the KeepTesters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepTesters

`func (o *CloneTestPlanApiModel) SetKeepTesters(v bool)`

SetKeepTesters sets KeepTesters field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


