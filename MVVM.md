# MVVM - Pattern
the [[MVVM]] - Pattern is a technique to handle GUI-Application, in opposide to the [MVC](https://wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)/[MVP](https://wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter)-Pattern it implements a clear need-to-know structure. 
The Application is divided into three main components.

See [Wikipedia: MVVM-Pattern](https://wikipedia.org/wiki/Model_View_ViewModel)
## The [Model](MVVM Model)
Here the real work of the application is done. data-handling, storing, aquiring, shifting, calculation ...
## The [[ViewModel]]
the classes of this part concentrate purely on the task to prepare the data for the GUI in a way that is agnostic of the GUI itself.
Classes of the [[ViewModel]] should only know if things in this and the [Model](MVVM Model)-part.
## The [View](MVVM View) (Views)
_Here "[View](MVVM View)" as a name of the part is givenen the name if it's parts -> the views._

This is the part that defines the **GUI**. it should mostly relay on data provided by the [[ViewModel]], and also send events (commands) to the [[ViewModel]].
Any visual component (e.G: a window, a page, a user-control ...) is considerd a [View](MVVM View) and is implemented in a viewing-class. 
As a rule of thumb - every [View](MVVM View)-class has its dedicated [[ViewModel]]-class    