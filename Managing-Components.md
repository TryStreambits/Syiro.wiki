### Definitions ###

**Dynamically Defined Component**: A dynamically defined Component is a Component that is generated using Syiro's generator functionality, which can be called via ```syiro.x.Generate()```.

**Syntactically Defined Component**: A syntactically defined Component is a Component that is manually "generated" by the developer in the form of writing HTML syntax to achieve the same syntax that our generation system would.

### Components and Allowed Sub-Component ###

To help keep Syiro Components clean as well as finely focused on a particular function or use-case, we sometimes restrict what sub-Components we allow inside a parent Component. Below is a table that outlines, per-Component, what is allowed within it.

```
Worth noting that we do not obviously control what you add in with direct syntax
changing, merely what we permit when you dynamically generate a Component.
```

Component | Sub-Components or Content Allowed
---------------- | --------------------------------------------------
Header         | Generic Links - `<a> tags`<br />Logo - `data-syiro-minor-component="logo"`<br />Dropdown - `data-syiro-component="dropdown"`<br />Searchbox - `data-syiro-component="searchbox"`
Footer            | Generic Links - `<a> tags`<br />Disclaimer Information - `label`
Basic Button | Text <br /> Image (*for icon-only button*)
Toggle Button | Button Toggle - `data-syiro-minor-component="buttonToggle"`
Dropdown     | Dropdown "Label" information: An image, text, icon.<br />List - `data-syiro-component="list"`
List                 | List Items - `data-syiro-component="list-item"`
List Item       | Link (Disables "Text" and "Secondary Control")- `<a> tags`<br />Text<br />Basic Button - `data-syiro-component="button"` and `data-syiro-component-type="basic"`<br />Toggle Button - `data-syiro-component="button"` and `data-syiro-component-type="toggle"`<br /> Image (Disables "Secondary Control")
Audio Player | List (Menu Dialog) - `data-syiro-component="list"`
Video Player | List (Menu Dialog) - `data-syiro-component="list"`
Searchbox    | Text (in the form of the `placeholder` attribute)

---

### Defining and Fetching ###

#### Fetching Component Object ####

When you syntactically create a Syiro Component and/or want to leverage Syiro functionality meant for Syiro Components and not typical Elements (*although the instances of such restrictions are twindling quickly*), you'll need to define the Element as a Syiro Component, which will return a Component Object.

There are multiple ways to do this, all using the function `syiro.component.FetchComponentObject`:

**Type + Selector**

Arguments (In Order)| Type
---------------------- | -------
type | string
selector | string

Example: Say I was to create a header syntactically and it looked something like this:

```HTML
<header data-syiro-component="header"></header>
```

In order to get a Component Object, I'd do something like this:

```JS
var headerComponent = syiro.Define("header", 'header');
```

Now, this isn't problematic when you only have one of a particular type of a Component, but you need to be more granular if you have something like multiple Dropdowns on a single page.

```JS
var secondDropdownComponent = syiro.Define("dropdown", 'div[data-syiro-component="header"]:nth-of-type(2)');
```

That will provide a Component Object specific to the **second** Dropdown on the page. You can of course get more granular by stating "hey, look for the third component within the Header" and such, but we really recommend you just dynamically create Syiro Components to help with more complex pages.

**Type + Element**

Arguments (In Order)| Type
---------------------- | -------
type | string
element | Element

In this example, you have an existing Element in the DOM, which you've already assigned to a variable. You specify the "type", like "searchbox" and it will return a Component Object for the Searchbox Component Element.

**Element**

Arguments (In Order)| Type
---------------------- | -------
element | Element

In this example, you have an existing Element in the DOM, like an `img`, that you want a Component Object for (*not particularly useful outside the core Syiro code, but the functionality is available if you need it*). If the Element has a Syiro Component type defined, we will use that as the Component Object type, otherwise we will use the Element's tagName.

#### Fetching Component Elements ####

When you generate a Syiro Component, we store the HTMLElement in syiro.component.componentData with the associated ID and HTMLElement until you decide to fetch it. When you call **syiro.Fetch()** or **syiro.component.Fetch()** with the Component Object as the variable, we will return the HTMLElement and **delete** it from syiro.component.storedComponents.

After fetching the first time and adding it to the DOM, future fetching will get the HTMLElement from the DOM itself.

Example:

``` JS
var searchboxElement = syiro.Fetch(searchboxComponentObject);
```

---

### Creation ###

#### Components ####

##### Header #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#header)

###### Dynamically Defined ######

``` JS
var headerComponentObject = syiro.header.Generate(
    {
        "logo" : "logo.png", /* Header logo */
        "items" : [ /* Items you want to add */
            { /* Link "Object" */
                "type" : "link" /* Define that this is a link */
                "link" : "https://stroblindustries.com", /* The link */
                "content" : "Strobl Industries" /* The content of the link tag */
            },
            exampleDropdownComponent, /* A Component Object of a Dropdown */
            searchboxComponent /* A Component Object of a Searchbox */
        ]
    }
);
```

###### Syntactically Defined ######

``` HTML
<header data-syiro-component="header">
    <img data-syiro-minor-component="logo" src="logo.png" />
    <a href="https://stroblindustries.com">Strobl Industries</a>
    <!-- The Dropdown Component -->
    <!-- The Searchbox Component -->
</header>
```

##### Footer #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#footer)

###### Dynamically Defined ######

``` JS
var footerComponentObject = syiro.footer.Generate(
    {
        "content" : "Disclaimer Stuff", /* Disclaimer Stuff, could be copyright info */
        items : [ /* Items you want to add */
            { /* Link "Object" */
                "type" : "link" /* Define that this is a link */
                "link" : "link", /* The link */
                "content" : "Somewhere" /* The content of the link tag */
            }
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

``` JS
var basicButtonComponentObject = syiro.button.Generate(
    {
        "type" : "basic", /* Basic Button */
        "icon" : "optional_icon", /* Optional Icon For Button */
        "content" : "Button Label" /* Optional Button Content */
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="button" data-syiro-component-type="basic">
    Button Label
</div>
```

##### Toggle Button #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#toggle-button)

###### Dynamically Defined ######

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

##### Dropdown #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdown)

###### Dynamically Defined ######

``` JS
var dropdownComponentObject = syiro.dropdown.Generate(
    {
        "image" : "avatar.png" /* Avatar image */
        "icon" : "optional_icon", /* Optional Icon to replace default Dropdown Icon */
        "content" : "My Name", /* Content of the label aside from the image */
        "list" : listComponentObject /* A Syiro List Component Object */
    }
);
```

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

``` JS
var listComponentObject = syiro.list.Generate(
    items : [ /* List Items */
        listItemComponentOne, listItemComponentTwo,
        { /* We can also add an Object of the same properties of a List Item. This will dynamically create a List Item for us. */
            "label" : "Our Dynamically Creating List Item", /* List Item Label */
            "control" : toggleButtonComponentObject /* Secondary Control */
        }
    ]
);
```

###### Syntactically Defined ######

``` HTML
<div data-syiro-component="list">
    <!-- List Items Go Here -->
</div>
```

##### List Item #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#list-item)

###### Dynamically Defined ######

``` JS
var listItemComponentObject = syiro.listitem.Generate(
    {
        "icon" : "Our Dynamically Creating List Item", /* List Item Label */
        "image" : "src/to/icon.png" /* Image */
    }
);

var listItemComponentObject = syiro.listitem.Generate(
    {
        "label" : "Our Dynamically Creating List Item", /* List Item Label */
        "control" : toggleButtonComponentObject /* Secondary Control */
    }
);
```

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
```

##### Players #####

Note: We only show the dynamically defined Audio Player and Video Player Components due to the end complexity of the syntax.

###### Audio Player ######

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#audio-player)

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

**Dynamically Defined**

``` JS
var videoComponentObject = syiro.videoplayer.Generate(
    {
        "art" : "the video Element equivelant to poster attribute"
        "menu" : ListComponentObject , /* List Component with List Items for Menu Dialog */
        "sources" : [ "our.mp4", "our.ogv", "our.webm", "our.mov" ] /* Multiple Sources */
    }
)
```

##### Searchbox #####

[Component Index Reference](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#searchbox)

###### Dynamically Defined ######

``` JS
var searchboxComponentObject = syiro.searchbox.Generate(
    {
        "icon" : "optional_icon", /* Optional Icon to replace default Searchbox icon */
        "content" : "Search here..." /* Placeholder text as "content" */
    }
);
```

###### Syntactically Defined ######

``` HTML
<input data-syiro-component="searchbox" placeholder="Search here..." />
```

---

### Add, Removing, and Fetching Components ###

#### Adding ####

You can add a Syiro Component to another by using **syiro.Add()** or **syiro.component.Add()** with the first variable being the boolean value of **if you want to append or not** (false will prepend, true will append), second variable being parent Component and the third variable being the child Component.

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
