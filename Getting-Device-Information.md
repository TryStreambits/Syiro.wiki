When you initialize Syiro, we get information about the user's device / browser to make getting essential device information simple.

```Note: Assume each variable returns a boolean value unless specified otherwise.```

### Device Details ###

- ```syiro.device.OperatingSystem```: This variable is set to the device's operating system based on the browser's userAgent. As the userAgent can be spoofed, this should be treated with only a certain level of reliability. Below are the operating systems we will report (for *unknown* we report "Other"):
 - Android
 - iOS
 - Linux
 - OS X
 - Sailfish
 - Ubuntu Touch
 - Windows Phone
 - Windows

### Screen Details ###

We provide multiple variables relating to the device's screen.

**Screen Resolution:**

- ```syiro.device.IsSubHD```: This is set to true if the device has a resolution of **less** than 720p.
- ```syiro.device.IsHD```: This is set to trueif the device supports 720p content.
- ```syiro.device.IsFullHDOrAbove```: This is set to true if the device has a resolution that is "full HD" (1080p) or higher.

If ```syiro.device.IsHD``` is set to **true**, then ```syiro.device.IsHD``` will also be set as true, since it technically supports 720p. We do not apply the same logic when comparing ```syiro.device.IsHD``` to ```syiro.device.IsSubHD```.

**Orientation:**

 - `screen.device.Orientation`: This is set to "portrait" or "landscape" based on the orientation of the device. We get this information via one of two way:
  - If the device supports Screen Orientation API, we will utilize it and orientation changing events to get the
orientation of the device. If the device does not support Screen Orientation API, we get the information by comparing the screen.width and screen.height.
  - Known Issue: Fails to update properly for Sailfish OS's Browser. This is a [reported issue](https://together.jolla.com/question/74701/browser-does-not-change-screen-data-on-device-orientation-change/).
- `screen.device.OrientationObject` : This variable is defined as Object in which we are listening to orientation change events. If the device supports Screen Orientation API, this will be `screen`. If the device does not support Screen Orientation API, this Object will be `window`.

### Feature Support ###

We provide multiple variables relating to if the browser supports a particular set of modern features.

- ```syiro.device.HasCryptography```: This is set to true if the browser supports HTML5 [Cryptography APIs](http://www.w3.org/TR/WebCryptoAPI/) (even if it is just the getRandomNumber functionality).
- ```syiro.device.HasGeoLocation```: This is set to true if the browser supports HTML5 [GeoLocation APIs](http://www.w3.org/TR/geolocation-API/).
- ```syiro.device.HasIndexedDB```: This is set to true if the browser supports [IndexedDB](http://www.w3.org/TR/IndexedDB/).
- ```syiro.device.HasLocalStorage```: This is set to true if the browser supports [LocalStorage](http://www.w3.org/TR/webstorage/#the-localstorage-attribute).
- ```syiro.device.SupportsTouch```: This is set to true if the device supports touch. We will purposefully report `false` if the `userAgent` contains `Firefox` since their Touch support is incomplete. Also if the device operating system is `Sailfish` we will set it to `false`,

### Other Notable Variables ###

- ```syiro.device.DoNotTrack```: If you are serving advertisements or "fingerprinting" the user, we recommend you check if this is set to true or false first.
-  ```syiro.device.IsOnline```: If you want your platform experience to automatically detect if the user is online or offline, make use of this variable. Syiro will automatically change it based on the user's networking status.
