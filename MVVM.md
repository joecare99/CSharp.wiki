# MVVM - Pattern
the [[MVVM]] - Pattern is a technique to handle GUI-Application, in opposide to the [MVC](https://wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)/[MVP](https://wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter)-Pattern it implements a clear need-to-know structure. 
The Application is divided into three main components.

See [Wikipedia: MVVM-Pattern](https://wikipedia.org/wiki/Model_View_ViewModel)
```mermaid
flowchart LR;
   subgraph View
    A[View]==>B[Converter];
    A==>C[Validator];
    click A href "MVVM_View"
    click B href "MVVM_Converter"
    click C href "MVVM_Validator"
   end
subgraph ViewModel
    D[ViewModel];
    click D href "MVVM_ViewModel"
end
subgraph Model
    E[Model];
    click E href "MVVM_Model"
end    
A -- read/write properties --> D
A -- read/execute commands --> D
B -- read/write properties --> D
D -- read/write data --> E
A -- read/write properties --> E
```
## The [Model](MVVM_Model)
Here the real work of the application is done. data-handling, storing, aquiring, shifting, calculation ...

See [Bussiness-logic](https://wikipedia.org/wiki/Business_logic)<br/>
See also the [MVVM - Tutorial](CSharpBible-MVVM-Tutorial) in this repository
## The [ViewModel](MVVM_ViewModel)
the classes of this part concentrate purely on the task to prepare the data for the GUI in a way that is agnostic of the GUI itself.
Classes of the [ViewModel](MVVM_ViewModel) should only know if things in this and the [Model](MVVM_Model)-part.
## The [View](MVVM_View) (Views)
_Here "[View](MVVM_View)" as a name of the part is givenen the name if it's parts -> the views._

This is the part that defines the **GUI**. it should mostly relay on data provided by the [ViewModel](MVVM_ViewModel), and also send events (commands) to the [ViewModel](MVVM_ViewModel).
Any visual component (e.G: a window, a page, a user-control ...) is considerd a [View](MVVM_View) and is implemented in a viewing-class. 
As a rule of thumb - every [View](MVVM_View)-class has its dedicated [ViewModel](MVVM_ViewModel)-class    