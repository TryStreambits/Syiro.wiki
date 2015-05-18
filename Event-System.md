Using Syiro's Event system is a fairly straight-forward process and works not just on Syiro Components, but any Element, as well as the document and window Objects. The key reason to use Syiro's Event system is that it allows you to easily call **multiple** functions for a single listener. This is helpful if you want to call multiple functions on a window resize, button press, so forth.

### Premade Listener Arrays ###

Syiro uses a particular set of listeners commonly throughout the code. To both have convenience as well as consistency, we have put listener strings into an Object that you can easily fetch from.

1. `up` and `down` are dynamically generated during `syiro.Init()` depending on whether the device supports touch or not.
2. `fullscreenchange` is typically not used outside of Syiro's requirements, but it exists if needed and automatically detects vendor-prefixed event strings as well as the standard event string.
3. `orientationchange` is provided for listening to Orientation changes. We automatically detect vendor-prefixed event strings as well as provide a `window` timer for the rarity of devices that do not support Orientation change event listening. You'll still be able to call `orientationchange` on non-supported devices and it will be abstracted away.

All these event strings can be found in `syiro.events.eventStrings`, which is an `Object`.

### Adding Event Listeners ###

Adding an Event Listener is done by calling `syrio.events.Add()` and supports adding Event Listeners to Syiro Components as well as any arbitrary `Element`, `document`, `window` , `screen`, or `document`.

Argument (In Order)| Type
------------- | -------
listeners (optional for Syiro Components)  | array of strings or string
Component | Component Object, Element, document, screen, window
handler | Function

When using this functionality, note that the Component Object or Element is **always passed** as **argument[0]** (*first argument*) and the relevant value (like value of a Searchbox) is passed as **argument[1]** to the Handler. In the event there is no value, we pass the Event data.

Example:

``` JS
syiro.events.Add(searchboxComponentObject,
    function(){
        var searchboxComponentObject = arguments[0];
        var searchboxInput = arguments[1];
        console.log(searchboxInput);
    }
);
syiro.events.Add("click", randomElement,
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

Note that on the first adding of Event Listeners, we automatically detect that a Searchbox needs to use the keyup input. If you pass any other Component besides the Searchbox, it will automatically set the listeners to `syiro.events.eventStrings["up"]` unless you've specified otherwise.

#### Removing Event Listeners ####

You can remove the Event Listeners from a Component or Element by calling ```syiro.events.Remove()``` with the following argument:

Argument (In Order)| type
------------- | --------
listeners (optional) | String or Array
Component | Component Object, Element, document, screen, window
specificFunction (optional) | Function

You can use this function to remove all event listeners (*no specificFunction provided*) or a specific function from being called (in the event multiple functions are called for the function).