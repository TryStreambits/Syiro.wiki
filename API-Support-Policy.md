This document highlights the policy for API support / backwards compatibility for Syiro, clarifying any questions regarding how Syiro will balance the natural evolution of its functionality and stability for developers.

### Browser Support ###

We are committed to supporting a vast range of browsers on a multitude of devices. However, to keep our code "lean and mean", as performant as possible, and leverage modern web technology, that does mean we are more strict with what browsers we support, as we do **not** allow polyfills. We do however support using other existing technology to compensate for the lack of more modern web technology (best example being that we use `MutationObserver` however fall back to recursively checking `syiro.data.storage` on a window timer for Components that land in DOM.

**Currently known supported browsers:**

Browsers | Version | Regularly Tested
---------|--------|------------
AOSP Browser | Android 4.4+ | Yes
Chrome (Including Android) | 30+ | Yes
Firefox | 30+ | Yes
GNOME Web | Web in Gnome 3.14+ | No
Internet Explorer (Including Windows Phone)| 11+ | No
Opera | 20+ | No
Safari (on iOS) | 8.0+ | Yes
Safari (on OS X) | 5.1+ | No
Sailfish OS Browser | Sailfish 1.0+ | Yes
Vivaldi | 1.0.138.4 | No

**Note regarding IE 10 and below, Android <4.4 / KitKat, etc:**

We recognize that there is a vast segment of end users that are not capable of upgrading to newer browsers or operating systems. Our init system does support browsers that do not support `MutationObserver`, such as IE `<11`, so the majority of functionality and initialization of Components *should* work. Please note that we will not be introducing polyfills for other missing and/or non-working functionality for these browsers and any bug against those versions will be considered invalid.

---

Syiro will maintain API backwards compatibility in releases that are:

1. **Not** a major release (*ex: 2.0*)
2. **Does not** fall into a policy of allowing API breakage every 5th minor release.
3. **Not** a release candidate.

Functionality Landed In | Open to Deprecation In
------------ | ------------
1.3.01 | ~1.7
1.3.1 | ~1.8
1.4 | ~1.9

The purpose behind this support policy is to ensure any unnecessary "fat" is trimmed as well as give developers a greater motivation to modify their code (that uses Syiro) on a more regular basis to make sure it stays in line with improvements and changes made to Syiro.