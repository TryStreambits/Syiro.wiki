### Initialization ###

You will need to call `syiro.Init()` before interacting with Components or using the APIs of said Components.

`syiro.Init()` will do some initial variable definition, call `syiro.device.Init()`, set up a MutationObserver for DOM watching or call the `alternativeInit.min.js` plugin in the event MutationObserver is not supported.

### Definitions ###

**Dynamically Defined Component**: A dynamically defined Component is a Component that is generated using Syiro's generator functionality, which can be called via ```syiro.x.Generate()```.

**Syntactically Defined Component**: A syntactically defined Component is a Component that is manually "generated" by the developer in the form of writing HTML syntax to achieve a relatively similar syntax that our generation system would.

---

### Defining and Fetching ###

#### Fetching Component Object ####

When you syntactically create a Syiro Component and/or want to leverage Syiro functionality meant for Syiro Components and not typical Elements (*although the instances of such restrictions are twindling quickly*), you'll need to define the Element as a Syiro Component, which will return a Component Object.

There are multiple ways to do this, all using the function `syiro.component.FetchComponentObject`:

Arguments (In Order)| Type
---------------------- | -------
type | `string` (Optional)
element | `Element`
selector | `string` (*Only applies if element is not defined*)

Example: We synatically create a Header and it looks something like this:

```HTML
<header data-syiro-component="header"></header>
```

In order to get a Component Object, you'd do something like this:

```JS
var headerComponent = syiro.FetchComponentObject("header", 'header');
```

Now, this isn't problematic when you only have one of a particular type of a Component, but you need to be more granular if you have something like multiple Dropdowns on a single page.

```JS
var secondDropdownComponent = syiro.FetchComponentObject("dropdown", 'div[data-syiro-component="header"]:nth-of-type(2)');
```

That will provide a Component Object specific to the **second** Dropdown on the page. You can of course get more granular by stating "hey, look for the third component within the Header" and such, but we really recommend you just dynamically create Syiro Components to help with more complex pages.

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

In this example, you have an existing Searchbox Component Element in the DOM (that has already been defined in the past) and you're needing the Component Object of that Element (*not particularly useful outside the core Syiro code, but the functionality is available if you need it*).


Note: Regarding returned Component Object "type": If the Element has a Syiro Component type defined, we will use that as the Component Object type, otherwise we will use the Element's tagName.

#### Fetching Component Elements ####

When you generate a Syiro Component, we store the HTMLElement in `syiro.data.storage` with the associated ID and HTMLElement until you decide to fetch it. When you call **syiro.Fetch()** or **syiro.component.Fetch()** with the Component Object as the variable, we will return the HTMLElement.

After fetching the first time and adding it to the DOM, we will remove the stored HTMLElement from `syiro.data.storage` and future fetching will get the HTMLElement from the DOM itself.

Example:

``` JS
var searchboxElement = syiro.Fetch(searchboxComponentObject);
```

---

### Creation ###

#### Components ####

```
interface linkPropertiesInterface typeof Object {
    link : string;
    title : string;
}
```

##### Header #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#header)

###### Dynamically Defined ######

Options | Type
--------- | --------
logo | `string`
items | `Array<Object>`

``` JS
var headerComponentObject = syiro.header.Generate(
    {
        "logo" : "logo.png"
        "items" : [
            Object<linkPropertiesInterface>,
            dropdownComponentObject,
            searchboxComponentObject
        ]
    }
);
```

###### Syntactically Defined ######

``` HTML
<header data-syiro-component="header">
    <img data-syiro-minor-component="logo" src="logo.png" />
    <a href="https://stroblindustries.com" title="Strobl Industries">Strobl Industries</a>
    <!-- The Dropdown Component -->
    <!-- The Searchbox Component -->
</header>
```

##### Footer #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#footer)

###### Dynamically Defined ######

Options | Type
--------- | --------
content | `string`
items | `Array` (Object or Element)

``` JS
var footerComponentObject = syiro.footer.Generate(
    {
        "content" : "Copyright or Disclaimer Stuff",
        "items" : [
            Object<linkPropertiesInterface>,
            linkElement
        ]
    }
);
```

###### Syntactically Defined ######

``` HTML
<footer data-syiro-component="footer">
    <label>Disclaimer Stuff</label>
    <a href="link">Somewhere</a>
</footer>
```

##### Basic Button #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#basic-button)

###### Dynamically Defined ######

Options | Type
------ | ------
type | `string``(should be "basic")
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

``` JS
var basicButtonComponentObject = syiro.button.Generate(
    {
        "type" : "basic",
        "icon" : "message.png"
    }
);
```

In the first example, we are generating a Button with a label. In the second example, we are creating an icon-only Basic Button by passing an icon but no "content".

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="button" data-syiro-component-type="basic">
    Button Label
</div>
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
        "type" : "toggle" /* Toggle Button */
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
    "items" : [ pregeneratedButtonComponentObject, { "content" : "Button", "type" : "basic"}]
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

##### Dropdown #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdown)

###### Dynamically Defined ######

Options | Type
------ | -------
image | `string`
icon | `string` (defaults to `dropdown.png`)
content | `string`
list | `Object`

``` JS
var dropdownComponentObject = syiro.dropdown.Generate(
    {
        "image" : "avatar.png"
        "content" : "My Name",
        "list" : listComponentObject
    }
);
```

``` JS
var dropdownComponentObject = syiro.dropdown.Generate(
    {
        "icon" : "menu.png",
        "list" : listComponentObject
    }
);
```

In the first example, we are creating a Dropdown Component with an avatar image and "My Name", treating this as a sort of user menu. In the second example, we are creating an icon-only Dropdown Component, where we are only defining the icon.

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="dropdown" style="background-image url(icon.png)">
    <img src="avatar.png" />
    <label>My Name</label>
</div>
<!-- List is elsewhere in the DOM and simply linked -->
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

##### Players #####

Note: We only show the dynamically defined Audio Player and Video Player Components due to the end complexity of the syntax.

###### Audio Player ######

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#audio-player)

Option | Type
----- | -----
art | `string` (cover art)
title | `string` (Song Name)
artist | `string`
album | `string`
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
        "album" : "audio album",
        "menu" : ListComponentObject , /* List Component with List Items for Menu Dialog */
        "sources" : [ "our.mp3", "our.ogg" ] /* Multiple Sources */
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
        "art" : "poster.png"
        "menu" : OurMenuListComponentObject ,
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
icon | `string`
content | `string`


``` JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "icon" : "optional_icon", /* Optional Icon to replace default Searchbox icon */
        "content" : "Search here..." /* Placeholder text as "content" */
    }
);
```

**Intelligent Suggestions**

The Syiro Searchbox offers the ability to provide realtime results to the user based on the Searchbox input value.

These results can be based on pre-seeded results or dynamically fetched results (like getting search suggestions from a web server).

Options (Passed during Generation)| Type
-------|-------
suggestions | `boolean`
preseed | `Array<string>`
handler | `function`
list-item-handler | `function`

``` JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "icon" : "optional_icon", /* Optional Icon to replace default Search icon */
        "content" : "Search here...", /* Placeholder text as "content" */
        "suggestions" : true, /* Set to true to enable Intelligent Suggestions */
        "preseed" : ["hello", "world"], /* Preseeded Intelligent Suggestions Strings */
        "list-item-handler" : function(){} /* Function that is provided to the List Item content when clicked by the user after being shown during the Intelligent Suggestions result */
    }
);
```

```JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "icon" : "optional_icon", /* Optional Icon to replace default Search icon */
        "content" : "Search here...", /* Placeholder text as "content" */
        "suggestions" : true, /* Set to true to enable Intelligent Suggestions */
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
<input data-syiro-component="searchbox" placeholder="Search here..." />
```

---

### Add, Removing, and Fetching Components ###

#### Adding ####

You can add a Syiro Component or an Element to a Syiro Component by using **syiro.Add()** or **syiro.component.Add()** with the first variable being the boolean value of **if you want to append or not** (false will prepend, true will append), second variable being a Syiro Component and the third variable being another Component or Element.

Example:

``` JS
/* Append the Searchbox to the Header */
syiro.Add(true, headerComponentObject, searchboxComponentObject);
```

#### Removing ####

You can remove a Syiro Component from the DOM by calling **syiro.Remove()** or **syiro.component.Remove()**.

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
