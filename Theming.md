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
@syiroToastBackground : #f4f4f4;
@syiroPlayerControlColor : @syiroSecondaryColor;
```

In the majority of instances, we will automatically contrast the text or icon color, such as on a Button Component, to ensure readability.

#### Fonts ####

We use the [Fira Sans font](https://www.google.com/fonts/specimen/Fira+Sans), with the fallback to [Droid Sans](https://www.google.com/fonts/specimen/Droid+Sans) for the Default and Material Design theme. For the iOS theme we use the San Fransisco Display font.

In the case of non-iOS theme,the necessary font file is [freely distributable](http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=OFL) and therefore packaged with Syiro, it should never have to fallback to Droid Sans.

If you wish to change the font, you may do so in `core.less`.

You also need to change our selector section in core.less that sets the font across multiple Components:

#### Compiling ####

When you change the content of the Syiro LESS files, you need to run the compiler, which can be found in the `bin` folder of our [CodeUtils](https://github.com/StroblIndustries/CodeUtils) repository. You'll need to be running a Linux-based system with the following installed via [NPM](https://www.npmjs.com) (preferrably [globally](https://docs.npmjs.com/getting-started/installing-npm-packages-globally)): `less`, `less-plugin-clean-css` , and `less-plugin-glob`.

``` Bash
$ build/compiler less
```

---

### Material Design ###

We make available a Material Design theme so Syiro feels more at home on Android. We release a `syiro-materialdesign.css` file, which is already available in the downloadable builds of Syiro. You only need the `syiro-materialdesign.css` file in order to make your app feel at home on Android.

---

### iOS Theme ###

We make available an iOS theme so Syiro feels more at home on iOS. We release a `syiro-ios.css` file, which is already available in the downloadable builds of Syiro. You only need the `syiro-ios.css` file in order to make your app feel at home on iOS.

---

### Dynamic Theming ###

You can dynamically apply, remove, and modify styling of Syiro Components as well as any arbitrary Element via our JavaScript function, `syiro.CSS()`. The `syiro.CSS()` function accepts the following arguments and applies it to the HTML "style" attribute:

Argument (In Order)| Type
--------------|-------
component | `Object` or `*Element`
property | `string`
value | `string` or `false`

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
