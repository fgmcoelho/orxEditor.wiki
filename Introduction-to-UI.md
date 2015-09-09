NOTICE: The documentation is deprecated. It is currently being updated.

### Introduction:

The editor tries to keep some consistency between its multiple UI elements. There are quite a few patterns that you should be able to recognize:
- Scrolled menus: whenever there is a list or a graphic that may not fit the screen the editor will use a scrolled menu. You can scroll in the menus by using the mouse wheel to move in the Y axis, if you hold shift the menu will scroll on the X axis. If no object of the menu may be dragged, then you can also use the drag movement to scroll.

- Popups: there are several popups on the editor, they are used for alerts, dialogs, options entry and whole module screens. Every popup has at least one button that will close it. Pressing the ESC key will close the popup. if a cancel action button exists, using ESC will be equivalent to press it.

- Text input fields: whenever a screen has multiple text input fields, you can navigate through them by using the TAB key. When a screen has a single text input field, pressing ENTER will submit the data.

### Basic UI:

Opening the program will show you the starting UI:

![](images/resourcemanager0.png)

The red rectangle shows the Base Objects menu, this menu will display the base textures that you can add to your rendered scene. In an ORX context, you could compare those objects to the orxGraphic structure. Those objects can either be a whole texture or a rectangle of a texture - equivalent to an orxGraphic with TextureCorner and TextureSize attributes.

The blue rectangle shows the actual scene. Once a Base Object is draw in the scene it will become an Rendered Object. In an ORX context, you could compare those objects to the orxObject structure. The Rendered Objects hold render attributes such as the position, scale and layer. They also hold the collision information that will be exported to ORX.

The Green rectangle shows the Object Descriptor and the Options Menu. The first will display the properties of the current selected object or objects (in case of a selection of multiple Rendered Objects, you can't select multiple Base Objects), it will automatically select the appropriate descriptor when you select an object. The options menu can be used to create a new scene, save or load an existing one or to export the scene to an ini file that ORX will be able to read.