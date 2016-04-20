**Outdated warning: information of this document is not 100% up to date, I am working on getting it updated. All the information here is still valid, but some new features are missing.**

### Creating Rendered Objects from Base Objects

Once you have loaded your Base Objects you can start using the scene editor itself. There are a few methods to create a Rendered Object from a Base Object.

The first thing to do is select a Base Object. To do that you either click on the desired Base Object or you can hold the Ctrl key and use the mouse scroll or the up and down keys. If the base object has an atlas you can expand or collapse it by clicking the scroll button or the left and right keys.

To create a Rendered Object you can it click on an already selected Base Object or click on the "Draw" button on the Object Descriptor, in those two cases, the Rendered Object will be added to the Scene in the lower left corner of your Scene. Alternatively, you can use the spacebar key to create the selected object, the main difference is that in this case, if possible, the object will be created under the mouse position (if the mouse is not placed in the scene, it will have the same behavior of the other methods).

### Operating the Scene Editor:

Once your Rendered Object is created you can apply various operations on it. It is important to notice that you can also select multiple objects and operate on all of them at once. Another important point is that the editor will not let you place or create objects outside the scene limits, if an operation (such as copy) would place an object ouside the scene, it will fail.
The available operations are:

| Operation | Single object | Multiple objects  |
|----|----|----|
| Select* | Left click | Ctrl + left click |
| Unselect single* | Double left click | double left click |
| Unselect all* | e / double left click on an empty place | e / double left click on an empty place |
| Move      | Drag with mouse, you must click on the object  | Drag with mouse, you must click one of the objects |
| Copy up | w | w |
| Copy left | a | a |
| Copy down | s | s |
| Copy right | d | d |
| Flip x | f | f |
| Flip y | g | g |
| Increase scale** | r | n/a |
| Decrease scale** | t | n/a |
| Align to grid | q | q |
| Remove object | delete | delete |
| Increase object group | Page Up | Page Up |
| Decrease object group | Page Down | Page Down |

\* Those operations are not reversible (more on undo and redo ahead).

\*\* You can't scale multiple objects at once. Also, if an scale would place the object outside the scene, it will move the object to fit the scene (or fail, if the object would be bigger than the scene itself).

There are also some operations that do not require a selection:

| Operation | Shortcut | Description |
|----|----|----|
| Toggle grid | ' | Show/hide the grid. |
| Undo | z | Undo the last operation done to a rendered object (this just applies to the operations listed here, it doesn't apply to layers or collision, which will be described in the next chapters).
| Redo | \ | Redo an undone operation. |
| Select all | Ctrl + a | Select all the rendered objects. |

The undo and redo features use an operation stack. This means that if you undo an operation "A" and then perform a new operation "B", you won't be able to recover "A" anymore.