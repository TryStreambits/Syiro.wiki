This document highlights the policy for API support / backwards compatibility for Rocket, clarifying any questions regarding how Rocket will balance the natural evolution of its functionality and stability for developers.

### Browser Support ###

We are committed to supporting a vast range of browsers on a multitude of devices. However, to keep our code "lean and mean", as performant as possible, and leverage modern web technology, that does mean we are more strict with what browsers we support, as we do **not** allow polyfills.

**Currently known supported browsers:**

Browsers | Version | Regularly Tested
---------|--------|------------
AOSP Browser | Android 4.4+ | Yes
Chrome (Including Android) | 30+ | Yes
Firefox | 30+ | Yes
GNOME Web | Web in Gnome 3.14+ | Yes
Internet Explorer (Including Windows Phone)| 11+ | No
Opera | 20+ | Yes
Safari (Including iOS) | 5.1+ | No
Sailfish OS Browser | Sailfish 1.0+ | Yes

**Note regarding Internet Explorer:**

We recognize that there is a vast segment of end users that are not capable of upgrading to a newer version of Internet Explorer (`11 or greater`), such as those using Windows Phone. We have an officially supported plugin to enable Rocket to work on those devices. This plugin is merely an alternative init system (not a polyfill) as `11` was the first version to support MutationObserver. You can get the plugin [here](https://github.com/StroblIndustries/Rocket/blob/master/src/typescript/plugins/alternativeInit.min.js).

### Pre-1.0 Policy ###

Even though we are nearing a 1.0 release, we want to note that there is no support policy for release candidates of 1.0.

### Post-1.0 Release ###

Rocket will maintain API backwards compatibility in releases that are:

1. **Not** a major release (*ex: 2.0*)
2. **Does not** fall into a policy of allowing API breakage every 5th minor release.
3. **Not** a release candidate.

**Clarification on #2**:

1.1 to 1.4 will maintain backwards compatibility, however 1.5 will be open to removing backwards compatibility, which will occur in the final release candidate prior to the final release of that 5th minor release.

If Rocket was to have 8 minor releases between 1.0 and 2.0, that would mean API backwards compatibility may drop on 1.5, as well as following the policy of dropping for a major release.

The purpose behind this support policy is to ensure any unnecessary "fat" is trimmed as well as give developers a greater motivation to modify their code (that uses Rocket) on a more regular basis to make sure it stays in line with improvements and changes made to Rocket.

**Clarification on #3**:

Rocket releases will sometimes undergo multiple release candidates before a minor or major release. As release candidates are moving targets and APIs are subject to change between release candidates, we do not apply any new backwards compatibility in release candidates EXCEPT for the release candidate prior to final release.

Example:
If a Rocket release was to have 4 release candidates, that means we will not apply any new backwards compatibility in release candidates 1 to 3. The 4th release candidate however will have any necessary new backwards compatibility added, since the last RC is meant for stability of Rocket and its functionality before final release.