Below are functions that are specific to a particular type of Component that makes tweaking that particular Component easier.

### Header ###

```rocket.header.SetLogo()``` - This function allows you to set the logo of a Header. If a Logo does not already exist, we will automatically create an ```img``` Element with the necessary attributes as well.

Arguments (In Order) | Type
--------------- | -------
Component | Object
image | string

```rocket.header.RemoveLogo()``` - This function allows you to remove the logo of a Header entirely.

Arguments (In Order) | Type
-------------- | --------
Component | Object

### Footer ###

```rocket.footer.SetLabel``` - This function allows you to set the "disclaimer content" of a Footer. If the disclaimer content ```label``` does not already exist, it will be created automatically.

Arguments (In Order)| Type
--------------- | ------
Component | Object
text | string

```rocket.footer.AddLink``` - This function allows you to add a link to a Footer.

Arguments (In Order)| Type
----------------| ------
prepend | boolean
Component | Object
linkProperties | linkPropertiesInterface


```rocket.footer.RemoveLink``` - This function allows you to remove a specific link from a Footer.

Arguments (In Order)| Type
--------------- | ------
Component | Object
linkProperties | linkPropertiesInterface

```
interface linkPropertiesInterface typeof Object {
    link : string;
    title : string;
}
```

### Button ###

```rocket.button.SetLabel``` - This function allows you to set the label of a **Basic** Button.

Arguments (In Order)| Type
--------------- | ------
Component | Object
content | string

### Dropdown ###

```rocket.dropdown.InnerListComponentFetcher``` - While we do not naturally promote the use of this function, it is available for easily fetching a Dropdown's inner List component. When calling this function, it will return the List's Component Object so you can use it elsewhere.

```rocket.dropdown.SetIcon``` - This function allows you to set the icon of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | Object
icon image | string

```rocket.dropdown.SetImage``` - This function allows you to set the image of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | Object
image | string

```rocket.dropdown.SetText``` - This function allows you to set the text of the Dropdown's Label.

Arguments (In Order)| Type
--------------- | ------
Component | Object
text | string

```rocket.dropdown.AddItem``` - This function allows you to add a List Item Component to the Dropdown's inner List Component. This is no different than calling ```rocket.dropdown.InternalListComponentFetcher``` then ```rocket.list.AddItem```.

Arguments (In Order)| Type
--------------- | ------
Component | Object
List Item Component | Object

```rocket.dropdown.RemoveItem``` - This function allows you to remove a List Item Component from the Dropdown's inner List Component. This is no different than calling ```rocket.dropdown.InternalListComponentFetcher``` then ```rocket.list.RemoveItem```.

Arguments (In Order)| Type
--------------- | ------
Component | Object
List Item Component | Object

### List ###

```rocket.list.AddItem``` - This function allows you to add a List Item Component to a List.

Arguments (In Order)| Type
--------------- | ------
Component | Object
List Item Component | Object

```rocket.list.RemoveItem``` - This function allows you to remove a List Item Component from a List.

Arguments (In Order)| Type
--------------- | ------
Component | Object
List Item Component | Object

### List Item ###

```rocket.listitem.SetControl``` - This function allows you to set the secondary control of a List Item. Worth noting that the secondary control must be a Button or a Toggle Button Component. Upon adding the secondary Component, any existing Listeners on the List Item Component will be removed.

Arguments (In Order)| Type
--------------- | ------
Component | Object
control | Object

```rocket.listitem.SetLabel``` This function allows you to set the List Item label.

Arguments (In Order)| Type
--------------- | ------
Component | Object
content | string

### Searchbox ###

```rocket.searchbox.SetText``` - This function allows you to set the placeholder text of a Searchbox.

Arguments (In Order)| Type
--------------- | ------
Component | Object
placeholder | string