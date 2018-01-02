## Summary

To communicate between different components in a MVVM application without bringing in the need of adding references between them (which is not always possible without breaking the pattern itself) you can use the [Messenger](https://github.com/devdeer/DoctorFlox/blob/master/src/Logic/Logic.Wpf/Messages/Messenger.cs).

The idea of the `Messenger` is to provide a bus on which you can send and retrieve messages. To allow the framework to wire-up everything in the correct way, there is only one messenger per `AppDomain` (singleton). 

## Finding the Messenger

Each type inherting from `BaseViewModel` will have a property `MessengerInstance`. This is important because the messenger-access must always take exactly the same instance. To ensure this we made the constructor of `Messenger` `internal` so that you can't type in something like `new Messenger()`.

So from inside a type that inherits from `BaseViewModel` just use the following:

    MessengerInstance.Send(...);

If you are in a class that does not inherit from `BaseViewModel` you can use the follwing factory:

   Messenger.Default.Send(...);

Both implementations will link to exactly the same messenger-instance.

## What kind of data to send

Many people decide to send just text over the wire. So one could imagine to implement a kind of a simple protocol by sending strings like `MSG01|Means something in my case` and `MSG02|Means something else`. However we find this kind of unclear and "magic" which in most cases is not intended.

To give you a starting point we provide the types `Message` and `Message<TSender, TTarget>`. Both of them provide the properties `Sender` and `Target` to allow you to define the endpoints of the specific message.

To give you an example lets imagine you have 2 view models `FirstViewModel` and `SecondViewModel`. Whenever a user performs the `SendMessageCommand` on `FirstViewModel` we want the `SecondViewModel` to automatically understand that this message was sent to it and to consume it.

The first step in this example would be to implement the sending of the message in the `FirstViewModel`.

## Sending messages

From inside the `FirstViewModel` all we have to do is to send the message:

    protected override void InitCommands()
    {
        base.InitCommands();
        SendMessageCommand = new RelayCommand(() => MessengerInstance.Send(new Message<FirstViewModel, SecondViewModel>(this));      
    }

So in this sample we create a `Message` that takes the informations about sender and target in it's type itself. We will use a constructor that only passes `this` to this message because normally one view model does not necessarily know anything about another.

## Receiving messages

To complete the sample we know need to consume this message in the `SecondViewModel`. We prepared an override for you in `BaseViewModel` to do this at the right moment:

    protected override void InitMessenger()
    {
        base.InitMessenger();
        MessengerInstance.Register<Message<FirstViewModel, SecondViewModel>>(
            this,
            ThreadCallbackOption.UiThread,
            m =>
            {
                Trace.TraceInformation($"We've got a message from the first view model.");                
            });
    }

The 3 parameters the `Register` method expects are

1. The instance which will be responsible for holding the registration. If you can't define this here (maybe because you call this code from within a static method) you can simply pass `null` here. You should only `null` this if you can't avoid it.
2. A `ThreadCallbackOption` telling the executing logic on which thread to execute the logic in the 3rd paramter. This is important because often you can't tell if the sending part was executed on the UI thread. Using this code you will not have to take care of thread-sync on you own.
3. An `Action<T>` which expects it's only parameter to be the `Message` itself.

Notice that even if we would send 2 messages now in `FirstViewModel`:

    protected override void InitCommands()
    {
        base.InitCommands();
        SendMessageCommand = new RelayCommand(() => MessengerInstance.Send(new Message<FirstViewModel, SecondViewModel>(this));   
        SendMessageCommand = new RelayCommand(() => MessengerInstance.Send(new Message<FirstViewModel, object>(this));      
    }

we only execute the logic on receiver-side once because the type of the second message does not match the registration.

## Sending data too

In most cases you want to send a bit information together with sender and target. For this purposes we've implemented the `DataMessage` and `DataMessage<TSender, TTarget, TData>`. They are inheriting from `Message` and `Message<TSender, TTarget>` and adding a property `Data`. It's best to understand by extending our sample.

So in the `FirstViewModel` we change the code as follows:

    protected override void InitCommands()
    {
        base.InitCommands();
        SendMessageCommand = new RelayCommand(() => MessengerInstance.Send(new DataMessage<FirstViewModel, SecondViewModel, string>(this, "Hello World!"));   
    }

Then in the `SecondViewModel` we would change the registration:

    protected override void InitMessenger()
    {
        base.InitMessenger();
        TraceMethodName();
        MessengerInstance.Register<DataMessage<FirstViewModel, SecondViewModel, string>>(
            this,
            ThreadCallbackOption.UiThread,
            m =>
            {
                Trace.TraceInformation($"Message from first view: {m.Data}.");
            });
    }

## Memory considerations

For avoiding problems regarding memory leaks the complete implementation of `Messenger` internally uses weak types. So if you register the `SecondViewModel` to any message and this would be implemented like an event-handler we would have to make sure to clean all this stuff up. If we wouldn't there wouldn't be a way for the garbage collector to get rid of the instance of our view model when it's no longer needed.

To avoid this, all registration are implemented using types inheriting from `WeakAction` and `WeakReference`. You don't have to fully understand this but it's good to have this in mind.

## Remarks

Please note that you can use your own message types or inherit from `Message` or `DataMessage` as you like.