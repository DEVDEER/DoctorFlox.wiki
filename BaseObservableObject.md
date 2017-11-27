`devdeer.DoctorFlox.Logic.Wpf.BaseObservableObject` serves as a type which implements the `INotifyPropertyChanged` interface. The source code of the class can be found [here] (https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseObservableObject.cs).

## Overview

First of all types like `BaseViewModel` need to inherit from this type to implement `INotifyPropertyChanged`. We decided to make this type public available because we often need this simple base type for custom inheritance too.

The project itself is set up to use (Fody PropertyChanged)[https://github.com/Fody/PropertyChanged] to auto-inject the calling of `OnPropertyChanged` method internally. 

## Methods

### OnPropertyChanged
This is a wrapper method for the conveniant raise of the `PropertyChanged` event. It's normally called without the name of the property because this parameter is decorated with the `CallerMemberName` attribute.

## Events

### PropertyChanged
Shows the listener that a single property has changed it's value. 