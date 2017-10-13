The Simple Collapsible container allow to toggle the visibility of it's content in a Servoy Responsive Form.
It has a toggle section and a content section; the toggle section is always visible and toggles the visibility of the content section when the user clicks on it.

![Simple Collapsible IMG](https://content.screencast.com/users/paronne/folders/Jing/media/d01973ae-1024-45b1-8ca3-b9f0fe194bbe/2017-10-13_1555.png)


## How to use the Simple Collapsible

You can drop Servoy Web Components and nest other 12Grid containers into both toggle and content section.

The Simple Collapsible uses attributes of it's inner _div_ containers to achieve the collapsible behavior.
To obtain the collapsible behavior the "data-target" attribute of the "**simple-collapsible-toggle**" must target the correspondant "**simple-collapsible-content**" via CSS selector. 

![Simple Collapsible Outline](https://content.screencast.com/users/paronne/folders/Jing/media/9d8796f0-6d94-4242-8984-8a504fa7b9f8/2017-10-13_1551.png)

Is reccomanded to edit the default value and set an unique "**id**" attribute in the "**simple-collapsible-conten**t"; adjust accordingly the "**data-target**" of the "**simple-collapsible-toggle**". 

The collapsible container is expanded by default. Remove the class "**in**" from the "_simple-collapsible-content_" class property to collapse the content by default and add the class "**collapsed**" in the "_simple-collapsible-toggle_" class property.


**Note**: layout containers are not stateful, therefore the Simple Collapsible it will always return to it's design state when the user navigates away from the form or the browser is refreshed.

