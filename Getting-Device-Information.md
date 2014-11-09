When you initialize Rocket, we get information about the user's device / browser to make getting essential device information simple.

```Note: Assume each variable returns a boolean value unless specified otherwise.```

### Screen Details ###

We provide multiple variables relating to the device's screen, particularly regarding the screen resolution.

- ```rocket.device.IsSubHD```: This is set to true if the device has a resolution of **less** than 720p.
- ```rocket.device.IsHD```: This is set to trueif the device supports 720p content.
- ```rocket.device.IsFullHDOrAbove```: This is set to true if the device has a resolution that is "full HD" (1080p) or higher.

If ```rocket.device.IsHD``` is set to **true**, then ```rocket.device.IsHD``` will also be set as true, since it technically supports 720p. We do not apply the same logic when comparing ```rocket.device.IsHD``` to ```rocket.device.IsSubHD```.

### Feature Support ###

We provide multiple variables relating to if the browser supports a particular set of modern features.

- ```rocket.device.HasCryptography```: This is set to true if the browser supports HTML5 [Cryptography APIs](http://www.w3.org/TR/WebCryptoAPI/) (even if it is just the getRandomNumber functionality).
- ```rocket.device.HasGeoLocation```: This is set to true if the browser supports HTML5 [GeoLocation APIs](http://www.w3.org/TR/geolocation-API/).
- ```rocket.device.HasIndexedDB```: This is set to true if the browser supports [IndexedDB](http://www.w3.org/TR/IndexedDB/).
- ```rocket.device.HasLocalStorage```: This is set to true if the browser supports [LocalStorage](http://www.w3.org/TR/webstorage/#the-localstorage-attribute).

var DoNotTrack: boolean;
var HasCryptography: boolean;
var HasGeolocation: boolean;
var HasIndexedDB: boolean;
var HasLocalStorage: boolean;
var IsOnline: boolean;

### Other Notable Variables ###

- ```rocket.device.DoNotTrack```: If you are serving advertisements or "fingerprinting" the user, we recommend you check if this is set to true or false first.
-  ```rocket.device.IsOnline```: If you want your platform experience to automatically detect if the user is online or offline, make use of this variable. Rocket will automatically change it based on the user's networking status.