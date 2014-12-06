### Current Releases ###

#### Stable ####

#### 1.0.0 (Released on November 30th, 2014) ####
* First major release of Syiro.
* Includes the features in 1.0.0 RC1-3.
* Implemented use of img for Video Player Component cover art instead of the Video Player Component's inner video element `poster` attribute, which helps when the image may not fill the entire Player.
* Implemented height and width dimensions defining for the Video Player. The Video Player will ensure it maintains a 16:9 aspect ratio.
* You can click on the video image / poster or the video itself to play / pause the video instead of just the play button.
* You can now define a width for the Audio Player.
* The Audio Player and Video Player Component will now scale down for low-resolution devices.
* A Menu is now available for use in both the Audio Player and Video Player components that serves as a place to easily share the content. The Player Share section uses List and List Item Components, so the API is familiar.
* Completely rewrote how Dropdowns work in Syiro. Dropdowns no longer have an inner list, are more flexible in that they now allow icon-only view (great for mobile devices), and the List associated with it will not clip outside the page (happened in the process of the rewrite in certain instances on mobile devices).
* The `syiro.Init()` has gotten some performance improvements. The `syiro.plugin.alternativeInit` system also was modified as a result of Syiro changes.
* Tweak Dropdown code to enable icon-only Dropdown Label. May need to break Dropdown syntax in order to get it working.
* Lots of code cleanup, performance gains, ```syiro.Init()``` improvements.
* `syiro.component.AddListeners()` was changed significantly and now works on any arbitrary Element, instead of just Syiro Components.
* `syiro.component.CSS` was rewritten to be more reliable and performant. It also now works on any arbitrary Element, instead of just Syiro Components.
* The core Player functionality has been refactored. You can now programmatically set the volume (`syiro.player.SetVolume()`), set the time (location) of the content (`syiro.player.SetTime()`), set sources for the video after it has been generated (handy for using the Audio Player or Video Player Components in playlists - `syiro.player.SetSources()`), completely reset the player to default state (`syiro.player.Reset()`) and toggle the showing of the share dialog (`syiro.player.ToggleShareDialog`). These functions accompany existing functions from `1.0.0-rc3`.
* Another result of the refactoring of core Player functionality is that the functionality for easily calculating hours, minutes, and seconds based on seconds provided was turned into a utility. It is the first function of our new `syiro.utilities` module and calling `syiro.utilities.SecondsToTimeObject()` will return an Object with the applicable Object key / vals.
* There has been significant reductions in LESS code with the introduction of JavaScript-based scaling for Audio Players and Video Players. Fixes were implemented to fix issues with IE11.

**Known Issues (Will be resolved in 1.0.5-rc2):**

* Livestreaming remains untested. Livestream functionality will be ensured in 1.0.5.

**Known Issues (Fixed in 1.0.5-rc1):**

* There is no easy way of telling if a browser supports codecs provided by you. This will be fixed in 1.0.5.
* When a browser attempts to loads content, it can possibly return `NaN` for the `audio` or `video` `duration` property. This will be fixed in 1.0.5.
* Sometimes when playing a video that is 2 hours long (or mote), the Video Player `time` will be long enough to cause the buttons to overflow. Once again, will be fixed in 1.0.5.

#### Devel ####

#### 1.0.5-rc1 (Released on December 5th, 2014) ####
* Implemented an Audio Player and Video Player message regarding a lack of codec support (since the browser will simply fail to get the duration of a video if the codec isn't supported).
* Bug fixes regarding not properly handling NaN and Inf. (streaming) values returned from the Audio Player and Video Player's innerContentElement (`audio` or `video`) duration property. Also fixed a UI overflow bug where if the duration was over two hours, the `time` in Audio Player and Video Player components would be too long and force the volume button and menu button to overflow outside the Player.
* Move `syiro.component.Animate()` into a new module, most likely `syiro.animation` and support fade in and fade out.
* Bug fixes noted from "Known Issues" in 1.0.0.
* Implement ```syiro.listitem.SetImage``` so you can set an image for the List Item (takes the place of a Control, but floats to the left and not right).

### Planned Releases ###

These planned releases and details of such releases are subject to change.

#### 1.0.5-rc2 (Planned for December 14th, 2014) ####
* Ensure livestreaming video and audio works properly **on mobile devices**.
* Have Syiro understand orientation changing and have that understanding be fleshed out in the automatic scaling of the Audio Player and Video Player.
* Completely revamp how listeners work with Syiro, allowing multiple functions to be tied to a single event on a per-Component (or Element) basis. This will enable us to use `syiro.component.RemoveListeners()` without "wiping out" any child Node event handlers of the Node we are removing an Event Listener from. We will also be updating ```syiro.component.RemoveListeners()``` during this time to work on any arbitrary Element.

#### 1.0.5 (Planned for December 21st, 2014) ####
* Purely focus on IE11 support, code refactoring, stability and performance. Ensuring it is solid for release.

#### 1.1.0-rc1 (Planned for January 11th, 2014) ####
* Implement support in Searchbox Component for auto-suggestions, leveraging List and List Item Components to provide interactable suggestions.

#### 1.1.0-rc2 (Planned for January 18th, 2014) ####
* "Open" List Items up to being more generic containers rather than the currently restrictive functionality that is allowed.

#### 1.1.0 (Planned for January 25th, 2014) ####
* Implement aria accessibility into Components, making it easier for individuals with disabilities to use Syiro Components.

### Past Releases ###

#### 1.0.0-rc3 (Released on November 23rd, 2014) ####
* Audio Player Component (Leveraging HTML5 audio tag and JavaScript controls)
* Video Player Component (Leveraging HTML5 video tag and JavaScript controls)
* A new function, syiro.component.FetchComponentObject, has been added that allows you to get the Component Object of an Element in the DOM. No longer do you have to manually keep track of Component Objects.
* Arguably the most controversial part of RC3 is the deprecation of IE10 and below. As Internet Explorer 10 does not support MutationObserver, we have been using window timers in order to do some more automated things, which led a decrease in performance. With the leveraging of some HTML5 semantic elements as well (that aren't supported in IE10 and below), we have opted to simply remove IE10 support.
 - Note: We may be adding back the window timers through an optional, downloadable, plugin, which is only necessary if you want to provide some *partial* support for IE10 and below users, but that is still to be decided.
* Switched from Google Closure Compiler to UglifyJS2 due to issues with Closure Compiler "simple optimizations" interfering with syiro.player functionality.
* Dropped Component-specific AddListeners functions. syiro.component.AddListeners() detects arguments passed and when only a Component and Handler function are passed, it sets the listeners to a particular set based on the Component type.
* Addition of a "disabled" effect that gives the illusion that a component is disabled by dropping opacity. You can apply this by using the ```data-syiro-component-disabled``` attribute.

#### 1.0.0-rc2 (Released on November 12th, 2014) ####
* Deprecation of ```syiro.listitem.Set``` and breaking it out into more specific functionality like ```syiro.listitem.SetControl```.
* Change ```syiro.dropdown.InternalListComponentFetcher``` to ```syiro.dropdown.InnerListComponentFetcher```.
* Eliminated linkPropertiesInterface interface and simply applied those properties to the existing Object interface that we have already begun modifying.
* Simplified the variable names in the core LESS file.
* Dropped the parent + child arguments in ```syiro.component.Remove``` and simply accept multiple Component Object arguments, where **each** argument is a Component that should be removed. This means you can remove multiple Components at once by putting them into an array that you pass to the function.
* Stripped out the storage of the type key / val in ```syiro.component.storedComponents``` so now it is literally a key / val store where the key is the Component ```id``` and the value is the temporarily stored ```HTMLElement```. Should make the ```syiro.component.storedComponents``` as light as possible.

#### 1.0.0-rc1 (Released on November 9th, 2014) ####
* The first public release candidate of version 1.0 of Syiro, featuring core Components like Header, Footer, Buttons, Searchbox, Dropdowns, Lists & List Items, etc. * Syiro Component Generator code with methods to dynamically generate Syiro Components as well as a method of storing Component Elements that are generated but not in DOM yet.
* Functionality to manage Component Listening (event listening on Components) as well as some handy Component-specific Listener functions.
* Essential Device / Browser Information
* Primitive internal animation system
* Styling done in LESS in a modular fashion that is easy to tweak.
