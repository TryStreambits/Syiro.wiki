### What is a Syiro Component? ###

A Syiro Component is a UI element that is directly functional or facilitates functionality via nested Components. Syiro Components leverage HTML5 capabilities and attributes rather than creating "custom elements" like [other frameworks do](https://www.polymer-project.org/platform/custom-elements.html), allowing for broader compatibility with mobile and desktop web browsers and compliance with the W3C.

### How do I define a Syiro Component? ###

A Syiro Component can be defined both statically as well as being generated dynamically. Statically defined Components simply utilize HTML tags and data-* attributes. An example can be found below:

``` HTML
<header data-syiro-component="header">
    <img data-syiro-minor-component="logo" src="yourCompanyLogo.png" />
    <input data-syiro-component="searchbox" />
</header>
```

Above, we showcase how to easily define a Syiro header Component, an inner logo, as well as
a Searchbox Component, which is simply an input tag with the `data-syiro-component` set to `searchbox`.

As you may notice, `data-syiro-component` is the standard way of defining a Component and
most inner Components of less significance (like the logo) are defined as `data-syiro-minor-component`.

#### Pros / Cons of statically defining Components ####

##### Pros #####

1. Allows for building the core components of the page during upon transit instead of when the browser executes the JavaScript.
2. Ability to define other attributes not relating to Syiro for Components, like setting an `id`(*though really unnecessary*) or immediate styling changes that you haven't done via LESS or the [syiro.CSS()](https://github.com/StroblIndustries/Syiro/wiki/Theming-Syiro#dynamic-theming) function.

##### Cons #####

1. You still need to use [syiro.Define()](https://github.com/StroblIndustries/Syiro/wiki/Managing-Syiro-Components#defining) on syntactically defined Components such as [Dropdowns](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdowns), [Buttons](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#buttons), sometimes [List Items](), and [Searchbox](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#searchbox). Worth noting that upon syiro.Define(), [Dropdowns](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#dropdowns) will automatically "drop down".

#### Pros / Cons of dynamically defining Components ####

##### Pros #####

1. Allows for a reduced amount of Components to be syntactically defining, which can result in a faster page load.
2. You can create Components on-the-fly in a way that is easy, fast, and prevents syntax errors in Components. Dynamically created Components are especially useful for any page that requires the creation of additional elements (like a [List Item](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#list-items) for a [List](https://github.com/StroblIndustries/Syiro/wiki/Component-Index#lists)) and maintain a guaranteed structure to a page.

##### Cons #####

1. More Javascript? Honestly we couldn't think of any cons.

#### Summary ####

To summarize, it really is up to you to decide when to use syntactically defined Components and when to use dynamically defined Components. It isn't an all-or-nothing situation, we highly encourage you to use a mix of both. For instance, creating the essential structure of a page with syntactically defined Components then dynamically create Components when you need to parse and display data.

### Component Objects ###

Component Objects are literal Javascript [Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) that carry with it information regarding a Component, such as it's ID (which we use as the identifier when fetching the Component from syiro.components.storedComponents) and its "type".

Component Objects are returned when [creating a Component](https://github.com/StroblIndustries/Syiro/wiki/Managing-Syiro-Components#creation) as well as [defining](https://github.com/StroblIndustries/Syiro/wiki/Managing-Syiro-Components#defining) a syntactically defined Component and is necessary is the majority of Syiro functions.

Structure:
``` JSON
{
    "id" : "header1",
    "type" : "header"
}
```
