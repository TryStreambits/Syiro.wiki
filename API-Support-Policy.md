This document highlights the policy for API support / backwards compatibility for Syiro, clarifying any questions regarding how Syiro will balance the natural evolution of its functionality and stability for developers.

### Browser Support ###

We are committed to supporting a vast range of browsers on a multitude of devices. However, to keep our code "lean and mean", as performant as possible, and leverage modern web technology, that does mean we are more strict with what browsers we support, as we do **not** allow polyfills.

**Currently known supported browsers:**

Browsers | Version | Regularly Tested
---------|--------|------------
AOSP Browser | Android 4.2+ | Yes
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

We recognize that there is a vast segment of end users that are not capable of upgrading to newer browsers or operating systems. We have an officially supported plugin to enable Syiro to work on those devices. This plugin is merely an alternative init system (not a polyfill) as `11` was the first version to support MutationObserver. You can get the plugin [here](https://github.com/StroblIndustries/Syiro/blob/master/src/typescript/plugins/alternativeInit.min.js) that enables most of the Syiro functionality (not all due lack of browser / OS support of certain features). It is also shipping with provided `stable.tar.gz` and `devel.tar.gz` files.

---

Syiro will maintain API backwards compatibility in releases that are:

1. **Not** a major release (*ex: 2.0*)
2. **Does not** fall into a policy of allowing API breakage every 5th minor release.
3. **Not** a release candidate.

**Clarification on #2**:

*Updated to reflect 1.3.1 release*.

APIs landed in 1.3.1 are guaranteed to be supported until roughly 1.8, however 1.8.0-rc2 will remove backwards compatibility.

The purpose behind this support policy is to ensure any unnecessary "fat" is trimmed as well as give developers a greater motivation to modify their code (that uses Syiro) on a more regular basis to make sure it stays in line with improvements and changes made to Syiro.

**Clarification on #3**:

Syiro releases will sometimes undergo multiple release candidates before a release. As release candidates are moving targets and APIs are subject to change between release candidates, we typically do not apply any new backwards compatibility in release candidates EXCEPT for the release candidate prior to final release.