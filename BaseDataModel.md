`devdeer.DoctorFlox.Logic.Wpf.BaseDataModel` serves as a type which implements the `INotifyPropertyChanged`, `IDataErrorInfo` and `INotifyDataErrorInfo` interfaces. The source code of the class can be found [here](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseDataModel.cs). It inherits from [BaseObservableObject](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseObservableObject.cs).

## Overview

This type is a good inheritance-source for data model implementations. It wraps the complete logic for the available validation methods. `IDataErrorInfo` as the "old" implementation is provides as well as the new `INotifyDataErrorInfo`. 

## Methods

### CollectErrors

This method is used for `IDataErrorInfo`-related error-handling. It gets called internally to run the [ErrorValdiationHelper](https://github.com/devdeer/DoctorFlox/wiki/ErrorValdiationHelper) of DoctorFlox which will inspect the code for validation-attributes coming from `System.ComponentModel.DataAnnotations`. 

### OnErrorsChanged

Is called internally whenever the `Errors`-collection changed. This can be used in children to trigger the event manually.

### OnErrorsCollected

Is called by at the end of `CollectErrors` to allow children to hook into this point in the application by overriding this method. It has no implementation logic in this class.

### Validate/ValidateAsync

Allows to re-validate the complete model from outside. The method is used by `INotifyDataErrorInfo`-logic internally and it should not be necessary to call it manually. 

### ValidateProperty

Is called by internal logic when the value of a property has changed it's value to re-evaluate this property. This can be done from outside too to trigger the logic directly.

## Properties

### Errors

Retrieves a dictionary of all current model errors. The key is the name of the property which contains an error and the value will be a list of error messages regarding this property. 

Both implementations (`IDataErrorInfo` and `INotifyDataErrorInfo`) will provide error-details through this property. Normally `IDataErrorInfo` will only provide 1 error message per property.

### IsOk

See `HasErrors` below for the details because this property simply returns the reversed value of `HasErrors`.

### HasErrors

Returns `true` if `HasErrors` contains at least one item. This can be used to bind error-depending controls more conveniant.

## Events

### ErrorsChanged

Can be consumed to detect changes on errors.