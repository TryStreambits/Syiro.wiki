### Current Release ###

#### 1.0.0-rc3 (Released on November 23rd, 2014) ####
* Audio Player Component (Leveraging HTML5 audio tag and JavaScript controls)
* Video Player Component (Leveraging HTML5 video tag and JavaScript controls)
* A new function, rocket.component.FetchComponentObject, has been added that allows you to get the Component Object of an Element in the DOM. No longer do you have to manually keep track of Component Objects.
* Arguably the most controversial part of RC3 is the deprecation of IE10 and below. As Internet Explorer 10 does not support MutationObserver, we have been using window timers in order to do some more automated things, which led a decrease in performance. With the leveraging of some HTML5 semantic elements as well (that aren't supported in IE10 and below), we have opted to simply remove IE10 support.
 - Note: We may be adding back the window timers through an optional, downloadable, plugin, which is only necessary if you want to provide some *partial* support for IE10 and below users, but that is still to be decided.
* Switched from Google Closure Compiler to UglifyJS2 due to issues with Closure Compiler "simple optimizations" interfering with rocket.player functionality.
* Dropped Component-specific AddListeners functions. rocket.component.AddListeners() detects arguments passed and when only a Component and Handler function are passed, it sets the listeners to a particular set based on the Component type.
* Addition of a "disabled" effect that gives the illusion that a component is disabled by dropping opacity. You can apply this by using the ```data-rocket-component-disabled``` attribute.

### Planned Releases ###

These planned releases and details of such releases are subject to change.

#### 1.0.0 (Planned for November 30th, 2014) ####
* No more release candidates for 1.0.
* Tweak Dropdown code to enable icon-only Dropdown Label. May need to break Dropdown syntax in order to get it working.
* Lots of code cleanup, performance gains, ```rocket.Init()``` improvements.
* Implement `click` listener on `video` so you can quickly play / pause video without having to click Play / Pause Button.
* Investigate adding an extensible section after a video has finished playing that provides developers the ability to enable users to share the video or do other developer-defined functionality.
* Review possibility of adding `wheel` event support for changing time location and volume levels in the `input[type="range"]` in the Player Control component.
* Switch to using an `img` tag instead of leveraging `video`'s `poster` attribute. Should help with situations where the image doesn't fill the entire Player.

## Past Releases ##

#### 1.0.0-rc2 (Released on November 12th, 2014) ####
* Deprecation of ```rocket.listitem.Set``` and breaking it out into more specific functionality like ```rocket.listitem.SetControl```.
* Change ```rocket.dropdown.InternalListComponentFetcher``` to ```rocket.dropdown.InnerListComponentFetcher```.
* Eliminated linkPropertiesInterface interface and simply applied those properties to the existing Object interface that we have already begun modifying.
* Simplified the variable names in the core LESS file.
* Dropped the parent + child arguments in ```rocket.component.Remove``` and simply accept multiple Component Object arguments, where **each** argument is a Component that should be removed. This means you can remove multiple Components at once by putting them into an array that you pass to the function.
* Stripped out the storage of the type key / val in ```rocket.component.storedComponents``` so now it is literally a key / val store where the key is the Component ```id``` and the value is the temporarily stored ```HTMLElement```. Should make the ```rocket.component.storedComponents``` as light as possible.

#### 1.0.0-rc1 (Released on November 9th, 2014) ####
* The first public release candidate of version 1.0 of Rocket, featuring core Components like Header, Footer, Buttons, Searchbox, Dropdowns, Lists & List Items, etc. * Rocket Component Generator code with methods to dynamically generate Rocket Components as well as a method of storing Component Elements that are generated but not in DOM yet.
* Functionality to manage Component Listening (event listening on Components) as well as some handy Component-specific Listener functions.
* Essential Device / Browser Information
* Primitive internal animation system
* Styling done in LESS in a modular fashion that is easy to tweak.
