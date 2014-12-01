### Definitions ###

**Dynamically Defined Component**: A dynamically defined Component is a Component that is generated using Rocket's generator functionality, which can be called via ```rocket.x.Generate()```.

**Syntactically Defined Component**: A syntactically defined Component is a Component that is manually "generated" by the developer in the form of writing HTML syntax to achieve the same syntax that our generation system would.

### Components and Allowed Sub-Component ###

To help keep Rocket Components clean as well as finely focused on a particular function or use-case, we sometimes restrict what sub-Components we allow inside a parent Component. Below is a table that outlines, per-Component, what is allowed within it.

```
Worth noting that we do not obviously control what you add in with direct syntax
changing, merely what we permit when you dynamically generate a Component.
```

Component | Sub-Components or Content Allowed
---------------- | --------------------------------------------------
Header         | Generic Links - `<a> tags`<br />Logo - `data-rocket-minor-component="logo"`<br />Dropdown - `data-rocket-component="dropdown"`<br />Searchbox - `data-rocket-component="searchbox"`
Footer            | Generic Links - `<a> tags`<br />Disclaimer Information - `label`
Basic Button | Text
Toggle Button | Button Toggle - `data-rocket-minor-component="buttonToggle"`
Dropdown     | Dropdown "Label" information: An image, text, icon.<br />List - `data-rocket-component="list"`
List                 | List Items - `data-rocket-component="list-item"`
List Item       | Link (Disables "Text" and "Secondary Control")- `<a> tags`<br />Text<br />Basic Button - `data-rocket-component="button"` and `data-rocket-component-type="basic"`<br />Toggle Button - `data-rocket-component="button"` and `data-rocket-component-type="toggle"`
Audio Player | List (Share Dialog) - `data-rocket-component="list"`
Video Player | List (Share Dialog) - `data-rocket-component="list"`
Searchbox    | Text (in the form of the `placeholder` attribute)

---

### Defining ###

When you syntactically create a Rocket Component, in order to leverage Rocket functionality you need to create a Rocket Component Object for it. This is done be leveraging the ```rocket.Define()``` function, where you define the following:

Arguments (In Order)| Type
---------------------- | -------
type | string
selector | string

Example: Say I was to create a header syntactically and it looked something like this:

```HTML
<header data-rocket-component="header"></header>
```

In order to get a Component Object, I'd do something like this:

```JS
var headerComponent = rocket.Define("header", 'header');
```

Now, this isn't problematic when you only have one of a particular type of a Component, but you need to be more granular if you have something like multiple Dropdowns on a single page.

```JS
var secondDropdownComponent = rocket.Define("dropdown", 'div[data-rocket-component="header"]:nth-of-type(2)');
```

That will provide me a Component Object specific to the **second** Dropdown on the page. You can of course get more granular by stating "hey, look for the third component within the Header" and such, but we really recommend you just dynamically create Rocket Components to help with more complex pages.

### Creation ###

#### Components ####

##### Header #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#header)

###### Dynamically Defined ######

``` JS
var headerComponentObject = rocket.header.Generate(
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
<header data-rocket-component="header">
    <img data-rocket-minor-component="logo" src="logo.png" />
    <a href="https://stroblindustries.com">Strobl Industries</a>
    <!-- The Dropdown Component -->
    <!-- The Searchbox Component -->
</header>
```

##### Footer #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#footer)

###### Dynamically Defined ######

``` JS
var footerComponentObject = rocket.footer.Generate(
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
<footer data-rocket-component="footer">
    <label>Disclaimer Stuff</label>
    <a href="link">Somewhere</a>
</footer>
```

##### Basic Button #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#basic-button)

###### Dynamically Defined ######

``` JS
var basicButtonComponentObject = rocket.button.Generate(
    {
        "type" : "basic", /* Basic Button */
        "icon" : "optional_icon", /* Optional Icon For Button */
        "content" : "Button Label" /* Optional Button Content */
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-rocket-component="button" data-rocket-component-type="basic">
    Button Label
</div>
```

##### Toggle Button #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#toggle-button)

###### Dynamically Defined ######

``` JS
var toggleButtonComponentObject = rocket.button.Generate(
    {
        "type" : "toggle" /* Toggle Button */
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-rocket-component="button" data-rocket-component-type="toggle">
    <div data-rocket-minor-component="buttonToggle"></div>
</div>
```

##### Dropdown #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#dropdown)

###### Dynamically Defined ######

``` JS
var dropdownComponentObject = rocket.dropdown.Generate(
    {
        "image" : "avatar.png" /* Avatar image */
        "icon" : "optional_icon", /* Optional Icon to replace default Dropdown Icon */
        "content" : "My Name", /* Content of the label aside from the image */
        "list" : listComponentObject /* A Rocket List Component Object */
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-rocket-component="dropdown" style="background-image url(icon.png)">
    <img src="avatar.png" />
    <label>My Name</label>
</div>
<!-- List is elsewhere in the DOM and simply linked -->
```

##### List #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#list)

###### Dynamically Defined ######

``` JS
var listComponentObject = rocket.list.Generate(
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
<div data-rocket-component="list">
    <!-- List Items Go Here -->
</div>
```

##### List Item #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#list-item)

###### Dynamically Defined ######

``` JS
var listItemComponentObject = rocket.listitem.Generate(
    {
        "icon" : "Our Dynamically Creating List Item", /* List Item Label */
        "image" : "src/to/icon.png" /* Image */
    }
);

var listItemComponentObject = rocket.listitem.Generate(
    {
        "label" : "Our Dynamically Creating List Item", /* List Item Label */
        "control" : toggleButtonComponentObject /* Secondary Control */
    }
);
```

###### Syntactically Defined ######

``` HTML
<div data-rocket-component="list-item">
    You can treat this like a Link.
</div>
<div data-rocket-component="list-item">
    Launch Rocket
    <!-- Basic Button -->
</div>
<div data-rocket-component="list-item">
    <img src="src/path/grid.png" />
    Grid Mode
</div>
```

##### Players #####

Note: We only show the dynamically defined Audio Player and Video Player Components due to the end complexity of the syntax.

###### Audio Player ######

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#audio-player)

**Dynamically Defined**

``` JS
var audioComponentObject = rocket.audioplayer.Generate(
    {
        "art" : "art.png",
        "title" : "audio name",
        "artist" : "audio artist",
        "album" : "audio album",
        "share" : ListComponentObject , /* List Component with List Items for Share Dialog */
        "sources" : [ "our.mp3", "our.ogg" ] /* Multiple Sources */
    }
)
```

###### Video Player ######

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#video-player)

**Dynamically Defined**

``` JS
var videoComponentObject = rocket.videoplayer.Generate(
    {
        "art" : "the video Element equivelant to poster attribute"
        "share" : ListComponentObject , /* List Component with List Items for Share Dialog */
        "sources" : [ "our.mp4", "our.ogv", "our.webm", "our.mov" ] /* Multiple Sources */
    }
)
```

##### Searchbox #####

[Component Index Reference](https://github.com/StroblIndustries/Rocket/wiki/Component-Index#searchbox)

###### Dynamically Defined ######

``` JS
var searchboxComponentObject = rocket.searchbox.Generate(
    {
        "icon" : "optional_icon", /* Optional Icon to replace default Searchbox icon */
        "content" : "Search here..." /* Placeholder text as "content" */
    }
);
```

###### Syntactically Defined ######

``` HTML
<input data-rocket-component="searchbox" placeholder="Search here..." />
```

---

### Add, Removing, and Fetching Components ###

#### Fetching ####

##### Component Elements #####

When you generate a Rocket Component, we store the HTMLElement in rocket.component.storedComponents with the associated ID and HTMLElement until you decide to fetch it. When you call **rocket.Fetch()** or **rocket.component.Fetch()** with the Component Object as the variable, we will return the HTMLElement and **delete** it from rocket.component.storedComponents.

After fetching the first time and adding it to the DOM, future fetching will get the HTMLElement from the DOM itself.

Example:

``` JS
var searchboxElement = rocket.Fetch(searchboxComponentObject);
```

##### Component Objects #####

In the event you manage to lose track of the Component Object throughout your JavaScript code, you can easily get the Component Object back by calling **rocket.FetchComponentObject()** or **rocket.component.FetchComponentObject()**.

Example:

``` JS
var componentObject = rocket.FetchComponentObject(componentElement);
```

#### Adding ####

You can add a Rocket Component to another by using **rocket.Add()** or **rocket.component.Add()** with the first variable being the boolean value of **if you want to append or not** (false will prepend, true will append), second variable being parent Component and the third variable being the child Component.

Example:

``` JS
/* Append the Searchbox to the Header */
rocket.Add(true, headerComponentObject, searchboxComponentObject);
```

#### Removing ####

You can remove a Rocket Component from the DOM by calling **rocket.Remove()** or **rocket.component.Remove()**.

Example:

``` JS
/* Remove a single Component from the DOM or storedComponents */
rocket.Remove(searchboxComponentObject);

/* Remove multiple components with a single call */
rocket.Remove([ toggleButtonComponentObject, searchboxComponentObject ]);
```
