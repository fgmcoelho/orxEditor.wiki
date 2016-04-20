**Outdated warning: information of this document is not 100% up to date, I am working on getting it updated. All the information here is still valid, but some new features are missing.**

### Introduction

The group system is used to determine the drawing order of the objects. When you set the group information of a Rendered Object, it is equivalent to setting the *Group* property of an orxOBJECT. Every Rendered Object must have a group assigned to it, hence there is one group (named "default") that will always exist and cannot be removed.

The group system works by determining a set of named groups, each having its own unique priority. The rendering order is determined by the object's group priority. Being a member of the lowest priority group means that the object will be drawn first, while being a member  of the highest priority group means that the object will be drawn last.

It is important to notice that objects which are drawn last will be on top of every other object, hence they will always be shown.

Here is an example of a possible groups setting (from lower priority to higher priority):
* background
* scenario
* default
* ui

As expected, the "background" group is the one with the lowest priority, since we want other objects to be drawn over it. The highest priority group is UI, as we want our UI elements to be always visible.

### Acessing the Group Editor UI

To enter the Group Editor you must select a Rendered Object in the Scene Editor, then use the "Edit Group" button on the Group column. Here it is shown in the red rectangle:

![](images/layereditor0.png) 

### Creating and Managing Groups

To create new groups you must click on the "Edit groups" button. Here is the screen you should be taken to:

![](images/layereditor1.png)

This picture shows an example of a groups setup (the same described in the Introduction). In ORX, the list of those groups' names\*\* (ordered from top to botton) is equivalent to the GroupList property of an orxCAMERA struct. 

The available functions on this screen:
* Create a new group: write the new group name (it must be unique) in the text input and press the "Add" button (or use the Enter key). You can have up to 16 groups at once.

* Increase a group priority: you can increase a particular group priority by pressing the "+Priority" button on its description line.

* Decrease a group priority: you can decrease a particular group priority by pressing the "-Priority" button on its description line.

* Remove a group: you can remove a group by clicking the "Remove" button on its description line. You need to confirm this operation. Keep in mind that this operation IS NOT REVERSABLE. Any Rendered Objects that were formerly assigned to the removed group will be automatically set to the "default" group. One final note is that the "default" group can't be removed.

Once you finished editing the groups, press the "Done" button to return to the Group Selector screen. The groups list should have been updated.

### Setting a Group to Rendered Objects

In the Group Selector screen you can set a group to the selected object(s). You can also set a group for multiple objects at once. The process is very similar, but instead of using the option from the Rendered Object descriptor, you use the button with the same name on the Multiple Selection descriptor (which should be automatically set if you created a multiple selection).

![](images/layereditor2.png)

To set a group, you simply click on the desired group. Upon pressing the "Done" button the new group will be assigned to all the objects. If you press the "Cancel" button all the objects will retain their former groups*. It is important to notice that any changes made in the Groups Editor (described in the former section) will still take place even if you pressed the "Cancel" button.

Also, you can decrease or increase one group priority of one or more Rendered Objects by using the "Group down" button (or the Page Down key) and "Group up" button (or the Page Up key), respectively. For example, if you had groups described in the Introduction, and a Rendered Object with the "default" group, pressing page up would change its group to "ui", while pressing page down would change it to "scenario".

\* Assuming the groups were not removed, in which case they will be set to the "default" group.

\*\* The resulting list in the config would be: background\#default\#scenario\#ui.