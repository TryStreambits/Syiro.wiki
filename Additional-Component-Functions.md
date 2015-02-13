### Component (Module) ###

```syiro.component.FetchLinkedListComponentObject``` - You can easily fetch the Component Object of the List Component that is "linked" to a Dropdown or Searchbox by using this function.

---

Below are functions that are specific to a particular type of Component that makes tweaking that particular Component easier.

### Header ###

```syiro.header.SetLogo()``` - This function allows you to set the logo of a Header. If a Logo does not already exist, we will automatically create an ```img``` Element with the necessary attributes as well.

Arguments (In Order) | Type
--------------- | -------
Component | Object
image | string

```syiro.header.RemoveLogo()``` - This function allows you to remove the logo of a Header entirely.

Arguments (In Order) | Type
-------------- | --------
Component | `Object`

### Footer ###

```syiro.footer.SetLabel``` - This function allows you to set the "disclaimer content" of a Footer. If the disclaimer content ```label``` does not already exist, it will be created automatically.

Arguments (In Order)| Type
--------------- | ------
Component | Object
text | string

```syiro.footer.AddLink``` - This function allows you to add a link to a Footer.

Arguments (In Order)| Type
----------------| ------
prepend | `boolean`
Component |` Object`
linkProperties | `linkPropertiesInterface`


```syiro.footer.RemoveLink``` - This function allows you to remove a specific link from a Footer.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
linkProperties | `linkPropertiesInterface`

```
interface linkPropertiesInterface typeof Object {
    link : string;
    title : string;
}
```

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

### Dropdown ###

```syiro.dropdown.SetIcon``` - This function allows you to set the icon of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
icon image | `string`

```syiro.dropdown.SetImage``` - This function allows you to set the image of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
image | `string`

```syiro.dropdown.SetText``` - This function allows you to set the text of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
text | `string`

```syiro.dropdown.AddItem``` - This function allows you to add a List Item Component to the Dropdown's inner List Component. This is no different than calling ```syiro.component.FetchLinkedListComponentObject``` then ```syiro.list.AddItem```.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

```syiro.dropdown.Toggle``` - This function allows you to toggle showing / hiding the linked List Component of the Dropdown.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`

```syiro.dropdown.RemoveItem``` - This function allows you to remove a List Item Component from the Dropdown's inner List Component. This is no different than calling ```syiro.component.FetchLinkedListComponentObject``` then ```syiro.list.RemoveItem```.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

### List ###

```syiro.list.AddItem``` - This function allows you to add a List Item Component to a List.

Arguments (In Order)| Type
--------------- | ------
Component | `Object`
List Item Component | `Object`

```syiro.list.RemoveItem``` - This function allows you to remove a List Item Component from a List.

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

```syiro.player.SetSources``` - This function will change the source(s) of the Audio Player or Video Player Component as well as the **current** source. This is particularly useful if you want to use the players with a playlist functionality.

Arguments (In Order) | Type
--------------- | ------
Component | `Object`
Sources | `Array<string>` or `string`

For sources, you can define multiple at once (good for ensuring codec support) by applying an array of strings. If you only want to apply a single source, you can opt for just putting that as a string and not passing an array with a single item.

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
