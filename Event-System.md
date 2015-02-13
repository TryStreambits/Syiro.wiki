Using Syiro's Event system is a fairly straight-forward process and works not just on Syiro Components, but any Element, as well as the document and window Objects. The key reason to use Syiro's Event system is that it allows you to easily call **multiple** functions for a single listener. This is helpful if you want to call multiple functions on a window resize, button press, so forth.

### Premade Listener Arrays ###

Syiro uses a particular set of listeners commonly throughout the code. To both have convenience as well as consistency, we have put these listener strings into an Object that you can easily fetch from. Check it out below:

``` JSON
/* Default values of eventString and subject to change during syiro.device.Detect() */
syiro.events.eventStrings =
{
    "down" : ["mousedown", "touchstart"],
    "up" : ["mouseup", "touchend"],
    "fullscreenchange" : ["fullscreenchange", "mozfullscreenchange", "msfullscreenchange"$
    "orientationchange" : ["orientationchange", "mozorientationchange", "msorientationcha$
}
```

### Adding Event Listeners ###

Adding an Event Listener can be done in multiple ways and **can** also depend on the Component, though the methods for Components are 100% optional.

The generic Add Listener Event is `syiro.AddListeners()` (also referred to as `syiro.events.Add()`), which has the following arguments:

Argument (In Order)| Type
------------- | -------
listeners (optional for Syiro Components)  | array of strings or string
Component | Component Object, Component Element, document, Element, window
handler   | Function

When using the AddListener functionality, note that the Component Object or Element is **always passed** as **argument[0]** and the relevant value (like value of a Searchbox) is passed as **argument[1]** to the Handler. In the event there is no value, we pass the Event data.

Example:

``` JS
/* . . . */
syiro.AddListeners(searchboxComponentObject,
    function(){
        var searchboxComponentObject = arguments[0];
        var searchboxInput = arguments[1];
        console.log(searchboxInput);
    }
);
syiro.AddListeners("click", randomElement,
    function(){
        var randomElement = arguments[0];
        var eventData = arguments[1];
        console.log(randomElement);
    }
);
syiro.events.Add(syiro.events.eventStrings["up"], document.querySelector("button"),
    function(){
        var buttonElement = arguments[0];
        console.log("Hello World");
    }
);
```

Note that on the first use of the AddListeners(), we automatically detect that a Searchbox needs to use the keyup input. If you pass any other Component besides the Searchbox, it will automatically set the listeners to `syiro.events.eventStrings["up"]` unless you've specified otherwise.

#### Removing Event Listeners ####

You can remove the Event Listeners from a Component or Element by calling ```syiro.RemoveListeners()``` or ```syiro.events.Remove()``` with the following argument:

Argument (In Order)| type
------------- | --------
listeners (optional) | String or Array
Component | Component Object, Component Element, document, Element, window
specificFunction (optional) | Function

You can use this function to remove all event listeners (*no specificFunction provided*) or a specific function from being called (in the event multiple functions are called for the function).
