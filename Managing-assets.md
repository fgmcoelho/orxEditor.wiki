**Outdated warning: information of this document is not 100% up to date, I am working on getting it updated. All the information here is still valid, but some new features are missing.**

### Managing assets:

When you open the editor, you can see your assets on the left menu. You can click on an asset (red rectangle) to load its information under the "Object Descriptor". If you have created an atlas for your asset (explained bellow), you will also have an expand button next to it (yellow rectangle).

![](images/resourcemanager1.png)

To load more assets on the editor, place them in the 'tiles' folder, currently only PNG and opf\* files are supported. You can place new files in the tiles folder while the editor is running (they must have an unique filename) or drag and drop the files on the editor.

Finally, in the Object Descriptor you will be able to find a "Draw" button (which will be explained in a further chapter) and a "Resource Loader" button (blue rectangle). Clicking this button will take you to the resource manager.

\* - ini files containing the atlas of your assets.

### Resource Manager

The resource manager will appear as a new screen with three areas. On the left side there is the partition method, on the center there is the asset display and on the right part there is the list of parts of the image you already selected. 

One important note is that the resource manager will always display the base sprite, even if you selected an image that is a part of an atlas. If the image is too big for the area, it will create a scroll interface, you may move it by using the right mouse button.

The whole idea of the resource manager is to divide the image in a grid with several retangles, which can be selected to filter the parts of the image that form an actual useful graphic. This working method has been chosen because most of the assets come organized by tiles.

To create the selection grid the manager offers two selection modes: sizes (default) and divisions.
In the size mode you can enter four attributes: size on x, size on y, skip on x and skip on y. The size attributes will  determine the size of the tiles of the selection grid and the skip attributes will determine the position to start drawing the grid. 

In The divisions mode you can enter two attributes division on x and on divisions on y. Those attributes will determine how many columns and rows - respectively - the grid is going to have. 

After you determined the attributes of your grid, click the "Split" button (or press enter). If you are using the "sizes" method you can use the arrows to change the skip values, which will move the grid by one pixel.

Finally you can use the "Zoom +" (or "a" key) and "Zoom -" (or "s" key) buttons to zoom the image display.

![](images/resourcemanager2.png)

Once the grid is defined, will be able to create a selection. In the context of this tutorial we define a selection as a set of tiles that you can use to create one or many objects.

You can create a selection by clicking and holding the mouse over a tile (this will change the color of the tile in the grid to red) and then dragging the mouse until the final tile. Repeating the process will remove the former selection and create a new one.

You can then use the buttons "Add parts" to add each tile of the selection as a drawable graphic on the scene editor or "Add as one" to add the whole selection as drawable graphic. Please keep in mind that you can't add the same selection twice.

The added graphics are listed in the right part of the screen. You can click the description of the graphic and click the "Remove" button to remove it or the "Show" button to display it in the image (this will clear the current grid graphic), this feature is also available by double clicking a descriptor. Finally, you can use the "Clear" button to remove all the graphics.

To finish the edition of the current asset, you can click on the "Done" button. If you press the Cancel button (or the ESC key) the Resource Manager Popup will closed and and no changes will be saved.
