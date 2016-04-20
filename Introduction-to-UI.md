**Outdated warning: information of this document is not 100% up to date, I am working on getting it updated. **

### Introduction:

The editor tries to keep some consistency between its multiple UI elements. There are quite a few patterns that you should be able to recognize:
- Scrolled menus: whenever there is a list or a graphic that may not fit the screen the editor will use a scrollable menu. You can scroll in those menus by using the mouse right button and a drag movement. If no object of the menu may be dragged, then you can also use the right button.

- Popups: there are several popups on the editor, they are used for alerts, dialogs, options entry and whole module screens. Every popup has at least one button that will close it. Pressing the ESC key will close the popup. if a cancel action button exists, using ESC will be equivalent to press it.

- Text input fields: whenever a screen has multiple text input fields, you can navigate through them by using the TAB key. When a screen has a single text input field, pressing ENTER will submit the data.

### Basic UI:

Opening the program will show you the starting UI:

![](images/resourcemanager0.png)

The red rectangle shows the Base Objects menu, this menu will display the base textures that you can add to your rendered scene. One picture file can be used directly or can be parted into multiple smaller textures.
In an ORX context, you could compare those objects to the orxGraphic structure. Those objects can either be a whole texture or a rectangle of a texture - equivalent to an orxGraphic with TextureCorner and TextureSize attributes. 
If one object is used to create multiple textures, it will have a ">" symbol on its left, clicking on it will expand and show all the textures available. Clicking on it again will collapse the list and show only the main texture.

The blue rectangle shows the actual scene. Once a Base Object is draw in the scene it will become an Rendered Object. In an ORX context, you could compare those objects to the orxObject structure. The Rendered Objects hold render attributes such as the position, scale and layer. They also hold the collision information that will be exported to ORX.

The green rectangle shows the Object Descriptor and the Options Menu. This Field will display the relevant information of the object(s) selected as well as display buttons with the operations you can perform. It will automatically change to display the information of the object that you selected, therefore it can assume three different layouts: one for Base Objects, one for a single Rendered Objects and one for multiple Rendered Objects.

The white rectangle shows the Object preview, it will show a bigger preview of the Base Object and how it will look when it is drawn into the scene.

The yellow rectangle show the minimap, it will show the scene as a whole. The red area inside it shows which area you are currently seeing in the scene. If you resize the screen it will be automatically updated. You can also click on the minimap to scroll to the clicked position.