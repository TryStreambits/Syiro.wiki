Unlike other web frameworks, Rocket isn't about creating and enforcing a design principle. Rocket is about enabling the ability to create a smooth experience using a granular set of UI components while providing the tools to create an experience unique to any platform.

Rocket does this in two critical ways:
1. Making it easy to change core design choices throughout our LESS code to reflect the experience you want your platform to provide.
2. Provide a mechanism to dynamically change the style of an individual component via JavaScript.

### LESS Is More ###

We are going to be merely skirting the surface of what you're able to do with [LESS](http://lesscss.org) but it is worth understanding that you can easily change any Component design with simple knowledge of CSS.

#### Colors ####

Colors make all the difference during theming. What good is a web framework if every use of it across the web makes everything look the same? With Rocket, colors are easily changeable in the [core.less]() file, which we provide a segment of below.

``` LESS
@rocketWhite: #fafafa;
@rocketGrey: #f6f6f6;
@rocketPrimaryColor: #0099ff;
@rocketSecondaryColor: #333333;
@rocketBorderColor: #cccccc;
```

```@rocketWhite``` can be found in:
 - button.less
 - header.less
 - players.less

```@rocketGrey``` can be found in:
- dropdown.less
- footer.less
- header.less
- list.less
- players.less

```@rocketPrimaryColor``` is your primary color and is the cyan in the default theme. It can be found in:
- button.less
- dropdown.less
- list.less
- players.less

```@rocketSecondaryColor``` is the secondary color, typically found as the font coloring. It can be found in:
- button.less
- dropdown.less
- footer.less
- players.less
- searchbox.less

```@rocketBorderColor``` is the border color, usually used for the Searchbox, division between the Dropdown Label and Dropdown's Internal List, etc. It can be found in:
- button.less
- header.less
- list.less
- searchbox.less

#### Fonts ####

We use the [Source Sans Pro font](https://www.google.com/fonts/specimen/Source+Sans+Pro), with the fallback to [Droid Sans](https://www.google.com/fonts/specimen/Droid+Sans). However, as the Source Sans Pro font file is [freely distributable](http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL) (and therefore packaged with Rocket), it should never have to fallback to Droid Sans or other fonts.

If you don't like Source Sans Pro or simply want to change it to something else to fit your platform experience, change the following sections in core.less:

``` LESS
// #region Required Fonts

@font-face {
    font-family: 'Source Sans Pro';
    font-style: normal;
    font-weight: 400;
    src: local('Source Sans Pro'), local('SourceSansPro-Regular'), local('SourceSansPro'), url(fonts/ssp.woff) format('woff');
}

// #endregion
```

You also need to change our selector section in core.less that sets the font across multiple Components:

``` LESS
// #region Multi-component font utilization

*[data-rocket-component]{
    font-family: 'Source Sans Pro', 'Droid Sans', 'Segoe UI', Calibri, sans-serif !important;
}

// #endregion
```

#### Compiling ####

When you change the content of the Rocket LESS files, you need to run the LESS' compiler, like the following command, in order to create a new ```rocket.css```:

``` Bash
lessc --no-js --no-color --no-ie-compat --clean-css src/less/rocket.less build/rocket.css
```

---

### Dynamic Theming ###

You can dynamically apply, remove, and modify styling of Rocket Components as well as any arbitrary Element via our JavaScript function, ```rocket.CSS()```. The ```rocket.CSS()``` function accepts the following arguments and applies it to the HTML "style" attribute:

Argument (In Order)| Type
--------------|-------
Component | Element or Object
property | string
value | string or Boolean FALSE

Example #1:
``` JS
/* . . . */
rocket.CSS(searchboxComponentObject, "color", "red"); // Sets color to red
rocket.CSS(document.querySelector("input:first-of-type"), "color", "red"); // Finds the first Element (input) and sets the color to red
```

Example #2:
``` JS
/* . . . */
rocket.CSS(searchboxComponentObject, "color", "white"); // Changes color to white
rocket.CSS(searchboxComponentObject, "background-color", "green"); // Changes background-color to green while maintaining the font-color you just set before.
```

Example #3:
``` JS
/* . . . */
// Removes the color styling from the Component.
rocket.CSS(searchboxComponentObject, "color", false);
```
