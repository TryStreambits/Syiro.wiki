Unlike other web frameworks, Syiro isn't about creating and enforcing a design principle. Syiro is about enabling the ability to create a smooth experience using a granular set of UI components while providing the tools to create an experience unique to any platform.

Syiro does this in two critical ways:

1. Making it easy to change core design choices throughout our LESS code to reflect the experience you want your platform to provide.

2. Provide a mechanism to dynamically change the style of an individual component via JavaScript.

### LESS Is More ###

We are going to be merely skirting the surface of what you're able to do with [LESS](http://lesscss.org) but it is worth understanding that you can easily change any Component design with simple knowledge of CSS.

#### Colors ####

Colors make all the difference during theming. What good is a web framework if every use of it across the web makes everything look the same? With Syiro, colors are easily changeable in the core.less file, which we provide a segment of below.

``` LESS
@syiroBackground: #fafafa;
@syiroPrimaryColor: #0099ff;
@syiroSecondaryColor: #333333;
@syiroPlayerControlColor : @syiroSecondaryColor;
```

#### Fonts ####

We use the [Fira Sans font](https://www.google.com/fonts/specimen/Fira+Sans), with the fallback to [Droid Sans](https://www.google.com/fonts/specimen/Droid+Sans). However, as the necessary font file is [freely distributable](http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL) and therefore packaged with Syiro, it should never have to fallback to Droid Sans or other fonts.

If you don't like Fira or simply want to change it to something else to fit your platform experience, change the following sections in core.less:

``` LESS
// #region Required Fonts

@font-face {
	font-family: 'Fira Sans';
	font-style: normal;
	font-weight: 400;
	src: local('Fira Sans'), local('fira'), local('Fira'), url(fonts/fira.woff) format('woff');
}

// #endregion
```

You also need to change our selector section in core.less that sets the font across multiple Components:

``` LESS
// #region Multi-component font utilization

&, &[data-syiro-component] > input {
	font-family: 'Fira Sans', 'Droid Sans', 'Segoe UI', Calibri, sans-serif !important;
	font-smoothing: antialiased; // Ensure font-smoothing
	-moz-osx-font-smoothing: grayscale;
	-webkit-font-smoothing: antialiased;
	text-rendering: optimizeLegibility;
}

// #endregion
```

#### Compiling ####

When you change the content of the Syiro LESS files, you need to run the compiler, which can be found in the `bin` folder of our [CodeUtils](https://github.com/StroblIndustries/CodeUtils) repository. You'll need to be running a Linux-based system with the following installed via [NPM](https://www.npmjs.com) (preferrably [globally](https://docs.npmjs.com/getting-started/installing-npm-packages-globally)): `less`, `less-plugin-clean-css` , and `less-plugin-glob`. 

``` Bash
$ build/compiler less
```

---

### Material Design ###

We have been working on ensuring Syiro feels at home on any platform. As a result of work done to make it feel at home on Android, we have released a `syiro-materialdesign.css` file, which is already available in the downloadable builds of Syiro. You only need the `syiro-materialdesign.css` file in order to make your app feel at home on Android.

---

### Dynamic Theming ###

You can dynamically apply, remove, and modify styling of Syiro Components as well as any arbitrary Element via our JavaScript function, ```syiro.CSS()```. The ```syiro.CSS()``` function accepts the following arguments and applies it to the HTML "style" attribute:

Argument (In Order)| Type
--------------|-------
Component | Element or Object
property | string
value | string or Boolean FALSE

Example #1:
``` JS
syiro.CSS(searchboxComponentObject, "color", "red"); // Sets color to red
syiro.CSS(document.querySelector("input:first-of-type"), "color", "red"); // Finds the first Element (input) and sets the color to red
```

Example #2:
``` JS
syiro.CSS(searchboxComponentObject, "color", "white"); // Changes color to white
syiro.CSS(searchboxComponentObject, "background-color", "green"); // Changes background-color to green while maintaining the font-color you just set before.
```

Example #3:
``` JS
// Removes the color styling from the Component.
syiro.CSS(searchboxComponentObject, "color", false);
```
