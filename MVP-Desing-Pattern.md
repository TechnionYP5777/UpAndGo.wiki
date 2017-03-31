## 1. MVP Overview  
  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/mvp.png?raw=true)  
  
1) The **model** is an interface defining the data to be displayed or otherwise acted upon in the user interface. The model encompasses business objects.  
2) The **presenter** acts upon the model and the view. It retrieves data from repositories (the model), and formats it for display in the view. The presenter contains most of the business logic for application.  
3) The **view** is a passive interface that displays data (the model) and routes user commands (events) to the presenter to act upon that data. The view contains all of the UI components that make up our application. Normally, the view implementation instantiates the concrete presenter object, providing a reference to itself.  
  
Main advantages of the MVP pattern:  
1) __Testability__ – make unit-testing easier. You can test business logic separately from data processing and both of the separately from the UI rendering.  
2) _**View is dumb**_ – you have no business logic in your view, which makes it much more simple to write and test.  
3) **_Reusable_** – you can change any part of the pattern and reuse those that are left.  
  
## 2. MVP in real world.  
  
Often, though, MVP on its own is not enough to achieve aforementioned advantages. So there exist some additional techniques:  
1) **AppController** – is used to handle logic that is not specific to any presenter and instead resides at the application layer. This component contains the history management and view transition logic. View transition is directly tied to the history management and is discussed below.  
2) Once you have presenters sinking events that are sourced by widgets within views, you’ll want to take some action on these events. To do so, you’ll want to rely on an Event Bus. The **Event Bus** is a mechanism for a) passing events and b) registering to be notified of some subset of these events.  
It’s important to keep in mind that not all events should be placed on the Event Bus. Blindly dumping all of the possible events within your app on the Event Bus can lead to chatty applications that get bogged down in event handling. Not to mention, you’ll find yourself writing a fair amount of boilerplate code to define, source, sink, and act upon these events.  
App-wide events are really the only events that you want to be passing around on the Event Bus.  
3) **History and view transitions** – One of the more integral parts of any web app is the handling of history events. History events are token strings that represent some new state within your application. Think of them as “markers” for where you are in the application.  
  
In the image below you can see an example (was taken from [here](http://www.gwtproject.org/articles/mvp-architecture.html)) of how all those parts are integrated in the simple Contact List App:  
![](http://www.gwtproject.org/images/mvp_diagram.png)