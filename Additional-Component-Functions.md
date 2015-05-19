### Component (Module) ###

```syiro.component.FetchLinkedListComponentObject``` - You can easily fetch the Component Object of the List Component that is "linked" to a Dropdown or Searchbox by using this function.

---

Below are functions that are specific to a particular type of Component that makes tweaking that particular Component easier.

### Button ###

```syiro.button.SetIcon``` - This function allows you to set the icon of a **Basic** Button.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string`

```syiro.button.SetLabel``` - This function allows you to set the label of a **Basic** Button.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string`

### Buttongroup ###

`syiro.buttongroup.Toggle` - This will set the Button Component provided as the "active" Button inside a Buttongroup Component.

Note: Obviously provide a Button Component Object, not a Buttongroup Component Object.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`

### Dropdown ###

`syiro.dropdown.SetIcon` - This function allows you to set or remove the icon of the Dropdown.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string`

`syiro.dropdown.SetImage` - This function allows you to set the image of the Dropdown. If "content" is set to `false` then it will remove the image.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string` or `boolean - false`

`syiro.dropdown.SetText` - This function allows you to set or remove the text of the Dropdown. If "content" is set to `false` then it will remove the text.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string` or `boolean - false`

**Add / Remove List Items**

```syiro.dropdown.AddItem``` - This function allows you to add a List Item Component to the Dropdown's inner List Component. This is no different than calling ```syiro.component.FetchLinkedListComponentObject``` then ```syiro.component.Add```.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

```syiro.dropdown.RemoveItem``` - This function allows you to remove a List Item Component from the Dropdown's inner List Component. This is no different than calling `syiro.component.Remove` with the List Item Component Object..

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

```syiro.dropdown.Toggle``` - This function allows you to toggle showing / hiding the linked List Component of the Dropdown.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

### List ###

```syiro.list.AddItem``` - This function allows you to add a List Item Component to a List. This is no different than calling ```syiro.component.Add```.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

```syiro.list.RemoveItem``` - This function allows you to remove a List Item Component from a List. This is no different than calling `syiro.component.Remove` with the List Item Component Object.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

### List Item ###

```syiro.listitem.SetControl``` - This function allows you to set the secondary control of a List Item. Worth noting that the secondary control must be a Button or a Toggle Button Component. Upon adding the secondary Component, any existing Listeners on the List Item Component will be removed.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
control | `Object`

```syiro.listitem.SetControl``` - This function allows you to set the image of a List Item. Upon adding the image, any existing inner Controls will be removed and you'll need to add an event listener to the List Item.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string`

```syiro.listitem.SetLabel``` This function allows you to set the List Item label.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
content | `string`

### Navbar ###

**Add / Remove Label**

Note: Only applies to a Navbar that was generated (or synactically defined) with `position` set to `bottom`.

```syiro.footer.SetLabel``` - This function allows you to set the "disclaimer content" of a Navbar. If the disclaimer content `label` does not already exist, it will be created automatically.

Arguments (In Order)| Type
--------------- | ------
Component | Object
text | string

```syiro.footer.RemoveLabel``` - This function allows you to remove the "disclaimer content" of a Navbar. This is the same as calling `syiro.navbar.SetLabel` with the `text` set to an empty string.

Arguments (In Order)| Type
--------------- | ------
Component | Object

**Add / Remove Link**

```
interface linkPropertiesInterface typeof Object {
    link : string;
    title : string;
}
```

```syiro.navbar.AddLink``` - This function allows you to add a link to a Navbar.

Arguments (In Order)| Type
----------------| ------
prepend | `boolean`
Component |` Object`
linkProperties | `linkPropertiesInterface`


```syiro.navbar.RemoveLink``` - This function allows you to remove a specific link from a Navbar.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
linkProperties | `linkPropertiesInterface`

**Set / Remove Logo**

Note: Only applies to a Navbar that was generated (or synactically defined) with `position` set to `top`.

```syiro.navbar.SetLogo``` - This function allows you to set the logo of a Navbar. If a Logo does not already exist, we will automatically create an `img` Element with the necessary attributes as well.

Arguments (In Order) | Type
--------------- | -------
Component | Object
image | string

```syiro.navbar.RemoveLogo``` - This function allows you to remove the logo of a Navbar entirely. This is the same as calling `syiro.navbar.SetLogo` with the `image` set to an empty string.

Arguments (In Order) | Type
-------------- | --------
Component | `Object`

### Players ###

These functions apply to **both** the Audio Player and Video Player Components.

```syiro.player.FetchInnerContentElement``` - This function fetches the inner `audio` or `video` Element from the Audio Player or Video Player.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

```syiro.player.IsPlaying``` - This function returns a boolean true / false value as to whether or not the Audio Player or Video Player is playing.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

```syiro.player.PlayOrPause``` - This function will play or pause the Audio Player or Video Player depending on the current playing state.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

```syiro.player.Reset``` - This function resets the Audio Player or Video Player Component to the default state (aside from sources, if they are changed). Essentially, it will untoggle all the buttons, ensure the slider / input range is reset to updating the time and not the volume, and set the `audio` or `video` currentTime to zero seconds.

Arguments (In Order) | Type
--------------- | ------
Component |`Object`

**Fetching / Setting Sources**

`syiro.player.FetchSources` - This function will return an `Array<string>` of the current source(s) of the Audio Player or Video Player Component.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

```syiro.player.SetSources``` - This function will change the source(s) of the Audio Player or Video Player Component as well as the **current** source. This is particularly useful if you want to use the players with a playlist functionality.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`
Sources | `Array<string>` or `string`

For sources, you can define multiple at once (good for ensuring codec support) by applying an array of strings. If you only want to apply a single source, you can opt for just putting that as a string and not passing an array with a single item.

---

```syiro.player.SetTime``` - This function will set the current time (seeking) of the Audio Player or Video Player.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`
Time | `Number` (In Seconds)

```syiro.player.SetVolume``` - This function will change the volume of the Audio Player or Video Player Component passed.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`
Volume | `Number` (0.0 to 1.0)

```syiro.player.ToggleMenuDialog``` - This function will toggle showing / hiding the Audio Player or Video Player Component's Menu (if there is one).

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

#### Audio Player ####

`syiro.audioplayer.CenterInformation` - This will center the textual information (like song title and artist) in the inner Player Control. We will be working on doing this manually in the future.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

#### Player Control ####

```syiro.playercontrol.Toggle``` - This function will toggle showing / hiding the Audio Player or Video Player's inner Player Control Component.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`
forceShow |` boolean` (defaults to `false`)

### Searchbox ###

```syiro.searchbox.SetText``` - This function allows you to set the placeholder text of a Searchbox.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
placeholder | `string`
