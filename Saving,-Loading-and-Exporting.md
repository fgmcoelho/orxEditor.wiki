**Outdated warning: information of this document is not 100% up to date, I am working on getting it updated. All the information here is still valid, but some new features are missing.**

### The options menu

In order to open the options menu you need to press the "ESC" key, while in the main module screen.

![](images/sceneoptions1.png)

### Saving a Scene

The editor allows you to save your scene in the ".osf" extension (which is an ini file format). In order to save the scene you must open the options menu and then click on the "Save Scene" button.

This will bring you to a new screen where you must select the desired folder and then enter the desired name in the text input. If the file already exists, you can select it by double clicking (double clicking again will confirm the file selection). If you entered the name in the text input, the ".osf" extension will be automatically added - if needed. You must click on the "Done" button to finish. 

### Loading a Scene

In order to load the scene you must open the options menu and then click on the "Load Scene" button.

This will bring you to a new screen where you can select the desired file to load. Just like in the saving procedure, you may enter the name of the desired file in the input or double click an existing file. Once the file name is filled, you may press the "Done" button or double click the existing file to load it.

### Exporting a Scene

Exporting a scene is a bit more complex, as you will need to integrate the generated file with your project. At first you need to export the scene, for which you need to open the options menu and then click the "Export Scene" button.

In this case you will see the following screen:

![](images/sceneoptions0.png)

Now you must use the "Choose" buttons to select the file which the scene will be exported to (must be an ini file) and the folder which the assets will be copied to (only the files used in the scene will be copied).

The file created will have a section named [General], this section will have the following attributes:

* CollisionFlagList: a list with the collision flags that the objects will have.
* GroupList: A list with the groups that the objects will have, in the order that they need to be added to the orxCamera.
* ObjectListsNumber: an unsigned integer number, that will describe the number of objects lists that this file will have. Each list may have up to 64 objects.
* ObjectList_n = A list with the names of the objects in the scene. The "n" refers to the index to the list that will go from 0 up to ObjectListsNumber - 1.

Besides the [General] section, the generated file will have one section for each of objects in the ObjectList_n. For each [ObjectName] section there will be an [ObjectName_Graphic] and, if the object has collision information, there will be an [ObjectName_Body] section. For each part there will be an [ObjectName_part_n] section.

Here is a small sample of code that would load the scene (this code will not load the collision flag and the camera groups):
   
    orxConfig_PushSection("General");
    orxU32 numberOfLists = orxConfig_GetU32("ObjectListsNumber"), listCounter;
    for (listCounter = 0; listCounter < numberOfLists; listCounter++){
        char listName[64];
        orxString_NPrint(listName, sizeof(listName), "ObjectList_%u", listCounter);
        orxS32 numberOfObjects = orxConfig_GetListCounter(listName), i;
        for (i = 0; i < numberOfObjects; ++i){
            orxSTRING objectName = orxConfig_GetListString(listName, i);
            orxOBJECT* obj = orxObject_CreateFromConfig(objectName);
            if(obj == orxNULL){
                orxLOG("Error!");
            }
        }
    }
    orxConfig_PopSection();