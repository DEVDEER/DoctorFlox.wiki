You want to dive in very quickly? OK. Let`s go.

# Creating a project

Open Visual Studio and create a new project of type `WPF App (.NET Framework)`. Select .NET Framework 4.6.1 or newer as your target platform.

# Getting dependencies

Open the `Package Manager Console` and type

    install-package devdeer.DoctorFlox

Add another NuGet reference to [AutoFac](https://autofac.org/). We will use it as our [DI container](https://en.wikipedia.org/wiki/Dependency_injection). Type the following again in the `Package Manager Console`:

    install-package AutoFac

# Wiring up AutoFac

Add a new class to your project and name it `Variables`. Put in the following code:

    using Autofac;

    public static class Variables
    {
        public static IContainer AutoFacContainer { get; set; }
    }

The only purpose of `Variables` is holding some variables globally from the perspective of our program. The next step will explain you for what we need the `AutoFacContainer` property.

Double click on the `App.xaml.cs` file in your project and change your current class to the following:

    using System.Reflection;
    using System.Threading;

    using Autofac;

    using devdeer.DoctorFlox.Logic.Wpf;
    using devdeer.DoctorFlox.Logic.Wpf.Helpers;
    using devdeer.DoctorFlox.Logic.Wpf.Interfaces;
    using devdeer.DoctorFlox.Logic.Wpf.Locators;
    using devdeer.DoctorFlox.Logic.Wpf.Messages;

    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
        public App()
        {
            DispatcherHelper.Initialize();
            var builder = new ContainerBuilder();
            builder.Register(m => Messenger.Default).As<IMessenger>();
            builder.Register(s => SynchronizationContext.Current).As<SynchronizationContext>();
            // register all windows
            Assembly.GetExecutingAssembly().GetTypes().Where(t => !t.IsAbstract && t.IsPublic && typeof(Window).IsAssignableFrom(t)).ToList().ForEach(
                windowType =>
                {
                    builder.RegisterType(windowType).InstancePerDependency();
                });
            // register all view models
            Assembly.GetExecutingAssembly().GetTypes().Where(t => !t.IsAbstract && t.IsPublic && typeof(BaseViewModel).IsAssignableFrom(t)).ToList().ForEach(
                viewModelType =>
                {
                    builder.RegisterType(viewModelType).InstancePerDependency().OnActivated(vm => ((BaseViewModel)vm.Instance).OnInstanceActivated())
                        .OnActivating(vm => ((BaseViewModel)vm.Instance).OnInstanceActivating());
                });
            // build container and assign instance
            Variables.AutoFacContainer = builder.Build();
            // override default view model factory with AutoFac
            ViewModelLocationProvider.SetDefaultViewModelFactory(type => Variables.AutoFacContainer.Resolve(type));
        }
    }

We need to explain this a little bit. First of all we will initialize the `DispatcherHelper` built into DoctorFlox. This basically takes the current UI thread and will remember it for future use. The main part of the method now will set up dependency injection using AutoFac stuff. Basically we are telling AutoFac how to retrieve views and view models automatically when they are needed. 

If your view models are outsourced to another assembly you need to change the line for the view model registration to something like this:

    // register all view models
    typeof(MainViewModel).Assembly.GetTypes().Where(t => !t.IsAbstract && t.IsPublic && typeof(BaseViewModel).IsAssignableFrom(t)).ToList().ForEach(
        viewModelType =>
        {
            builder.RegisterType(viewModelType).InstancePerDependency().OnActivated(vm => ((BaseViewModel)vm.Instance).OnInstanceActivated())
                        .OnActivating(vm => ((BaseViewModel)vm.Instance).OnInstanceActivating());
        });

assuming that you have a type called `MainViewModel`. 

The last line in App.xaml.cs is interesting. It tells the `ViewModelLocationProvider` of DoctorFlox that it should use our AutoFac container to resolve dependencies when it is needed.

# Adding our first view model

Add a new class named `MainViewModel` to the folder `ViewModels` you created earlier. Replace the code with the following:

    using devdeer.DoctorFlox.Logic.Wpf;

    public class MainViewModel : BaseViewModel
    {
        protected override void InitData()
        {
            Caption = "Sample (LIVE)";
            base.InitData();
        }

        protected override void InitDesignTimeData()
        {
            Caption = "Sample (DESIGN)";
            base.InitDesignTimeData();
        }

        public string Caption { get; private set; }

    }

First of all we are inheriting from `BaseViewModel` which is the super class in DoctorFlox for view models. This brings in a lot of handy stuff like the 2 overloads we are using. `InitData` is called when it's time to define the view model data during runtime and `InitDesignTimeData` does the same thing - well- during design time.

Rebuild your project at this point.

# Bring in the ViewModelLocator

The locator is used so that views will have something to bind their data context again. This class is pretty simple because we simply use AutoFac to get what we need. Add a new class `ViewModelLocator` to your project and replace it's code as follows:

    using Autofac;

    using ViewModels;

    public class ViewModelLocator
    {

        public MainViewModel MainViewModel => Variables.AutoFacContainer.Resolve<MainViewModel>();

    }

So this class has a property pointing to an instance of `MainViewModel`. All the life-time stuff like using a singleton or not etc. is setup via AutoFac inside the `App.xaml.cs` (see above).

Open the `App.xaml` now and replace the code their like this (be aware to keep your namespaces!):

    <Application x:Class="{##YOURNAMESPACE##}.App"
                 xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                 xmlns:d1p1="http://schemas.openxmlformats.org/markup-compatibility/2006"
                 xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
                 d1p1:Ignorable="d"
                 xmlns:local="clr-namespace:{##YOURNAMESPACE##}"
                 StartupUri="MainWindow.xaml">
        <Application.Resources>
             <local:ViewModelLocator x:Key="Locator" d:IsDataSource="true" />
        </Application.Resources>
    </Application>

Once again: take care of all the {##YOURNAMESPACE##}-stuff! All you have to add are the lines beginning with:

- xmlns:d1p1
- xmlns:d...
- xmlns:local...
- <local:ViewModelLocator...

Rebuild your project again!

# Connecting view and view model

Now comes the easy part. Double click your `MainWindow.xaml` and add the follwing to your <Window />-tag:

    <Window x:Class="WpfApp4.MainWindow"
            ...
            Title="MainWindow" Height="350" Width="525" 
            DataContext="{Binding MainViewModel, Source={StaticResource Locator}}">
        <Grid>
        
        </Grid>
    </Window>

I ommitted some lines here. The only new line is the one starting with `DataContext=`. This tells the view to use the result of the property `MainViewModel` in our `ViewModelLocator` when it needs data.

As soon as we have done this we can access all the properties of our `MainViewModel`. We could for instance replace the `Title` of our window like this:

    Title="{Binding Caption}"

Visual Studio should give you IntelliSense on this as you type.

# Summary

Hit `F5` to view your program. Be aware that Visual Studio`s XAML designer will often not display design time data due to it's limits.

You can check out our [Sample Application](https://github.com/devdeer/DoctorFlox/tree/master/src/Ui/Ui.WpfSample) to see the complete code in action.