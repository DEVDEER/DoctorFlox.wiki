## Summary

A very common task to accomplish in MVVM applications is to open another window from within the logic of a view model. DoctorFlox makes this task a lot easier. 

## The problem

The MVVM pattern defines that a view model is not allowed to "know" anything about any of the views in the application. On the other hand a view models lifecycle begins normally whenever a view binds it data context against an instance of it. This brings in a form of a devils cycle. This is because in most cases you want to use a certain `ICommand` in one view model to perform the operation of opening another window which will instantiate it's view model and so on.

To solve this problem without falling back to code behind DoctorFlox provides 2 solutions.

## Solution 1: Using the Messenger

The best way to perform this task in terms of the MVVM pattern would be to use the `Messenger`. The idea is that the first view model sends a message stating that it "wants" a window to be opened. Then some component (we call it a "MessageListener") will receive this "wish" and perform the operation of instantiating the window.

To do this first of all override `InitMessenger` in the view model of the start view of the application:

    protected override void InitMessenger()
    {
        base.InitMessenger();
        MessengerInstance.Register<DataMessage<MainViewModel, MainViewModel, string>>(
            this,
            ThreadCallbackOption.UiThread,
            m =>
            {
                Message = m.Data;
            });
    }

Then all you need to do is to push the desired message to the `Messenger` whenever the command for opening the window is triggered:

    protected override void InitCommands()
    {
        base.InitCommands();       
        OpenChildWindowCommand = new RelayCommand(
            () =>
            {
                MessengerInstance.Send(new WindowOpenRequestMessage(WindowType.ChildWindow));                
            });
    }

## Solution 2: Use BaseViewModel.CreateWindowInstance

Let's say you have defined a `FirstViewModel` bound to a `FirstView` and a `SecondViewModel` bound to a `SecondView`. 

The first thing you have to accomplish is to override the property `WindowInstanceResolver` in `FirstViewModel`. The following sample shows this by using dependency injection provided by AutoFac. (See the [MainWindow](https://github.com/devdeer/DoctorFlox/blob/master/src/Ui/Ui.WpfSample/ViewModels/MainViewModel.cs) in the sample project for more details on this):

    protected override Func<Type, Window> WindowInstanceResolver
    {
        get
        {
            return viewType => Variables.AutoFacContainer.Resolve(viewType) as Window;
        }
    }

The first example assumes that you are able to access the type of the `SecondView` from within the `FirstViewModel`. In most MVVM projects this should be avoided.

To open a `SecondView` from inside a `FirstViewModel` using a `RelayCommand` you could write the following in DoctorFlox (assuming that all view models are inherited from [BaseViewModel](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/BaseViewModel.cs):

    OpenWindowCommand = new RelayCommand(() => CreateWindowInstance(typeof(SecondView)));

The code internally uses .NET Reflection to avoid depp coupling of types and generates the instances needed. 

In case you are not able to access the type directly you can use a string representing the types name or full name like this:

    OpenWindowCommand = new RelayCommand(() => CreateWindowInstance("SecondView"));

This again uses reflection to create the window.

## Remarks

Though the first solution is the cleanest one the second approach does not break the MVVM pattern. It will even work if the view model is in a different assembly and has no clue about the view-types. The only pitfall here is the loss of some minimal performance for creating the view-instances using reflection.