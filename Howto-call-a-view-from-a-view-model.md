A very common task to accomplish in MVVM applications is to open another window from within the logic of a view model. DoctorFlox makes this task a lot easier. 

## The problem

The MVVM pattern defines that a view model is not allowed to "know" anything about any of the views in the application. On the other hand a view models lifecycle begins normally whenever a view binds it data context against an instance of it. This brings in a form of a devils cycle. This is because in most cases you want to use a certain `ICommand` in one view model to perform the operation of opening another window which will instantiate it's view model and so on.

To solve this problem without falling back to code behind DoctorFlox provides 2 solutions.

## Solution 1: Using the Messenger

The best way to perform this task in terms of the MVVM pattern would be to use the `Messenger`. The idea is that the first view model sends a message stating that it "wants" a window to be opened. Then some component (we call it a "MessageListener") will receive this "wish" and perform the operation of instantiating the window.

To accomplish this, all you need to do is to push a `WindowOpenRequestMessage` to the `Messenger` whenever the command for opening the window is triggered:

    protected override void InitCommands()
    {
        base.InitCommands();       
        OpenChildWindowCommand = new RelayCommand(
            () =>
            {
                MessengerInstance.Send(new WindowOpenRequestMessage(WindowType.SecondWindow));                
            });
    }

This message inherits from `DataMessage<T>`:

    public class WindowOpenRequestMessage : DataMessage<WindowType>
    {
        public WindowOpenRequestMessage(WindowType data) : base(data)
        {            
        }
    }

The `WindowType` is an enum that we have defined:

    public enum WindowType
    {
        Unkown = 0,
        MainWindow = 1,
        SecondWindow = 2
    }

The next step is to bring in a new class in our view-project (see: [MessageListener](https://github.com/devdeer/DoctorFlox/blob/master/src/Ui/Ui.WpfSample/MessageListener.cs)) The purpose if this class is not handle all `Messenger`-messages on a single place.

To ensure that this class is instantiated together with our first view, we will use a trick here. In the sample linked above you can see that there is a kind of senseless property `IsValid` which always returns `true`. We did this on purpose. Now in the first step we can make the `MessageListener` to an app-resource in `App.xaml`:

    <Application.Resources>
        ...
        <WpfSample:MessageListener x:Key="MessageListener" x:Shared="True" />
        ...
    </Application.Resources>

This can be used as a variable now and we will bind it using the `IsValid`-property mentioned earlier in the `MainWindow`:

    <Window x:Class="devdeer.DoctorFlox.Ui.WpfSample.MainWindow"
            ...
            IsEnabled="{Binding IsValid, Source={StaticResource MessageListener}}"
            ... />

This way we don't have to take care about instantiating the `MessageListener` because it will come to life as soon as there is a main window.

Inside of the `MessageListener` there is a central method which takes care of all messages that should be handled globally:

    Window window = null;
    switch (message.Data)
    {
        case WindowType.ChildWindow:
            window = new ChildWindow();
            break;
        case WindowType.CollectionWindow:
            window = new ChildWindow();
            break;
    }
    if (window == null)
    {
        // we cannot open the type of window the caller intented to
        throw new ApplicationException("Invalid window type.");
    }
    // set the owner to the main window and open the window
    window.Owner = Application.Current.MainWindow;
    try
    {
        window.ShowDialog();
    }
    catch (Exception ex)
    {
        throw new ApplicationException("Could not open the window!", ex);
    }

Now every time we will introduce a new window to our application we have to add a corresponding value to the `WindowType`-enum, perform some changes on the `switch` in `MessageListener` and send a message containing the new enum to fire 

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