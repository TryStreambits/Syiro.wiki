Note: When stating `type: x`, it should be expected that `x` is the value of the `type` key in a [Component Object](https://github.com/StroblIndustries/Syiro/wiki/Understanding-Syiro-Components#component-objects) as well as the Element value of `data-syiro-component` attribute. It is also worth noting that details on generating the Components listed below can be found on the [Managing Components](https://github.com/StroblIndustries/Syiro/wiki/Managing-Components) page.

### Buttons ###

A Button `type: button` is a Syiro Component utilizing `div` to obviously do whatever the heck you want the button to do.

Technically speaking, the Button has three sub-types:

#### Basic Button ####

A Basic Button `data-syiro-component-type: basic` is similar to an actual `button` element in that it does not store any restful information about its status and is typically a single-purpose method of modifying the DOM, changing data, etc.

You can define a Basic Button with text, an icon, and/or an image.

#### Dropdown Button ####

A Dropdown Button `data-syiro-component-type: dropdown` is a Syiro Button that triggers an associated List Component in a specific position specified (during Dropdown Button Creation). It is provided the same functionality as a Basic Button.

#### Toggle Button ####

A Toggle Button `data-syiro-component-type: toggle` is a button you can toggle between false and true states. The Toggle Button is typically used in places like Account Settings for enabling / disabling functionality, enabling / disabling a grid or list view in a Music app, and so forth.

---

Both Basic and Toggle Buttons accept a single-function. The difference is that the Basic Button passes `null` to the function handler while the Toggle Button passes the **new** state to the function handler in the boolean `true` or `false`.

### Buttongroup ###

A Buttongroup `type: buttongroup` is as the name suggestions, an Element that is capable of rendering multiple Button Components and indicating which has "active" functionality. The Buttongroup is anticipated to be used on webpages that want clear separation of information, using the Buttongroup to switch between sections on the page.

### Lists ###

A List `type: list` is a Syiro Component is used to display List Items. A List does not utilize any Syiro theming aside from the bare minimum for positioning, automatic height and width, etc.

#### List Items ####

A List Item `type: list-item` is a Syiro Component used to display:
1. Textual information in addition to an image or a [Button](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#buttons) (`basic` or `dropdown`) as a nested control.
2. Any HTML by providing as an (HTML)Element (*rather than an HTML string*).

In the event that there is no nested Button, a List Item can act as a clickable item using Syiro's [Event System](https://github.com/StroblIndustries/Syiro/wiki/Event-System). In the event that there **is** a nested Button, the ability to add a Component Listener to the List Item is disabled to prevent issues with either Component.

### Navbar ###

A Navbar `type: navbar` is, as the name implies, a navigation bar. Syiro Navbars replace previous `Header` and `Footer` Syiro Components (prior to 1.3.0). They are synonymous with toolbars and can act in the same fashion, you can define a position (top or bottom) for a Navbar, thus acting as either a top toolbar or bottom toolbar (*useful on mobile UXs*).

The Navbar gives you the options of defining a logo, links, Dropdown Buttons, and a Searchbox.

### Players ###

#### Common Functionality ####

Both the Audio Player and Video Player components below allow a menu, which is a List with List Items that you can create and manage to help your users easily share your content alongside other functionality. The Menu isn't a component itself, you simply pass a List Component during the JavaScript generation of the Component, which we get into in the Managing Components document.

#### Third-Party Library Support ####

Both the Audio Player and Video Player allow you to express the ability to enable the utilization of third-party playback libraries. This is particularly useful if you wish to use Syiro Players in conjunction with [Dash.js](https://github.com/Dash-Industry-Forum/dash.js/) as a live-streaming playback solution.

#### Player Control ####

The Player Control `type: player-control` is a Syiro Component that provides media playback buttons, an `input[type="range"]` used as a unified slider for seeking as well as changing volume. The media playback buttons are merely Basic Buttons that are "icon only".

The Player Control Component is used in both the Audio Player and Video Player, allowing for both vast code reuse as well as consistency.

#### Audio Player ####

The Audio Player `type: audio-player` is a Syiro Component used for the obvious playing of audio. It differs from just a plain `audio` HTML5 Element (which it does leverage), in that it has custom controls and allows you to define art as well as audio information like the name of the audio (like a song title) and artist. The Audio Player also makes adding multiple sources easier and is more mobile friendly.

#### Video Player ####

The Video Player `type: video-player` is a Syiro Component used for the obvious playing of videos. It differs from just a plain `video` HTML5 Element (which it does leverage), in that it has custom controls (the same as the Audio Player), makes adding multiple sources easier, and is more mobile friendly.

Notes:

1. On iOS for iPhones, we will not render video player controls nor the typical Video Player functionality due to limitations imposed by Safari. It will render a `video` Element inside our container and you can still use the majority of Syiro Player functions to manipulate the Video Player.
2. On iOS for iPads, we will render the Video Player normally, however not display the volume button since Apple limits Safari's `HTMLMediaElement.volume` property to read-only and requires the use of the hardware button.

### Searchbox ###

A Searchbox `type: searchbox`is a Syiro Component that provides an easily definable (or generated) input mechanism that is recognized as search functionality. The Searchbox Component also supports an "Intelligent Suggestions" capability, offering the capability to provide automatic suggestions, which can be dynamic results or preseeded results.

Feel free to refer to the [Event System](https://github.com/StroblIndustries/Syiro/wiki/Event-System) page on add a Component Listener to track the input value of the Searchbox.

### Sidepane ###

A Sidepane `type: sidepane` is a Syiro Component that acts a means of navigating a List in an experience that is fluid and promotes a unified desktop and mobile experience.

Within a Sidepane, you may have:

- An image (typically a logo)
- Searchbox
- List Component

The Sidepane will automatically utilize an edge-based dragging gesture when on a small-resolution device or browser. On small devices it will also render an interactable content overlay (that closes the Sidepane) and prevents interaction and accidentally releases of touch above page elements.

### Toast ###

A Toast `type: toast` is a Syiro Component that provides a way of informing the user on particular information or actions.

Both of the sub-types of the Toast Component below leverage Buttons to provide either:

- A single option such as a Button used by the end-user to acknowledge a notification.
- A dual-option (two Buttons) to provide the end-user multiple ways of interacting with the Toast. Typically used with No/Yes or Cancel/Ok actions.

#### Normal ####

A Normal Toast `data-syiro-component-type: normal` is an interactable notification that either:

- Slides in from the bottom right of the screen (on "large" resolution displays) and prompts or notifies the user.
- Displays in the same method as the second Toast sub-type (Dialog), being essentially fullscreen and requiring the user to interact with the Toast. Occurs only on small screens, typically small mobile devices.

#### Dialog ####

A Dialog Toast `data-syiro-component-type: dialog` is an interactable notification that:

- Renders in the center of the user's screen at roughly 40% of their resolution (if a large screen).
- Renders nearly fullscreen on the user's screen at roughly 95% of their resolution (if a small screen).

Both of the above scenarios:

- Use a Fade In / Out animation.
- Use a content overlay behind it to prevent user interaction with other elements on the page.