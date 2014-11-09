Listening to Component's Events is a fairly straight-forward process. The essential thing to note is you can only listen to Components that actually provide a reason to listen to them. The best way of explaining is really to just give an example of what you probably wouldn't do, which is listen for a "online" Event on something like a Searchbox.

### Exposed Methods ###

#### Adding ####

Adding an Event Listener can be done in multiple ways and **can** also depend on the Component, though the methods for Components are 100% optional.

The generic Add Listener Event is `rocket.AddListeners()` (also referred to as `rocket.component.AddListeners()`), which has the following (all required) arguments:

Argument (In Order)| Type
------------- | -------
listeners   | string
Component | Object
handler   | Function

When using the AddListener functionality (or any Component "easy" functions), note that the Component Object is **always passed** as **argument[0]** and the relevant value (like value of a Searchbox) is passed as **argument[1]**.

Example:

``` JS
/* . . . */
rocket.AddListeners("keyup", searchboxComponentObject,
    function(){
        var searchboxComponentObject = arguments[0];
        var searchboxInput = arguments[1];
        console.log(searchboxInput);
    }
);
```

##### Component "Easy" Functions #####

Below are functions for particular Components to make adding listeners to a Component easier (hence "Easy functions").

**Button**

You can use ```rocket.button.AddListeners()``` to easily listen to a Basic Button or Toggle Button. This function will automatically add ```click MSPointerUp``` listeners, so you only need to pass the Button Component and the Handler (function).

Example:

``` JS
/* . . . */
rocket.button.AddListeners(toggleButtonComponentObject,
    function(){
        var newBooleanValue = arguments[1];
        console.log("The new Boolean value of this toggle button is: " + String(newBooleanValue));
    }
);
```

** List Item **

You can use ```rocket.listitem.AddListeners()``` to easily listen to a List Item (one without a secondary control). This function will automatically add ```click MSPointerUp``` listeners, so you only need to pass the List Item Component and the Handler (function).

Example:

``` JS
/* . . . */
rocket.listitem.AddListeners(listItemComponentObject,
    function(){
        var thisListItemObject = arguments[0];
        console.log("The following List Item was clicked: " + JSON.stringify(thisListItemObject));
    }
);
```

** Searchbox **

You can use ```rocket.searchbox.AddListeners()``` to easily listen to a Searchbox value change. This function will automatically add the ```keyup``` listener, so you only need to pass the Searchbox Component and the Handler (function).

Example:

``` JS
/* . . . */
rocket.searchbox.AddListeners(searchboxComponentObject,
    function(){
        var newSearchboxValue = arguments[1];
        console.log("This searchbox has a new value: " + newSearchboxValue);
    }
);
```

#### Removing ####

You can remove the Event Listeners from a Component by calling ```rocket.RemoveListeners()``` or ```rocket.component.RemoveListeners()``` with the following arguments:

Argument (In Order)| type
------------- | --------
listeners | string
Component Object | Object

##### Component "Easy" Functions #####

Below are functions for particular Components to make removing listeners to a Component easier (hence "Easy functions").

** Searchbox **

You can use ```rocket.searchbox.RemoveListeners()``` to easily remove the Listener from a Searchbox.

Example:

``` JS
/* . . . */
rocket.searchbox.RemoveListeners(searchboxComponentObject);
```