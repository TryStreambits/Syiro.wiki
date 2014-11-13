### Current Release ###

#### 1.0.0-rc2 (Released on November 12th, 2014) ####
* Deprecation of ```rocket.listitem.Set``` and breaking it out into more specific functionality like ```rocket.listitem.SetControl```.
* Change ```rocket.dropdown.InternalListComponentFetcher``` to ```rocket.dropdown.InnerListComponentFetcher```.
* Eliminated linkPropertiesInterface interface and simply applied those properties to the existing Object interface that we have already begun modifying.
* Simplified the variable names in the core LESS file.
* Dropped the parent + child arguments in ```rocket.component.Remove``` and simply accept multiple Component Object arguments, where **each** argument is a Component that should be removed. This means you can remove multiple Components at once by putting them into an array that you pass to the function.
* Stripped out the storage of the type key / val in ```rocket.component.storedComponents``` so now it is literally a key / val store where the key is the Component ```id``` and the value is the temporarily stored ```HTMLElement```. Should make the ```rocket.component.storedComponents``` as light as possible.

### Planned Releases ###

These planned releases and details of such releases are subject to change.

#### 1.0.0-rc3 (Planned for November 23rd, 2014) ####
* Audio Player Component (Leveraging HTML5 audio tag and JavaScript controls)
* Video Player Component (Leveraging HTML5 video tag and JavaScript controls)
* Investigate the possibility of simplifying Rocket "compiled" code to a further extent by having it replace repeated querySelector strings in the minified code with reference to a static variable.
* Drop Component-specific AddListeners functions and change to having rocket.component.AddListeners() detect arguments passed and when only a Component and Handler function are passed, it will set the listeners to a particular set.

#### 1.0.0 (Planned for November 30th, 2014) ####
* No more release candidates for 1.0.
* Cycle from -rc3 and -final will be spent on code cleanup, performance gains, ```rocket.Init()``` improvements.

## Past Releases ##

#### 1.0.0-rc1 (Released on November 9th, 2014) ####
* The first public release candidate of version 1.0 of Rocket, featuring core Components like Header, Footer, Buttons, Searchbox, Dropdowns, Lists & List Items, etc. * Rocket Component Generator code with methods to dynamically generate Rocket Components as well as a method of storing Component Elements that are generated but not in DOM yet.
* Functionality to manage Component Listening (event listening on Components) as well as some handy Component-specific Listener functions.
* Essential Device / Browser Information
* Primitive internal animation system
* Styling done in LESS in a modular fashion that is easy to tweak.
