The Centered Container allow it's content vertically and horizontally in a Servoy Responsive Form. 

You can drop Servoy Web Components and nest other 12Grid containers into it's content section. You can also nest centered container within each other.

![Centered Container Vertically IMG](https://content.screencast.com/users/paronne/folders/Jing/media/4e7db3d5-85d1-44cc-9f43-492ad3026623/2017-10-13_1811.png)

![Centered Container Vertically Outline](https://content.screencast.com/users/paronne/folders/Jing/media/f21e5bd7-b4d2-45c2-b6b6-06fbd89702d7/2017-10-18_1207.png)

To center the content vertically the parent container must have a known height; if the height of it's parent container is not known the container will center it's content only horizontally.

Note that 12Grid rows and columns usually don't have a known height (unless their height is set in the syleSheet), therefore the centered container contained in a 12Grid column will center it's content vertically.

![Centered Container IMG](https://content.screencast.com/users/paronne/folders/Jing/media/51b81936-3780-41b3-b53e-250dcb88aed1/2017-10-13_1814.png)

![Centered Container Outline](https://content.screencast.com/users/paronne/folders/Jing/media/a4b008ff-7ace-4043-a438-da11137db4f7/2017-10-13_1821.png)


## Center multiple elements

You can drop Servoy Web Components and nest other 12Grid containers into it's content section to center multiple elements as a single block. You can also nest multiple centered container to center sub-content within the content section; note that as for the 12Grid rows, sub-content of the centered container are centered only horizontally by default (unless you define a known height or min-height to the sub centered container via CSS); this is the case since the content of the top-level centered container doesn't have a known height but is 'auto' calculated depending on it's content. 

![Multiple Centered Content IMG](https://content.screencast.com/users/paronne/folders/Jing/media/9bd82096-92c7-4fef-9bae-475d17cb8418/2017-10-18_1215.png)

![Multiple Centered Content Outline](https://content.screencast.com/users/paronne/folders/Jing/media/98958b00-62cd-4bfb-94fe-31efbd703496/2017-10-18_1217.png)

## Width and Height of the centered content

The centered content section doesn't have a known height and width but it's height and width is set to '_auto_'; this means that the content section will grow as much it needs (depending on it's content) and not more.

Since the content section height and width is _auto_, a container or a web component which has width or height equal to 100%, will also fallback into width and height equal to _auto_. For example a textbox component having a _form-control_ class, which usually takes 100% of the width, won't grow to the whole available width instead will use it's default width (which has different value depending on browser version and OS system).

### Min Width

You can set a min-width to the content section (using CSS classes) to stretch it's content to a minimum dimension; inner containers and components having width equal to 100% will at least grow up to the min-width of the content section.

![Center Content Min Width IMG](https://content.screencast.com/users/paronne/folders/Jing/media/a15b75a5-88da-4a79-8179-9bb5a912f56b/2017-10-18_1255.png)

![Center Content Min Width Outline](https://content.screencast.com/users/paronne/folders/Jing/media/5b7043e9-bf62-4090-a33f-d45aac4cbaba/2017-10-18_1253.png)

![Center Content Min Width Style Class](https://content.screencast.com/users/paronne/folders/Jing/media/9110febf-29f9-4652-92b3-8edf35f53195/2017-10-18_1256.png)