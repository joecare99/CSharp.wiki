# [[MVVM]] - Tutorial
Lessons and best practices with the MVVM 

## Basic concepts
### Property-change-notification
The way [[MVVM]] works for displaying (generally handling) is by a technique called Property-change-notification.
The [ViewModel](MVVM_ViewModel) (-class) implements properties for all information that is about to display in a [View](MVVM_View).
It notifies the [View](MVVM_View) ([window](GUI_Window), [Page](GUI_Page), [UserControl](GUI_UserControl) ...) of any change of it's properties.
This is done by an event that tells everyone, that a property of an class has changed. The event contains the class as sender, and the name of the property. By subscibing to 




