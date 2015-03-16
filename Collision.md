### Introduction

The collision system is used to detect contact between two or more objects. When you set the collision information of a RenderedObject it is equivalent to setting the _Body_ property of an orxOBJECT.

To understand how the collision system work you must first understand three main concepts: the body and the collision parts, the collision flags and the collision forms.

The first is very simple: The body holds a few properties  and up to eight parts. It is very important to notice that the parts are linked to the body. The properties that currently can be edited are:
* _Dynamic_: determines if the object can move. Objects that can't move - also called static object - won't collide with other static objects.
* _Fixed Rotation_: determines if the object can be rotated when moving (this property is only used if Dynamic is set turned on, otherwise it is ignored).
* _High Speed_: This property is used to determine that the object moves very fast, hence the ORX will calculate the collision detection more times per second to avoid collision errors. This also means that collision detection for this object is more expensive and should be avoided unless it is needed (mostly this is needed for bullets).

The collision parts are the structures that will hold the information of collision flags, collision forms and if the object is solid, in other words, they hold the information that will actually detect if there was a contact. The solid property determines if there is a physical contact between the objects (i. e: there will be an impact) or if just an event will be created that we must handle ourselves.

The collision flags are used to filter which objects should collide. A collision flag is an unique string that is created by the user. Every part will have two sets of up to 16 collision flags: the self flags and the collision mask. An object A can only collide with an object B if the A's collision mask has a flag that matches one of B's self flags.
For example, thinking of sonic, we could use four collision flags: scenario, monster, player, rings. Objects would have:

| Game entity | Self flags | Check mask |
|----|----|----|
| Sonic |  player | scenario, monster, ring |
| Tales | player | scenario, monster, ring |
| A monster bee | monster | scenario, player |
| Rings | ring | player |

Explaination:
* We want sonic and tales to collect rings, be hurt by monsters and we also don't want them to enter into the scenario. 
* We don't want monsters collecting rings, so we don't put rings in the check mask.
* Since rings don't move, so we don't need to worry about them falling into the scenario.

Finally, we need to address the collision forms, they are simply the 2D shape of the collider. There are three supported forms:
* Box: a collision box is a rectangle, when setting a collision box you can determine its upper left corner and its lower right corner. By default the box will cover the whole texture of the RenderedObject.
* Sphere: a collision sphere is a circle, when setting a collision sphere you can determine its center and radius. By default the sphere center will be the center of the texture and the radius will be half of the smaller distance from the center to the texture corners.
* Mesh: a collision mesh is a convex polygon, when setting a collision mesh you inform up to 8 points that will form a polygon. By default the mesh will form a 4 points rectangle that will cover the whole texture of the RenderedObject.

### Setting Collision Information to Objects

To enter the Collision Editor you must select a Rendered Object in the Scene Editor, then use the "Edit Collision" button on the Collision column. Here it is shown in the blue rectangle:
![](images/collisioneditor0.png)

### Creating Collision Flags



### Setting Collision Forms



