When you initialize Syiro, we get information about the user's device / browser to make getting essential device information simple.

```Note: Assume each variable returns a boolean value unless specified otherwise.```

### Screen Details ###

We provide multiple variables relating to the device's screen, particularly regarding the screen resolution.

- ```syiro.device.IsSubHD```: This is set to true if the device has a resolution of **less** than 720p.
- ```syiro.device.IsHD```: This is set to trueif the device supports 720p content.
- ```syiro.device.IsFullHDOrAbove```: This is set to true if the device has a resolution that is "full HD" (1080p) or higher.

If ```syiro.device.IsHD``` is set to **true**, then ```syiro.device.IsHD``` will also be set as true, since it technically supports 720p. We do not apply the same logic when comparing ```syiro.device.IsHD``` to ```syiro.device.IsSubHD```.

### Feature Support ###

We provide multiple variables relating to if the browser supports a particular set of modern features.

- ```syiro.device.HasCryptography```: This is set to true if the browser supports HTML5 [Cryptography APIs](http://www.w3.org/TR/WebCryptoAPI/) (even if it is just the getRandomNumber functionality).
- ```syiro.device.HasGeoLocation```: This is set to true if the browser supports HTML5 [GeoLocation APIs](http://www.w3.org/TR/geolocation-API/).
- ```syiro.device.HasIndexedDB```: This is set to true if the browser supports [IndexedDB](http://www.w3.org/TR/IndexedDB/).
- ```syiro.device.HasLocalStorage```: This is set to true if the browser supports [LocalStorage](http://www.w3.org/TR/webstorage/#the-localstorage-attribute).

var DoNotTrack: boolean;
var HasCryptography: boolean;
var HasGeolocation: boolean;
var HasIndexedDB: boolean;
var HasLocalStorage: boolean;
var IsOnline: boolean;

### Other Notable Variables ###

- ```syiro.device.DoNotTrack```: If you are serving advertisements or "fingerprinting" the user, we recommend you check if this is set to true or false first.
-  ```syiro.device.IsOnline```: If you want your platform experience to automatically detect if the user is online or offline, make use of this variable. Syiro will automatically change it based on the user's networking status.
