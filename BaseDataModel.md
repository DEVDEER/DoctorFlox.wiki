`devdeer.DoctorFlox.Logic.Wpf.BaseDataModel` serves as a type which implements the `INotifyPropertyChanged`, `IDataErrorInfo` and `INotifyDataErrorInfo` interfaces. The source code of the class can be found [here](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseDataModel.cs). It inherits from [BaseObservableObject](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseObservableObject.cs).

## Overview

This type is a good inheritance-source for data model implementations. It wraps the complete logic for the available validation methods. `IDataErrorInfo` as the "old" implementation is provides as well as the new `INotifyDataErrorInfo`. 

## Methods

### CollectErrors

This method is used for `IDataErrorInfo`-related error-handling. It gets called internally to run the [ErrorValdiationHelper](https://github.com/devdeer/DoctorFlox/wiki/ErrorValdiationHelper) of DoctorFlox which will inspect the code for validation-attributes coming from `System.ComponentModel.DataAnnotations`. 

### Validate/ValidateAsync

Allows to re-validate the complete model from outside. The method is used by `INotifyDataErrorInfo`-logic internally and it should not be necessary to call it manually. 

## Properties

### Errors

Retrieves a dictionary of all current model errors. The key is the name of the property which contains an error and the value will be a list of error messages regarding this property. 

Both implementations (`IDataErrorInfo` and `INotifyDataErrorInfo`) will provide error-details through this property. Normally `IDataErrorInfo` will only provide 1 error message per property.

### IsOk

See `HasErrors` below for the details because this property simply returns the reversed value of `HasErrors`.

### HasErrors

Returns `true` if `HasErrors` contains at least one item. This can be used to bind error-depending controls more conveniant.
