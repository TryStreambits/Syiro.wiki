### Initialization ###

You will need to call `syiro.Init()` before interacting with Components or using the APIs of said Components.

`syiro.Init()` will do some initial variable definition, call `syiro.device.Detect()`, set up a MutationObserver for DOM watching or if MutationObserver is not supported, uses a window timer to occasionally recheck for new Components in the DOM.

### Definitions ###

**Dynamically Defined Component**: A dynamically defined Component is a Component that is generated using Syiro's generator functionality, which can be called via ```syiro.x.Generate()```.

**Syntactically Defined Component**: A syntactically defined Component is a Component that is manually "generated" by the developer in the form of writing HTML syntax to achieve a relatively similar syntax that our generation system would.

---

### Defining and Fetching ###

#### Fetching Component Object ####

When you syntactically create a Syiro Component and/or want to leverage Syiro functionality meant for Syiro Components and not typical Elements (*although the instances of such restrictions are dwindling quickly*), you'll need to define the Element as a Syiro Component, which will return a Component Object.

There are multiple ways to do this, all using the function `syiro.FetchComponentObject`, which essentially points to `syiro.component.FetchComponentObject`:

Arguments (In Order)| Type
---------------------- | -------
type | `string` (Optional)
element | `Element`
selector | `string` (*Only applies if element is not defined*)

Example: We syntactically create a Navbar and it looks something like this:

```HTML
<div data-syiro-component="navbar"></div>
```

In order to get a Component Object, you'd do something like this:

```JS
var navbarComponentObject = syiro.FetchComponentObject("navbar", 'div[data-syiro-component="navbar"]');
```

Now, this isn't problematic when you only have one of a particular type of a Component, but you need to be more granular if you have something like multiple Dropdown Buttons on a single page.

```JS
var secondDropdownButtonComponent = syiro.FetchComponentObject("button", 'div[data-syiro-component="button"][data-syiro-component-type="dropdown"]:nth-of-type(2)');
```

That will provide a Component Object specific to the **second** Dropdown Button on the page. You can of course get more granular by stating "hey, look for the third component within the Navbar" and such, but we really recommend you just dynamically create Syiro Components to help with more complex pages.

```JS
var searchboxComponent = syiro.FetchComponentObject("searchbox", searchboxElementInDOM);
```

In this example, you have an existing Element in the DOM. You specify the "type", like "searchbox" and it will return a Component Object for the Searchbox Component Element.

**Element**

Arguments (In Order)| Type
---------------------- | -------
element | `Element`

```JS
var searchboxComponent = syiro.FetchComponentObject(searchboxElementInDOM);
```

In this example, you have an existing Searchbox Component Element in the DOM (that has already been defined in the past) and you're needing the Component Object of that Element.

Note: Regarding returned Component Object "type": If the Element has a Syiro Component type defined, we will use that as the Component Object type, otherwise we will use the Element's tagName.

#### Fetching Component Elements ####

When you generate a Syiro Component, we store the HTMLElement in `syiro.data.storage` with the associated Component ID and HTMLElement until you decide to fetch it. When you call **syiro.Fetch()** or **syiro.component.Fetch()** with the Component Object as the variable, we will return the HTMLElement.

Once the Component enters the DOM, the HTMLElement will be removed from `syiro.data.storage`.

Example:

``` JS
var searchboxElement = syiro.Fetch(searchboxComponentObject);
```

---

### Creation ###

#### Components ####

##### Basic Button #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#basic-button)

###### Dynamically Defined ######

Options | Type
------ | ------
type | `string` (should be "basic")
image |` string`
icon |` string`
content | `string`

``` JS
var basicButtonComponentObject = syiro.button.Generate(
    {
        "type" : "basic",
        "content" : "Button Label"
    }
);
```
###### Syntactically Defined ######

``` HTML
<div data-syiro-component="button" data-syiro-component-type="basic">
    Button Label
</div>
```

##### Dropdown Button ####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdown-button)

**Note:** Aside from the below table of options, the `Dropdown` type Button Component has the same options available compared to the `Basic` Button.

Options | Type
------ | ------
type | `string` (should be "dropdown")
list | `Object`
items | `Array<Object>`

``` JS
var dropdownButtonComponentObject = syiro.button.Generate(
    {
		"type" : "dropdown",
        "image" : "avatar.png"
        "content" : "My Name",
        "list" : listComponentObject
    }
);
```

**Note:** You are not required to provide a List, you may provide "items" instead. We recommend these items be List Item Component Objects, but they can be the properties that we pass to List generation to generate List Items on-the-fly.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="button" data-syiro-component-type="dropdown">
    <img src="avatar.png" />
    <label>My Name</label>
</div>
<!-- List is elsewhere in the DOM and simply linked -->
```

##### Toggle Button #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#toggle-button)

###### Dynamically Defined ######

Options | Type
------ | ------
type | `string` (should be "toggle")
default | `boolean` (defaults to false state)

``` JS
var toggleButtonComponentObject = syiro.button.Generate(
    {
        "type" : "toggle"
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="button" data-syiro-component-type="toggle">
    <div data-syiro-minor-component="buttonToggle"></div>
</div>
```

##### Buttongroup #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#buttongroup)

###### Dynamically Defined ######

Options | Type
----- | -----
items | `Array<Object>`
active | `number` (defaults to null)

``` JS
var buttonGroupComponentObject = syiro.buttongroup.Generate(
    "items" : [ buttonComponentObject, { "content" : "Button", "type" : "basic"}]
    "active" : 2
);
```

In the example above, we generate a Buttongroup that contains a pre-generated Button Component as well as an Object containing properties so we may generate a second Button Component. We then set the default active item to the second item, which will be indicated on the Buttongroup.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="buttongroup">
    <div data-syiro-component="button" data-syiro-component-type="basic">Option 1</div>
    <div data-syiro-component="button" data-syiro-component-type="basic">Option 2</div>
</div>
```

##### List #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#list)

###### Dynamically Defined ######

Options | Type
------ | ------
items | `Array<Object>`

``` JS
var listComponentObject = syiro.list.Generate(
    items : [
        listItemComponentOne, listItemComponentTwo,
        {
            "label" : "Dynamically Creating List Item",
            "control" : toggleButtonComponentObject
        }
    ]
);
```

In the example above, we are defining two existing List Item Components while dynamically generating a third by providing the same properties we would to a List Item. We will recognize that the Object passed is **not** a List Item Component Object and dynamically generating the List Item, adding it to the List immediately.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="list">
    <!-- List Items Go Here -->
</div>
```

##### List Item #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#list-item)

###### Dynamically Defined ######

Options | Type
------ | -------
control | `Object` (*Needs to be a Basic Button or Toggle Button Component*)
image | `string`
label | `string`
html | Must be something that inherits or **is** an `Element`

``` JS
var listItemComponentObject = syiro.listitem.Generate(
    {
        "label" : "List Item",
        "image" : "src/to/icon.png"
    }
);
```

``` JS
var listItemComponentObject = syiro.listitem.Generate(
    {
        "control" : toggleButtonComponentObject,
        "label" : "List Item"
    }
);
```

``` JS
var listItemComponentObject = syiro.listitem.Generate(
    {
        "html" : htmlElement
    }
);
```

In the first example, we are creating a List Item Component with an image and label.

In the second example, we are creating a List Item Component with a Toggle Button Component "control" and label.

In the third example, we are adding arbitrary html by passing an HTMLElement. We will not apply **any** List Item inner content styling when an (HTML)Element is passed.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="list-item">
    You can treat this like a Link.
</div>
<div data-syiro-component="list-item">
    Launch Syiro
    <!-- Basic Button -->
</div>
<div data-syiro-component="list-item">
    <img src="src/path/grid.png" />
    Grid Mode
</div>
<div data-syiro-component="list-item">
    <b>Look, any HTML!</b>
</div>
```

##### Navbar #####

[Component Index Reference](https.//github.com/StroblIndustries/Syiro/wiki/Component-Index#navbar)

**General Options**

Option | Type
----- | -----
items | `Array<Object>`
position | `string` ("top" or "bottom")
fixed | `boolean` (default is `false`)

1. `items` provided must either be `Syiro Component Objects` (specifically `Dropdowns` or `Searchbox`) or a `linkPropertiesInterface`.
2. `position` defines whether this Navbar is at the top or bottom of the page.`position` matters only when you use the `fixed` boolean.
3. `fixed` boolean will set the CSS `position` to `fixed` and depending on the `position`, it will either float at the top or bottom of page.

```
interface linkPropertiesInterface typeof Object {
    link : string;
    title : string;
}
```

``` JS
var navbarComponentObject = syiro.navbar.Generate(
    {
        "fixed" : true,
        "position" : "bottom",
        "items" : [ Object<linkPropertiesInterface>, Object<linkPropertiesInterface> ]
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="navbar" data-syiro-component-type="bottom" data-syiro-position="fixed">
    <a href="http://stroblindustries.com" title="Strobl Industries">Strobl Industries</a>
    <a href="http://syiro.com" title="Syiro">Syiro</a>
</div>
```

**If "Top" Navbar**

Option | Type
----- | -----
logo | `string`

If the `position` is set to `top`, you will be able to provide Syiro Component Objects in the `items` array (specifically `Button` and `Searchbox` Components) and those will render accordingly. You will also be able to provide a URL (as a `string`) with the `logo` key and it will be rendered at the beginning (left edge) of the Navbar.

##### Players #####

Note: We only show the dynamically defined Audio Player and Video Player Components due to the end complexity of the syntax.

###### Audio Player ######

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#audio-player)

Option | Type
----- | -----
art | `string` (cover art)
title | `string` (Song Name)
artist | `string`
menu | `Object` (List Component Object)
sources | `Array<String>` or `string`
UsingExternalLibrary | `boolean` (defaults to false)

**Dynamically Defined**

``` JS
var audioComponentObject = syiro.audioplayer.Generate(
    {
        "art" : "art.png",
        "title" : "audio name",
        "artist" : "audio artist",
        "menu" : ListComponentObject ,
        "sources" : [ "our.mp3", "our.ogg" ]
    }
)
```

###### Video Player ######

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#video-player)

Option | Type
----- | -----
art | `string` (video poster)
menu | `Object` (List Component Object)
sources | `Array<String>` or `string`
ForceLiveUX | `boolean` (defaults to false)
UsingExternalLibrary | `boolean` (defaults to false)

**Dynamically Defined**

``` JS
var videoComponentObject = syiro.videoplayer.Generate(
    {
        "art" : "poster.png",
        "menu" : OurMenuListComponentObject,
        "sources" : [ "our.mp4", "our.ogv", "our.webm", "our.mov" ]
    }
)
```

**Scaling the Video Player**

Alongside the options provided above, we provide additional options for setting the Video Player dimensions as well as scaling it.

Option | Type
------ | -----
height | `number`
width | `number`
ratio | `Array<number>`
fill | `Array<number>`

1. If height and width are defined, we will set the Video Player to not change its dimensions compared to its parent element, nor during orientation change.
2. If ratio is defined alongside the height/width properties, we will ensure that during scaling, the Video Player maintains the ratios you set.
3. If fill is defined, it will fill the entire height and width of its parent element.

Note: Both ratio and fill are an `Array` length of 2, where the first item in the index is `vertical` and the second is `horizontal`. Example below:

```
Ratio: [1, 1.77]
```

In the above example, we set the vertical ratio to `1`, meaning the vertical height will go unchanged. We set the horizontal ratio to `1.77`, meaning for every `n` number of pixels, defined in the vertical ratio, we will equate that to `1.77` horizontal pixels. In the example above, that means for every `1` vertical pixel, we are using `1.77` horizontal pixels.

##### Searchbox #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#searchbox)

###### Dynamically Defined ######

Options | Type
------- | -------
content | `string`


``` JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "content" : "Search here..."
    }
);
```

**Intelligent Suggestions**

The Syiro Searchbox offers the ability to provide realtime results to the user based on the Searchbox input value.

These results can be based on pre-seeded results or dynamically fetched results (like getting search suggestions from a web server).

Options (Passed during Generation)| Type
-------|-------
suggestions | `boolean` (Enable Intelligent Suggetions)
preseed | `Array<string>` (Preseeded Responses)
handler | `function` (Only required if pre-seeded results are not provided, must return `Array<string>`)
list-item-handler | `function`

``` JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "content" : "Search here...",
        "suggestions" : true,
        "preseed" : ["hello", "world"], /* Preseeded Intelligent Suggestions Strings */
        "list-item-handler" : function(){} /* Function that is provided to the List Item content when clicked by the user after being shown during the Intelligent Suggestions result */
    }
);
```

```JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "content" : "Search here...",
        "suggestions" : true,
        "handler" : function(){}, /* If you want to dynamically generate results, set the handler key and we will pass the Searchbox input */
        "list-item-handler" : function(){} /* Function that is provided to the List Item content when clicked by the user after being shown during the Intelligent Suggestions result */
    }
);
```

In both examples, we set `suggestions` to `true` to declare that we want Intelligent Suggestions to be enabled. We also set the list-item-handler, which will be the handler for `syiro.events.eventStrings["up"]` events, where the function will be provided the List Item Component.

In the first example, we provide some preseeded suggestions as an `Array<string>`. When we input text into the Searchbox Component, we will search for any array item that contains the inputted text.

In the second example, we provide a function as the `handler` key / val. This function will be called with the Searchbox Component's current value so we may get suggestions (returned as an `Array<String>`) so we can propagate List Items in the linked List and then show the suggestions.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="searchbox">
        <input  placeholder="Search here..." />
</div>
```

---

##### Sidepane #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#sidepane)

Option | Type
----- | -----
items | Array<Object,Element>

The SIdepane accepts one key/val in the generation properties `Object`, and that is the `items` key/val. The `items` value is an Array that can consist of:

- A logo (`img` or `picture` Element)
- Searchbox Component Object
- List Component Object

``` JS
var sidepaneComponentObject = syiro.sidepane.Generate(
	{
		"items" : [ imgElement, searchboxComponentObject, listComponentObject ]
	}
);
```

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="sidepane">
	<img src="path/to/logo.extension" />
	<!-- Searchbox Element Syntax -->
	<!-- List Element Syntax -->
</div>
```

##### Toast #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#toast)

Option | Type
----- | -----
type | `string`
title | `string`
message | `string`
buttons | `Array<toastButton>`

###### Toast Button Interface ######

```
interface toastButton {
	action : string,
	content ?: string,
	function ?: Function
}
```

The `toastButton`interface  is used to define the properties of the Button that'll be added to the Toast. There are two different types of `actions`, "deny" and "affirm".

The "deny" action is signified in a red text (if also accompanied with a second button for "affirm") and the default `content`value is "No". The content can be anything (applies for "affirm" action as well) such as "Stop".

The "affirm" is signified in the `@syiroPrimaryColor` and the default `content`value is "Yes".

You can have a one or two Buttons. If you have only one Button, it is styled the same as an "affirm" action Button. Each Button will close the Toast, along with calling the `function` provided (if any).

If no Buttons are provided, we will automatically generate one.

###### Normal Toast ######

A Normal Toast (`type` : `normal`) will render in the bottom right of the end user's screen on "large" screens (`>= 1024px`). If a Normal Toast is generated and used on a "small" screen, then it will render in the top middle of the screen.

A Normal Toast will use a slide-from-right / slide-out-to-right animation on "large" screens and the same Fade In / Out animations as Dialogs on "small" screens.

###### Dialog Toast ######

A Dialog Toast (`type` : `dialog`)  will render in the center of the end user's screen. On "large" screens it will use 60% of the height of the screen and 40% of the width of the screen. On a "small" screen it will use 90% of the height of the screen and 80% of the width of the screen.

Unlike a Normal toast, when a Dialog Toast is shown, a content overlay is shown behind the Dialog Toast to prevent user-interaction with the rest of the page.

**Note:** If no `title` is provided when the `type` is `dialog`, then it will automatically be changed to a `normal` Toast.

### Add, Removing, and Fetching Components ###

#### Adding ####

You can add a Syiro Component or an Element to a Syiro Component by using **syiro.Add()** or **syiro.component.Add()**.

Options | Type
------- | -------
prependOrAppend | `string`
parentComponent | `Object`
child | `Element` or `Object`

Example:

``` JS
/* Append the Searchbox to the Navbar */
syiro.Add("true, navbarComponentObject, searchboxComponentObject);
```

**Note:** Prior to `v1.4`, `prependOrAppend` accepted a boolean `true` for appending and `false` for prepending. This change is backwards compatible, you may still use boolean values if you already were using it. They will be removed around `v1.8`.

#### Removing ####

You can remove a Syiro Component from the DOM by calling **syiro.Remove()** or **syiro.component.Remove()**.

Options | Type
------- | -------
removes | `Object`, `*Element`, `Array<Object|*Element>`

Example:

``` JS
/* Remove a single Component from the DOM or storedComponents */
syiro.Remove(searchboxComponentObject);

/* Remove multiple components with a single call */
syiro.Remove([ toggleButtonComponentObject, searchboxComponentObject ]);

/* Remove a single Element from the DOM */
syiro.Remove(exampleElement);

/* Remove multiple Elements from the DOM (you can also pass a NodeList) */
syiro.Remove([exampleElement, exampleTwoElement, exampleThreeElement]);

```