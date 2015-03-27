Note: When stating `type: x`, it should be expected that `x` is the value of the `type` key in a [Component Object](https://github.com/StroblIndustries/Syiro/wiki/Understanding-Syiro-Components#component-objects) as well as the Element value of `data-syiro-component` attribute. It is also worth noting that details on generating the Components listed below can be found on the [Managing Components](https://github.com/StroblIndustries/Syiro/wiki/Managing-Components) page.

### Header ###

A Header `type: header` is a Syiro Component that utilizes the HTML5 `header` tag to display branding information (a.k.a logo), links, [Dropdowns](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdowns), and a [Searchbox](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#searchbox).

The Header dynamically scales based on the resolution of the display. Resolutions of 1280 in width and below (typically accompanied by 1024 and below) use a shorter Header (60px compared to 80px) to maximize screen real estate for actual Content. All Components within the Header dynamically scale as well.

#### Header Logo ####

A Header Logo is a minor Component `data-syiro-minor-component: logo` that utilizes the obvious `img` tag to display a logo on the left side of the Header. The Header Logo scales to be approximately 20px less than the Header height and a non-strict width.

### Footer ###

A Footer `type: footer` is a Syiro Component that utilizes the HTML5 `footer` tag to display "disclaimer information" (like copyright information) as well as links (to information such as a Privacy Policy).

The Footer also dynamically scales based on the resolution of the display in the exact same fashion as the Header.

### Buttons ###

A Button `type: button` is a Syiro Component utilizing `div` to obviously do whatever the heck you want the button to do.

Technically speaking, the Button has two sub-types:

#### Basic Button ####

A Basic Button `data-syiro-component-type: basic` is similar to an actual `button` element in that it does not store any restful information about its status and is typically a single-purpose method of modifying the DOM, changing data, etc.

You can define a Basic Button with text, an icon, or both.

#### Toggle Button ####

A Toggle Button `data-syiro-component-type: toggle` is a button you can toggle between false and true states, which is stored in the `data-syiro-component-status` attribute. The Toggle Button is typically used in places like Account Settings for enabling / disabling functionality, enabling / disabling a grid or list view in a Music app, and so forth.

---

Both Basic and Toggle Buttons accept a single-function. The difference is that the Basic Button passes `null` to the function handler while the Toggle Button passes the **new** state to the function handler in the boolean `true` or `false`.

### Buttongroup ###

A Buttongroup `type: buttongroup` is as the name suggestions, an Element that is capable of rendering multiple Button Components and indicating which has "active" functionality. The Buttongroup is anticipated to be used on webpages that want clear separation of information, using the Buttongroup to switch between sections on the page.

### Dropdowns ###

A Dropdown `type: dropdown` is a Syiro Component that provides additional functionality or brings forth information that may be pertinent to the user. Here are some examples below:

1. Nested links within a particular section of the [Header](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#header). This is particularly useful if you are wanting to provide quick links to product information while encompassing it in a section defining for that product.
2.  A User Menu showing the user's avatar and name. When they click the Dropdown, they get access to quick settings like toggles, links, etc.
3. A mobile app needs a Dropdown for condensed functionality. You can have the Dropdown be "icon only", save room and create a predictable user experience.

Note: Dropdowns are not intended to replace `select` & `option`, though we get into how you **could** treat it as such on the [Event System](https://github.com/StroblIndustries/Syiro/wiki/Event-System) page.

#### Misc. Information About Dropdowns ####

The associated content with Dropdowns actually reuse our [List](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#lists) component and List Items.

---

You can view details on syntactically or dynamically defined Dropdowns by clicking [here](https://github.com/StroblIndustries/Syiro/wiki/Managing-Syiro-Components#dropdown).

### Lists ###

A List `type: list` is a Syiro Component is used to display List Items. A List does not utilize any Syiro theming aside from the bare minimum for positioning, automatic height and width, etc.

#### List Items ####

A List Item `type: list-item` is a Syiro Component used to display:
1. Textual information in addition to an image or a [Button](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#buttons) as a nested control.
2. Any HTML by providing as an (HTML)Element (*rather than an HTML string*).

In the event that there is no nested Button, a List Item can act as a clickable item using Syiro's [Event System](https://github.com/StroblIndustries/Syiro/wiki/Event-System). In the event that there **is** a nested Button, the ability to add a Component Listener to the List Item is disabled to prevent issues with either Component.

### Players ###

#### Common Functionality ####

Both the Audio Player and Video Player components below allow a menu, which is a List with List Items that you can create and manage to help your users easily share your content alongside other functionality. The Menu isn't a component itself, you simply pass a List Component during the JavaScript generation of the Component, which we get into in the Managing Components document.

#### Third-Party Library Support ####

Both the Audio Player and Video Player allow you to express the ability to enable the utilization of third-party playback libraries. This is particularly useful if you wish to use Syiro Players in conjunction with Dash.js as a live-streaming playback solution.

#### Player Control ####

The Player Control `type: player-control` is a Syiro Component that provides media playback buttons, an `input[type="range"]` used as a unified slider for seeking as well as changing volume. The media playback buttons are merely Basic Buttons that are "icon only".

The Player Control Component is used in both the Audio Player and Video Player, allowing for both vast code reuse as well as consistency.

#### Audio Player ####

The Audio Player `type: audio-player` is a Syiro Component used for the obvious playing of audio. It differs from just a plain ```audio``` HTML5 Element (which is does leverage), in that it has custom controls and allows you to define cover art as well as audio information like the name of the audio (like a song title), artist, and album information. The Audio Player also makes adding multiple sources easier and is more mobile friendly.

#### Video Player ####

The Video Player `type: video-player` is a Syiro Component used for the obvious playing of videos. It differs from just a plain ```video``` HTML5 Element (which it does leverage), in that it has custom controls (the same as the Audio Player), makes adding multiple sources easier, and is more mobile friendly.

Notes:

1. On iOS for iPhones, we will not render video player controls nor the typical Video Player functionality due to limitations imposed by Safari. It will render a `video` Element inside our container, you can still use the majority of Syiro Player functions to manipulate the Video Player.
2. On iOS for iPads, we will render the Video Player normally, however not display the volume button since Apple limits Safari's `HTMLMediaElement.volume` property to read-only and requires the use of the hardware button.

### Searchbox ###

A Searchbox `type: searchbox`is a Syiro Component  that provides an easily definable (or generated) input mechanism that is recognized as search functionality. The Searchbox Component also supports an "Intelligent Suggestions" capability, offering the capability to provide automatic suggestions, which can be dynamic results or preseeded results.

Feel free to refer to the [Event System](https://github.com/StroblIndustries/Syiro/wiki/Event-System) page on add a Component Listener to track the input value of the Searchbox.
