NOTICE: The documentation is deprecated. It is currently being updated.

### Creating Rendered Objects from Base Objects

Once you have loaded your Base Objects you can start using the scene editor itself. There are two methods to 
create a Rendered Object from a Base Object.

The first one is to double click on a Base Object (which will select it and load its information to the Object Descriptor), then double click on it again. After the second double click a Rendered Object will be added to the Scene in the lower left corner of your Scene (assuming the object is not bigger than the scene itself, in which case it will be ignored).

The second method is to set a shortcut. In order to set a shortcut you need to double click on a Base Object (hence selecting it) and then press ctrl + a number key (1 ~ 9). Once the shortcut is set, pressing the number key will have the same effect as double clicking the Base Object (thus you need to press the key twice to actually create the Rendered Object). It is important to notice that if you use this method the Rendered Object will be drawn under the mouse cursor, if it is on the scene editor, otherwise it will be drawn on the lower left corner.

### Operating the Scene Editor:

Once your Rendered Object is created you can apply various operations on it. It is important to notice that you can also select multiple objects and operate on all of them at once. Another important point is that the editor will not let you place or create objects outside the scene limits, if an operation (such as copy) would place an object ouside the scene, it will fail.
The available operations are:

| Operation | Single object | Multiple objects  |
|----|----|----|
| Select* | Left click | Ctrl + left click | 
| Unselect single* | Double left click | Ctrl + double left click |
| Unselect all* | e | e |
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

\* Those operations are not reversible (more on undo and redo ahead).

\*\* You can't scale multiple objects at once. Also, if an scale would place the object outside the scene, it will move the object to fit the scene (or fail, if the object would be bigger than the scene itself).

There are also some operations that do not require a selection:

| Operation | Shortcut | Description |
|----|----|----|
| Toggle grid | ' | Show/hide the grid. |
| Undo | z | Undo the last operation done to a rendered object (this just applies to the operations listed here, it doesn't apply to layers or collision, which will be described in the next chapters).
| Redo | \ | Redo an undone operation. |

The undo and redo featurest use an operation stack. This means that if you undo an operation "A" and then perform a new operation "B", you won't be able to recover "A" anymore.