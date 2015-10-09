### Introduction

The collision system is used to detect contact between two or more objects. When you set the collision information of a Rendered Object, it is equivalent to setting the _Body_ property of an orxOBJECT.

To understand how the collision system works, you must first understand three main concepts: the body and the collision parts, the collision flags and the collision forms.

The first is very simple: The body holds a few properties and up to eight parts. It is very important to notice that the parts are linked to the body. The properties that can currently be edited are:
* _Dynamic_: determines if the object can move. Objects that can't move - also called a static object - won't collide with other static objects.
* _Fixed Rotation_: determines if the object should be rotated when moved by an impact (this property is only used if Dynamic is set to "on", otherwise it is ignored).
* _High Speed_: This property should be set if the object will move very fast, hence ORX should calculate the collision detection more times per second to avoid collision errors. This also means that collision detection for this object is more expensive, thus this flag should be avoided unless it is needed.

The collision parts are the structures that hold the information of collision flags, collision forms and if the object is solid. In other words, they hold the information that will actually detect if there was contact. The "solid" property determines if there is a physical contact between the objects (there will be an impact) or not (in this case only an event will be created that you must handle in your code).

The collision flags are used to filter which objects should collide. A collision flag is a unique string that is created by the user. Every part will have two sets of up to 16 collision flags: the self flags and the collision mask. An object A can only collide with an object B if the A's collision mask has a flag that matches one of B's self flags.
For example, thinking of Sonic, we could use four collision flags: scenario, monster, player and ring. Objects would have:

| Game entity | Self flags | Check mask |
|----|----|----|
| Sonic |  player | scenario, monster, ring |
| Tails | player | scenario, monster, ring |
| A monster bee | monster | scenario, player |
| Rings | ring | player |

Explaination:
* We want Sonic and Tails to collect rings, be hurt by monsters, but we don't want them to enter into the scenario. 
* We don't want monsters collecting rings, so we don't put rings in the check mask.
* Since rings don't move, we don't need to worry about them falling into the scenario.

Finally, we need to address the collision forms, they are simply the 2D shape of the collider. There are three supported shapes:
* Box: a collision box is a rectangle. When setting a collision box you can determine its upper left corner and its lower right corner. By default the box will cover the whole texture of the Rendered Object.
* Sphere: a collision sphere is a circle. When setting a collision sphere you can determine its center and radius. By default the sphere center will be the center of the texture and the radius will be half of the smaller distance from the center to the texture corners.
* Mesh: a collision mesh is a convex polygon. When setting a collision mesh you must provide up to 8 points that will form a polygon. By default, the mesh will be a 4 point rectangle that will cover the whole texture of the Rendered Object.

### Setting Collision Information on Objects

To enter the Collision Editor you must select a Rendered Object in the Scene Editor, then use the "Edit Collision" button on the Collision column. Here it is shown in the blue rectangle:
![](images/collisioneditor0.png)

You can edit the collision information of multiple Rendered Objects at once, given they all have the same size. In order to do so, you must use the "Edit Collision" button, on the Collision column of a multiple selection.

### Introduction to the UI

When you open the collision editor module you will see the following UI:
![](images/collisioneditor1.png)

The rectangles are as follow:
* Black: Collision form preview. You can scroll using drag and drop or the mouse scrolling wheel (use it with the shift key pressed to scroll on the y axis).
* Red: Collision body flags, as explained in the introduction.
* Blue: Collision parts panel. You can use it to select formerly added parts or the "edit" part, that can be edited to add a new part (by using the "Add" button). When viewing an added part the "Add" button will be replaced by a "Delete" button.
* Green: Flags panel. In this example all flags were turned off, but you can turn one on by clicking it. As the description suggests, the left flags are for self flags and the right ones are for check mask.
* White: Part solid flag, as explained in the introduction.
* Yellow: Collision form options.

### Creating Collision Flags

In the collision editor screen, press the "Edit Flags" button. This will take you to the Collision flag editor, which is the following:
![](images/collisioneditor2.png)

In this screen you can enter the name of the new collision flag you want to create in the text input, and press the "Add" button - you can also use the enter key. The names must be unique and can have only letters and numbers.

Next to the flag name you can find the "Delete" button that can be used to remove the flag. If you press the button the editor will ask for confirmation and tell you how many objects will be affected. **This operation is not reversable!** Collision parts that had the removed flag active will lose the flag, but their remaining flags - if any - will not be affected.

You can have up to 16 collision flags.

### Setting Collision Forms

In the collision editor screen, you can select which form the part will have by marking one of the checkboxes under the "Type" description, by default the "box" form is selected. 

Once a form is selected it will assume its default value (as described in the introduction), but you can edit the final form by clicking in the "Edit points" button. This will take you to the following screen:

![](images/collisioneditor3.png)

In this screen you can drag the white points to shape the form as you want, the shape drawing will automatically update. You can place the points outside the texture limits (you have twice the size of the texture to work). If the texture is too big to fit the screen you will be able to scroll in the texture using the mouse right button.

If the selected form is a box or a sphere you will only be able to change the position of the existing points. But if it is a mesh you will also be able to add or remove points. 

In order to add a new point you must hold control and perform a double click in the place you want the point to be added. Using the delete key will remove the last point you moved. A mesh must have at least 3 points and at most 8 points. If the created mesh is not a [Convex Polygon](http://en.wikipedia.org/wiki/Convex_and_concave_polygons) (which is not supported by ORX) the form color will change to red and you won't be able to finish the edition.

The editor also offer a few tools to make the form edition easier. You can zoom the image by using the "Zoom +" button (or "a" key) and the "Zoom -" button (or "s" key). You can move all the points by holding the control key or the shift key, in which case you will keep the form ratio.

When you finish editing the form you can press the "Done" button to save your work or the "Cancel" button (or the "ESC" key) if you wish to discard the changes.