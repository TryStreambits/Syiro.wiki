Listening to Component's Events is a fairly straight-forward process. The essential thing to note is you can only listen to Components that actually provide a reason to listen to them. The best way of explaining is really to just give an example of what you probably wouldn't do, which is listen for a "online" Event on something like a Searchbox.

### Premade Listener Arrays ###

Rocket uses a particular set of listeners commonly throughout the code. To both have convenience as well as consistency, we have put these listener strings into an Object that you can easily fetch from. Check it out below:

``` JSON
rocket.component.listenerStrings =
{
    "down" : ["mousedown", "touchstart", "MSPointerDown"],
    "up" : ["mouseup", "touchend", "MSPointerUp"],
    "press" : ["click"]
}
```

### Adding Event Listeners ###

Adding an Event Listener can be done in multiple ways and **can** also depend on the Component, though the methods for Components are 100% optional.

The generic Add Listener Event is `rocket.AddListeners()` (also referred to as `rocket.component.AddListeners()`), which has the following arguments:

Argument (In Order)| Type
------------- | -------
listeners (optional)  | array of strings or string
Component | Rocket Component Object or Element
handler   | Function

When using the AddListener functionality, note that the Component Object or Element is **always passed** as **argument[0]** and the relevant value (like value of a Searchbox) is passed as **argument[1]** to the Handler.

Example:

``` JS
/* . . . */
rocket.AddListeners(searchboxComponentObject,
    function(){
        var searchboxComponentObject = arguments[0];
        var searchboxInput = arguments[1];
        console.log(searchboxInput);
    }
);
rocket.AddListeners("keydown", searchboxComponentObject,
    function(){
        var searchboxComponentObject = arguments[0];
        var searchboxInput = arguments[1];
        console.log(searchboxInput);
    }
);
rocket.AddListeners(["mouseup", "touchend", "MSPointerUp"], document.querySelector("button"),
    function(){
        var buttonElement = arguments[0];
        console.log("Hello World");
    }
);
```

Note that on the first use of the AddListeners(), we automatically detect that a Searchbox needs to use the keyup input. If you pass any other Component besides the Searchbox, it will automatically set the listeners to "click MSPointerUp" unless you've specified otherwise.

As you can see in the second AddListeners(), we used three arguments instead of two, where the first argument is the listeners. In that example, we opted to use ```keydown``` instead of ```keyup```.

#### Removing Event Listeners ####

You can remove the Event Listeners from a Component by calling ```rocket.RemoveListeners()``` or ```rocket.component.RemoveListeners()``` with the following argument:

Argument (In Order)| type
------------- | --------
Component Object | Object

```
Note: rocket.component.RemoveListeners currently doesn't support removing
from Elements. This will be resolved in 1.0.5.
```
