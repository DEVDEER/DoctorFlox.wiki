## Summary

It's a common scenario in many projects to show a simple message box. Using MVVM this can be a mess because normally you would have to use messages to let the underlaying view to the work for you. This is because in most scenarios you want to pass in the owner of the message box to the call too. This is important so that the message box cannot hide itself behind the window that called her.

## BaseViewModel has everything in place

Because we already implemented logic to auto-detect the view for a view model using the `AssociatedView` property we are able to provide another convenience method called `ShowMessageBox`. There are several overloads inspired by the overloads of the original message box.

    public class MyViewModel : BaseViewModel
    {
        public override void OnInstanceActivated()
        {
            base.OnInstanceActivated();
            // just show a message box
            ShowMessageBox($"I'm just a message");
            // show a message box defining title, buttons and icon too and retrieve the button clicked by the user
            var result = ShowMessageBox($"Are you sure?", "This is the caption", MessageBoxButton.YesNo, MessageBoxImage.Question);
        }        
   }

The internally implementation will make sure that the message-boxe`s owner is set to the correct window.