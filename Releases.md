### Current Release ###

#### 1.0.0-rc1 (Released on November 9th, 2014) ####
* The first public release candidate of version 1.0 of Rocket, featuring core Components like Header, Footer, Buttons, Searchbox, Dropdowns, Lists & List Items, etc. * Rocket Component Generator code with methods to dynamically generate Rocket Components as well as a method of storing Component Elements that are generated but not in DOM yet.
* Functionality to manage Component Listening (event listening on Components) as well as some handy Component-specific Listener functions.
* Essential Device / Browser Information
* Primitive internal animation system
* Styling done in LESS in a modular fashion that is easy to tweak.


### Planned Releases ###

These planned releases and details of such releases are subject to change.

#### 1.0.0-rc2 (Planned for November 16th, 2014) ####
* Deprecation of ```rocket.listitem.Set``` and breaking it out into more specific functionality like ```rocket.listitem.SetControl```.
* Change ```rocket.dropdown.InternalListComponentFetcher``` to ```rocket.dropdown.InnerListComponentFetcher```.
* Eliminate linkPropertiesInterface interface and simply apply those properties to the existing Object interface that we have already begun modifying.
* Investigate simplifying the color palette or renaming some of the color variables to something more understandable instead of vague terminology like "DarkWhite".
* Drop the parent + child arguments in ```rocket.components.Remove``` and simply accept multiple Component Object arguments, where **each** argument is a Component that should be removed.

#### 1.0.0-rc3 (Planned for November 23rd, 2014) ####
* Audio Player Component (Leveraging HTML5 audio tag and JavaScript controls)
* Video Player Component (Leveraging HTML5 video tag and JavaScript controls)
* Investigate the possibility of simplifying Rocket "compiled" code to a further extent by having it replace repeated querySelector strings in the minified code with reference to a static variable.

#### 1.0.0 (Planned for November 30th, 2014) ####
* No more release candidates for 1.0.
* Cycle from -rc3 and -final will be spent on code cleanup, performance gains, ```rocket.Init()``` improvements.