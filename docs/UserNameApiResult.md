# UserNameApiResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Identifier of the user. | 
**Name** | Pointer to **NullableString** | Name of the user. Absent when the user is not found. | [optional] 

## Methods

### NewUserNameApiResult

`func NewUserNameApiResult(id string, ) *UserNameApiResult`

NewUserNameApiResult instantiates a new UserNameApiResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUserNameApiResultWithDefaults

`func NewUserNameApiResultWithDefaults() *UserNameApiResult`

NewUserNameApiResultWithDefaults instantiates a new UserNameApiResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UserNameApiResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UserNameApiResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UserNameApiResult) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *UserNameApiResult) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UserNameApiResult) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UserNameApiResult) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UserNameApiResult) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *UserNameApiResult) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *UserNameApiResult) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


