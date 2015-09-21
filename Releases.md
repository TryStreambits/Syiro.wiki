### Current Releases ###

#### Stable ####

#### 1.5.3 ####

**Released on August 31st, 2015.**

- Eliminated temporary fix for nested Lists and their Header toggling with more permanent one, introduced by improving `syiro.list.Toggle`.
- Changed `syiro.utilities.ElementCreator` to use `syiro.utilities.TypeOfThing` for accurate Element checking.

#### Devel ####

#### 1.6.0-rc1 ####

**Released on September 21st, 2015.**

* Fixes:
 * Improvements to `syiro.utilities.TypeOfThing`. It now properly detects when "thing" is undefined and better detection for when it is an actual Array.
 * Fixes to Basic Button positioning in navbar, empty button width fixes, Navbar will no longer sit above a Sidepane and Content Overlay.
 * Fixes to `syiro.device.height` and `syiro.device.width`.
 * Changed Content Overlay positioning to `fixed` so a website that exceeds 100% device height and therefore needs scrolling have a fixed Content Overlay over it.
* Improvements:
 * Refined interfaces, introducing the ComponentObject interface and using that throughout Syiro code to differentiate between Object and ComponentObject.
 * Separated out Lists in Sidepane into different `div` container so we can enable scrollable navigation. As a result, in this release, defining a logo or Searchbox Component Object in the `items` key/val properties during creation of a Sidepane will no longer work. They are their own dedicated `logo` and `searchbox` keys now.
 * Refactored @media selectors in Sidepane.
 * Links are now supported in List Item Components via `syiro.listitem.SetLink()`, which uses the standard LinkPropertiesInterface that the Navbar uses. You can also set a link
during creation of a List Item by applying a LinkPropertiesInterface to a `link` key in the properties Object. You are allowed to have an image while using a link inside the List Item.
 * Completely rewrote Data system.
### Planned Releases ###

These planned releases and details of such releases are subject to change.

#### Current Status ####

-- [Planned 4 week hiatus to improve developer experience. Read Here.](http://stroblindustries.com/index.html#syiro-1-6-schedule-change) --

#### 1.6.0-rc1 ####

**Planned for September 21st, 2015.**

- Implement performance optimization tracking and benchmarking.
- Change `syiro.data.Manage` to automatically cleanup Objects if they are empty.
- Separate out `img` / `picture`, along with the Searchbox Component, from Sidepane content div to enable the Sidepane's content 
to be easily scrollable without doing so to the image and Searchbox.
- Implement link support in List Items, along with a `syiro.listitem.SetLink` function.
- Fix `syiro.device.height`.

#### 1.6.0-rc2 ####

**Planned for October 5th, 2015.**

- "Grid view" container.

#### 1.6.0 ####

- Deprecate:
 - `Dropdown` module.
- Merge `syiro.audioplayer` and `syiro.videoplayer` code into `syiro.mediaplayer` (with backwards compatibility).

#### Sometime in 1.7 cycle ####

- Deprecate:
 - Backwards compatibility change from `false` to `""` (empty string) in all functions except `syiro.component.CSS`.
 - `syiro.generator` module.

### Past Releases ###

#### 1.5.2 ####

**Released on August 21st, 2015.**

- Deprecation of old Navbar functions, as well as Header and Footer Components.
- Implemented `syiro.utilities.TypeOfThing`, eliminating a lot of redundant type checking, including 
`syiro.component.IsComponentObject()`.
 - All references to `syiro.component.IsComponentObject()` have been changed to TypeOfThing().
 - `syiro.component.FetchComponentObject()` has been simplified as a result and more robust.
- Some type checking fixes were implemented in `syiro.component.CSS()`. 
- Large chunks of `syiro.component.Add()` and `syiro.component.Remove()` have been cleaned up, lots of variable declarations removed and more robust adding of different Elements and Objects.
- Eliminated unnecessary temp element setting in syiro.animation module.
- Simplification in multiple places in syiro.button module.
- Implemented throughout multiple modules a simplified boolean assignment, eliminated a multitude of if statement in exchange for simplified comparisons, which is very noticable in `syiro.device.Detect()`.
- Continued implementation of for..of usage in Typescript code.
- Massive cleanup of syiro.events module, separating the triggering of events into `syiro.events.Trigger`, which now enables the manual triggering of events (utilitized by Searchbox functionality).
- Implementation of Button Component inside Searchbox, which triggers events tied to `input` event on the Searchbox's inner input Element. You can now disable the input triggering for the Searchbox input and only use the Button if you set `DisableInputTrigger` to `true` (which isn't default) in Searchbox properties when creating a Searchbox.
- Fixes to player menu inner List styling.

#### 1.5.1 ####

**Released on August 15th, 2015.**

- Implemented List Headers and nested Lists inside List Components.
- Bug fix to `syiro.component.Add` and tweaks to `syiro.init` functions.
- Increased Sidepane width by `50px`.

#### 1.5.0 ####

**Released on August 7th, 2015.**

- Refactored Syiro Player code:
 - Completely changed Syiro Player initialization, which is now `syiro.init.Player()` and `syiro.init.PlayerControl()` and binds the proper Objects to reduce in-function calls.
 - Tweaked touch detection for Player to enable faster functions.
 - Implemented `syiro.player.IsPlayable()` and `syiro.player.IsStreamable()`, both which return `boolean`values as well as change the player accordingly.
 - Improved the use of Syiro's data system, eliminating unnecessary checks and added more Delete calls instead of "adding" as false (which is return if key doesn't exist anyways).
 - Simplified `syiro.player.PlayOrPause()`.
 - Simplified `syiro.player.SetSources()`
 - Fixes to volume button toggling.
 - `syiro.player.SetTime()` now enables you to provide any `Number` from 0.1 to 100 and we will set the volume properly.
- It is now possible to only define an artist or song in the Audio Player.
- Dropped `font-smoothing` style attribute from body since only vendor prefixed ones are used currently.
- Cleanup of interfaces.ts, eliminated **all** unnecessary comparisons of values to true booleans.

**Known Issues:**

- Gecko-based browsers do not properly render `linear-gradient`on the slider in the Players.
- Just ignore the dynamicTest page. It is *derp* to say the least.

#### 1.5.0-rc2 ####

**Released on July 24th, 2015.**

- Rewrote and refactored large amounts of Syiro's Init system, splitting it off into a new module `syiro.init`.
- Resolved issues with incorrect Toggle Button active value being provided to functions.
- Changed all `Generate()` calls with `New()` when creating Components. `Generate()` is still available for backwards compatibility.
- Changed `module` to `namespace` in accordance with finalized Typescript 1.5 release.
- Refactored MutationObserver support, which is now implemented in `syiro.device.Detect()`, resolving issue #2. As a result, `syiro.device.SupportsMutationObserver`
now exists and there are accurate screen height / width information now being provided via `syiro.device.height` and `syiro.device.width` on non-MutationObserver supported
browsers, such as some IE versions. You will still need to add a Syiro Component for it to properly trigger, but it is a fix for oudated browsers nonetheless.

#### 1.5.0-rc1 ####

**Released on July 10th, 2015.**

- Implemented Bootstrap utility that enables you do easily start developing on / with Syiro, accessible at [StroblIndustries/CodeUtils](https://github.com/StroblIndustries/CodeUtils).
- Rewrite of core Positioning logic.
- `syiro.component.CSS` now enables you to pass along an empty string `""` to remove a style attribute.
 - You can still pass along `false` to remove a style attribute. This will be deprecated around **1.9.0**.
- Implemented `syiro.device.height` and `syiro.device.width` variables that provide accurate screen dimensions.
 - Note: An element needs to be inserted into the DOM for it to accurately calculate the height.
- Simplified `syiro.events.Handler` detection of `input` Elements.

Known Issues:

- `syiro.device.height` and `syiro.device.width` are currently only triggered for browsers that support `MutationObserver`.
 - This will be resolved in `1.5.0-rc2`.

 #### 1.4.0 ####

**Released on June 27th, 2015.**

- Moved developer tooling to its own repository, [CodeUtils](https://github.com/StroblIndustries/CodeUtils).
- Implemented Toasts, a way of informing the user on particular actions (like sending an email), as well as an optional way of using that Toast as a "dialog box".
- Eliminated alternativeInit.min.js, the alternativeInit code has been merged into `syiro.Init()`. The Init code has also been slightly refactored and simplified.
- Refactored how we render and handle icons.
- Further simplification of Player code, eliminating redundant functions for Player Buttons.
- Styling fixes to Dropdown Buttons and their associated Lists.
- Changed lots of API functions involving setting attributes (like `SetImage`) to ensure you can reliably call them with an empty string rather than wonder if you need to pass a boolean `false` instead.
 - Also changed `syiro.component.Add`. Alongside the confusing boolean passing you can do, you can now use the **default** method of passing either a string containing `prepend` or `append`. Should make it vastly more clear the intent of the call when reading and writing code.
- Reduced FadeIn / FadeOut animation times.
- Improved dynamicTest.

#### 1.4.0-rc2 ####

**Released on June 13th, 2015.**

**UX:**

* iOS Theming
 * Primarily font refinement and Toggle Button UX.
* Improved Default Theme - Toggle Button Component UX.
* Refined Material Design support.

**Animations:**

* Partial rewrite of the Animation System.
* Cleanup of Slide and Pulse animations.
* Moved to using transitionend / WebkitTransitionEnd support where supported.
* Fixes to FadeIn / FadeOut

**Sidepane:**

* Butter smooth Sidepane gesturing, which works for mouse and touch.
 * Fixed issue where it was difficult to grab the Sidepane Edge.
 * Exception being Firefox. Gecko engine just doesn't seem capable yet of smooth CSS3 transformations.

**Other:**

* Event System refinements.
 * Including the deprecation of two-argument support in `syiro.events.Remove()` to drastically simplify codebase and match realistic usecase of the function.
* Dynamic Syiro Main Page component width setting based on Syiro theme and resolution.
* Moved to Typescript 1.5 Beta.
* General bug fixes.

**Known Issues:**

* Sidepane Dragging does not function on Firefox for Android or Sailfish OS. This is a Firefox issue, not a Syiro one.
 * Sidepane Dragging in Windows Phone needs to receive special attention.

#### 1.4.0-rc1 ####

**Released on May 30th, 2015.**

* Fixed Gecko-based browser issue regarding Video Player Component that occurred in `1.3.1`.
* Land Swipe gestures for Sidepane Component.
* Introduce Sidepane Component.

Known Issues:

* May not render well with Material Design. Material Design implementation will be done in 1.4.0-rc2.
* Drag event for Sidepane is not very responsive. This will be resolved in 1.4.0-rc2.
* Sidepane Events do not work with Windows Phone yet.
* Sidepane Edge is difficult to grab and may lead to annoyances on iOS and Sailfish OS.

#### 1.3.1 ####

**Released on May 16th, 2015.**

* Deprecated backwards-compatibility APIs.
* Updated alternativeInit plugin.
* Moved ElementCreator to `utilities` module.
* Rewrote aspects of compiler so sha1sum checking no longer occurs. Instead implemented optional argument to specify exactly what should be compiled (`less` or `typescript`) with default being both. The compiler also now does Material Design CSS building automatically.
* Animations can now be applied to Elements, not just Syiro Components.
* Brand new dynamicTest page!

Known Issues:

* Gecko-based browsers (like Sailfish OS and Firefox) do not correctly render the Video Poster. This is resolved in 1.4-rc1.
#### 1.3.0 ####

**Released on May 8th, 2015.**

* Bug fixes, includes those for older versions of Android and the stock AOSP browser.
 * Touch events will work on older version of AOSP browser.
 * Sailfish should no longer report itself as Linux.
  * MP3 should now properly play for older versions of AOSP browser.
* Implemented Material Design theme.
 * As a result of implementing Material Design, there has been significant improvements to the core Syiro theme as well as the default theme. New Toggle Button Component design as been implemented, major refactoring has occurred.
* In part thanks to us making things more flexible in LESS, the Player scaling is much more reliable, especially in fullscreen mode.

#### 1.3.0-rc2 ####

**Released April 23th, 2015.**

* Audio Player UX improvements. It no longer looks awful. Album art acts as a background for the Audio Player, creating a more pleasant experience. The Audio Player can also be "minified", though we won't be documenting that until 1.3.0.
* Merged Header and Footer Components into Navbar Component. There is no API breakage, we have implemented meta-functions to ensure calls to Header and Footer functions work as expected. Navbar is at `syiro.navbar`.
* As a result of this merge, the `AddLink()` and `RemoveLink()` functions previously only available to the Footer are now available to the entirety of the Navbar Component, including "top" positioned Navbar (prevously Header). We have also landed `RemoveLabel()` meta-function, which will remove the label from a "bottom" positioned Navbar. It is the same as called `SetLabel()` with no label text content.
* Bug fix to `syiro.component.FetchComponentObject()` regarding definition.
* Refactored LESS as a result of Navbar.

#### 1.3.0-rc1 ####

**Released on April 10th, 2015.**

* Improvements to "icon-only" Dropdown rendering.
* Refine Render code.
* Modifications to `syiro.generator.ElementCreator()` to allow HTML content, sanitizing the code to reduce changes of `<script>` injection. Utilize this change to reduce complexity of Component generator code.
* Modifications to Syiro LESS to make it more modular and break it into "themes" (with a default theme) in preparation for broader Syiro "native styling" (like implementing "Material Design" theme).
* Modification of Searchbox Component Generation to re-introduce Searchbox icon, which was dropped when we switched to the new icon font-based system.
* Fixes to Buttongroup Component rendering on mobile

#### 1.2.0 ####
**Released on March 27th, 2015**

* Migrated to Typescript 1.4, making use of union types and type aliases.
* Simplified argument type checking and any performance improvements.
* Tweaked Player code to not render a Player Control in the event we are on iOS (with an iPhone, using Safari). This is due to the fact Safari forces the video to render fullscreen with Safari's controls, therefore rendering our own will just confuse the user.
* Improved Scaling system by enabling fill to be required to abide by ratio setting and strictly opt-in orientationchange scaling of content.
* Changed List Item Component functions to ensure inner Content setting has consistent child Element removal behavior (such as removing image when setting Label and there already being a Control)
* Footer Component `AddLink()` and `RemoveLink()` improvements. You can now add an Element instead of just an `Object<linkPropertiesInterface>`.
* Compiler improvements, it will now output LESS errors in the event there are some.

#### 1.2.0-rc2 ####

**Released on March 13th, 2015.**

* Introduction of Buttongroup Components and a Pulse animation.
* LESS
 * Buttongroup styling
 * Pulse Animation
 * internalColorContainer code (refer to TypeScript section)
 * Disabled text highlighting in Components.
 * Dropped unnecessary font declaration and mix-width / max-width requirements for Lists.
* TypeScript
 * Introduction of Buttongroup component code, enabling the toggling of buttons in a Buttongroup, display which one is the active button.
 * Introduced capability of determining the set Background Color, Primary Color, and Secondary Color defined from syiro.less, compiled to syiro.css, and available to us by utilized getComputedStyle() and temporarily creating a faux internalColorContainer to obtain the colors from the styling.
 * Updated alternativeInit plugin to reflect existing functionality and restore compatibility with browsers that do not support MutationObserver.
 * Applied fixes for rendering Dropdowns and setting the position of Lists.
 * Fixed orientationchange support
 * Re-implemented touch support by introducing operating system checking for devices that fail to support Touch Events API. The OS can be seen with syiro.device.FetchOperatingSystem() as well as using the variable syiro.device.OperatingSystem.
 * On the Player side of things, you can now force show the live UX by adding live-ux property as true. The player time/volume slider color will now abide by the styling from your Syiro spreadsheet file.
 * Reorganized Event system Handler function code to prevent some unnecessary code execution, where the code execution could have been essentially thrown out if ignoreClick was set to true.

#### 1.2.0-rc1 ####

**Released on February 28th, 2015**

* Greatly improved the theming engine of Syiro by enabling Components and inner Component content to contrast the theme colors defined in `core.less`. The Syiro Player Controls now have an independent theming color variable so it is not required to use the primary or secondary colors. This will enable more flexibility in how the Players can look in the future.
* We are now utilizing fontcustom to create a Syiro font pack. This enables us to dynamically change the color of the icons and eliminates the complexity of changing SVG content. Our builds will ship with the font configuration and SVG files in the event it is desired that they be changed.
* There has been improvements made to the Syiro Players to better support live-streaming. Our player will now appropriately change its UI based on whether we are watching live content or non-live content. For live content, the time label will change to a clean Live label and the input slider will only be shown when changing volume. Alongside those UI changes, we now enable you to skip `canPlayType()` checks so you can utilize dash.js and other libraries if necessary, which provide implementations that do not rely on browser engine support to ensure playback of content like MPEG-DASH.

#### 1.1.0 ####

**Released on February 13th, 2015.**

* Began implementation aria accessibility into Components, making it easier for individuals with disabilities to use Syiro Components.
* Minor fixes to known issues in the Audio Player and Video Player Components, such as:
 * Issues on mobile with moving the slider
 * If the player hasn't been started before, changing the slider value won't do anything.
 * Inconsistencies in the time updating.
* Introduced
* Tweaked generator code for Buttons.

#### 1.1.0-rc2 ####
**Released on January 30th, 2015.**

* Syiro now has a new module and APIs for managing data relating to Components.
 * All the code that used to utilize componentData now utilizes the clean syiro.data APIs. As a result, there has been a reduction in code and a plethora of performance improvements.
* The Syiro Player code has also gotten cleaned up and some UX improvements have been done.
* You can now listen in on screen orientation changes
* Logic fixes to scaling have been implemented along with a general simplification of the code.
* List Items are now able to have HTML inside them, making them more flexible in usage.

#### 1.1.0-rc1 ####
**Released on January 17th, 2015**

* Changed `syiro.dropdown.FetchLinkedListComponentObject` to `syiro.component.FetchLinkedListComponentObject` since it used by both the Dropdown Component and Searchbox now. However, you can still call `syiro.dropdown.FetchLinkedListComponentObject`.
* Implemented Intelligent Suggestions in the Searchbox Component, which leverages the List and List Item components to provide interactable suggestions. You can define preseeded suggestions as well provide a function for dynamic suggestions.
* Changes to `syiro.component.FetchComponentObject` to ensure Component Objects of Elements have data stored in `syiro.component.componentData`.
* Fixes to `syiro.Init` to prevent TypeError(s) in Firefox where we might attempt to delete componentData of a component that does not exist (if `syiro.component.Remove` is triggered before MutationObserver).
* Fixes to `syiro.component.Remove` to prevent TypeError(s) in Firefox where we might attempt to delete componentData of a component that has no data.
* Change to the way `syiro.component.Remove` does recursion to ensure it properly works when we pass a NodeList.
* Implemented Component Positioning system in a new `syiro.render` module. You can now position a component in relation to another component with `syiro.render.Position`.
* Implemented `syiro.component.IsComponentObject` function to create a consistent way of checking if a variable is a Syiro Component Object. Started codebase cleanup of any places where Component Object checking occurs.

#### 1.0.6 ####

**Released on January 2nd, 2015.**

* Reworked how syiro.component.Scale works, enabling the ability to provide ratio information or fill information.
 * Component children that need to scale now have their scaling data stored to their specific key/val store in componentData. Modified how we determine if we should scale a Component or not, to ensure the Audio and Video Players do a proper initial scaling.
* Implement device orientation detection. Due to the lack of standardized orientationchange event (most browsers simply lacking it), alongside the vendor prefixed (and simply inaccurate data) of screen.orientation, we are simply doing a window timer every two seconds, updating our new variable syiro.device.orientation with "portrait" or "landscape", which is determined by screen.height to screen.width comparison.
 * Note: This does not seem to update for Sailfish OS, this is an issue with their version of Gecko in their browser it seems.
 * Tweaked syiro.events.Add to have a more accurate and cleaner way of determining a passed Component type, which as a result now allows us to listen to a wider variety of objects, like screen.
* Did major changes to Video Dimension defining. We no longer do on-the-fly ratio calculation, since that is handled by syiro.component.Scale(). Also stripped out posterImageElement CSS setting.
* Updated alternativeInit plugin.

#### 1.0.5 ####
**Released on December 21st, 2014**

* Major changes to Animation system. The LESS code has been drastically simplified, fade in/out animations have been fully implemented and tested. The Typescript code has been tweaked to only create a generate a `setTimeout` timer if a `postAnimationFunction` is called. This eliminates unnecessary allocation of timers. The Typescript code also introduces `FadeIn` and `FadeOut`functions, dynamically changes the timer delay (and therefore the postAnimationFunction call delay) based on how long the animation should be (like 250ms).
* Complete overhaul of the Events system, which was moved outside the `component` module and into its own `events` module. The changes allow for multiple functions to be called and associated with a single listener. This Events system takes advantage of our new detection of touch support and intelligently determines whether to use mouse or touch events, rather than both. We also, as a result, implement a phantom / ghost click prevention that prevents touch events from bubbling to click / mouse events.
- The Events system now supports any Element, the `document`, or the `window`, alongside Syiro Components.
* Major changes to Player(s) code across all player-related modules, such as `syiro.player`.
- To make scaling the players easier as well for general aesthetics, the Player Control's slider design has changed. It now sits "above" the buttons, rather than being squashed between them. As a result, we no longer have to do slider width calculation nor worry about having enough room for the slider when more functionality is added.
- The Video Player is drastically more mobile friendly. The Player Control is no longer always showing for the Video Player. Until the video is played, the Player Control will be shown. On mobile, once you click the video poster, video, or play button, the Player Control will fade away so the user can focus on the content. They can simply tap the Video Player anywhere to bring back the Player Control. For desktop, it will fade in when you mouseover and fade out when your mouse leaves the Video Player.
- You can manually toggle, force show, or force hide the Player Control by calling `syiro.playercontrol.Toggle`.
- All instances of `Share Dialog` has been changed to `Menu Dialog` to make its use case more generic. This does mean that the function `ToggleShareDialog` has been changed to `ToggleMenuDialog`, however to keep in line with our API Support Policy, you can still use the prior function.
* Scaling has been implemented. It is specific to the Audio Player and Video Player Components, is quirky, and is marked for improvement in v1.0.6.
* `syiro.component.Define` functionality has been merged with `syiro.component.FetchComponentObject`. You can now specify the `type` and `selector`, `type` and `Element`, or just an `Element` and will be returned a Component Object. If it is not a Syiro Component, or is and hasn't been defined yet, we will create a Component Object and unique Id for it.
* Implemented `syiro.device.SupportsTouch`, which we check by looking for the validity of `ontouchend` on the `window` or has `maxTouchPoints`.
* Bug fixes and code refactoring thanks to improvements we've made to multiple systems.

#### 1.0.5-rc1 ####
**Released on December 5th, 2014**

* Implemented an Audio Player and Video Player message regarding a lack of codec support (since the browser will simply fail to get the duration of a video if the codec isn't supported).
* Bug fixes regarding not properly handling NaN and Inf. (streaming) values returned from the Audio Player and Video Player's innerContentElement (`audio` or `video`) duration property. Also fixed a UI overflow bug where if the duration was over two hours, the `time` in Audio Player and Video Player components would be too long and force the volume button and menu button to overflow outside the Player.
* Move `syiro.component.Animate()` into a new module, most likely `syiro.animation` and support fade in and fade out.
* Bug fixes noted from "Known Issues" in 1.0.0.
* Implement ```syiro.listitem.SetImage``` so you can set an image for the List Item (takes the place of a Control, but floats to the left and not right).

#### 1.0.0 ####
**Released on November 30th, 2014**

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

#### 1.0.0-rc3 ####
**Released on November 23rd, 2014**

* Audio Player Component (Leveraging HTML5 audio tag and JavaScript controls)
* Video Player Component (Leveraging HTML5 video tag and JavaScript controls)
* A new function, syiro.component.FetchComponentObject, has been added that allows you to get the Component Object of an Element in the DOM. No longer do you have to manually keep track of Component Objects.
* Arguably the most controversial part of RC3 is the deprecation of IE10 and below. As Internet Explorer 10 does not support MutationObserver, we have been using window timers in order to do some more automated things, which led a decrease in performance. With the leveraging of some HTML5 semantic elements as well (that aren't supported in IE10 and below), we have opted to simply remove IE10 support.
 - Note: We may be adding back the window timers through an optional, downloadable, plugin, which is only necessary if you want to provide some *partial* support for IE10 and below users, but that is still to be decided.
* Switched from Google Closure Compiler to UglifyJS2 due to issues with Closure Compiler "simple optimizations" interfering with syiro.player functionality.
* Dropped Component-specific AddListeners functions. syiro.component.AddListeners() detects arguments passed and when only a Component and Handler function are passed, it sets the listeners to a particular set based on the Component type.
* Addition of a "disabled" effect that gives the illusion that a component is disabled by dropping opacity. You can apply this by using the ```data-syiro-component-disabled``` attribute.

#### 1.0.0-rc2 ####
**Released on November 12th, 2014**

* Deprecation of ```syiro.listitem.Set``` and breaking it out into more specific functionality like ```syiro.listitem.SetControl```.
* Change ```syiro.dropdown.InternalListComponentFetcher``` to ```syiro.dropdown.InnerListComponentFetcher```.
* Eliminated linkPropertiesInterface interface and simply applied those properties to the existing Object interface that we have already begun modifying.
* Simplified the variable names in the core LESS file.
* Dropped the parent + child arguments in ```syiro.component.Remove``` and simply accept multiple Component Object arguments, where **each** argument is a Component that should be removed. This means you can remove multiple Components at once by putting them into an array that you pass to the function.
* Stripped out the storage of the type key / val in ```syiro.component.storedComponents``` so now it is literally a key / val store where the key is the Component ```id``` and the value is the temporarily stored ```HTMLElement```. Should make the ```syiro.component.storedComponents``` as light as possible.

#### 1.0.0-rc1 ####
**Released on November 9th, 2014**

* The first public release candidate of version 1.0 of Syiro, featuring core Components like Header, Footer, Buttons, Searchbox, Dropdowns, Lists & List Items, etc. * Syiro Component Generator code with methods to dynamically generate Syiro Components as well as a method of storing Component Elements that are generated but not in DOM yet.
* Functionality to manage Component Listening (event listening on Components) as well as some handy Component-specific Listener functions.
* Essential Device / Browser Information
* Primitive internal animation system
* Styling done in LESS in a modular fashion that is easy to tweak.