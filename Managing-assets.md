Managing assets:

To load more assets on the editor, place them in the 'tiles' folder. The files on the opf format are ini files
containing the atlas of your assets.

When you open the editor, you can see the assets on the left menu, if you double click on an asset (red rectangle), the lower menu will show you information about that asset and display a "Load" button (blue rectangle). Clicking the button will take you to the resource manager.

![](images/resourcemanager1.png)

The resource manager will appear as a new screen with three areas. On the left side there is the partition method, on the center there is the asset display and on the right part there is the list of parts of the image you already selected. One important note is that the resource manager will always open the base sprite, even if you selected an image that is a part of an atlas.

The whole idea of the resource manager is to divide the image in a grid with several retangles, which can be selected to filter the parts of the image that form an actual useful graphic. This working method has been choosen is because most of the assets come organized by tiles.

To create the selection grid the manager offers two selection modes: sizes (default) and divisions.
In the size mode you can enter four attributes: size on x, size on y, skip on x and skip on y. The size attributes will  determine the size of the tiles of the selection grid and the skip attributes will determine the position to start drawing the grid. 
In The divisions mode you can enter two attributes division on x and on divisions on y. Those attributes will determine how many columns and rows - respectively - the grid is going to have. 
After you determined the attributes of your grid, click the "Split" button.

Once the grid is defined, will be able to create a selection. In the context of this tutorial we define a selection as a set of tiles that you can use to create one or many objects.

![](images/resourcemanager3.png)