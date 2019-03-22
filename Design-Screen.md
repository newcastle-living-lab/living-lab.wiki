### Overview

The Design Screen is a single-screen interface used to create and manage Living Lab projects. This includes opening, saving, editing, and deleting projects, adding Objects and events to the project canvas, adding and removing layers, and creating playlists which are used to playback events in a pre-defined order.

Projects consist in a set of Layers - which would be the equivalent to a single slide in PowerPoint - whilst Layers consist of a set of graphical Objects. Objects may be either singular or grouped but may also be combined into a Group so they behave as a single Object when subjected to Events.

All Living Lab instances, by default, only enable one Design Screen to be opened at a time. This is to prevent the over-writing of projects when multiple administrators are accessing the same instance simultaneously.

### Tutorial #1: Creating a New Living Lab Project

**The Living Lab Design Screen Main Menu**

![](https://www.livinglab.org.uk/tutorial/design-screen/design_screen_project_menu.png)

The Main Menu provides a way to create and open, and then edit the properties of, save, and delete Living Lab projects. Clicking on `Project +` provides a further, drop-down menu:

![](https://www.livinglab.org.uk/tutorial/design-screen/design_screen_project_menu_open.png)

Functions-wise, the following selections lead to the following outcomes:

`new` – to create a new project.

`projects` – lists current projects that have been saved on this server.

`save` – the current project. *It is recommended that this is undertaken on a frequent basis.

`save as new` – creates a new copy of a project. It is advised that the project name should be changed within the project properties in to distinguish it from the existing versions.

Select new to create a new project.
The project root appears in the object hierarchy pane and it will be highlighted. The object parameters appear in the lower left pane. The parameters in boxes can be edited.

While the Project is highlighted, click Layers+ to add a layer to our project.
We can now add elements to our layer. These can be graphical objects that we have placed in the Library which is the bottom pane or on a member of a set of graphical elements from the new object pull down selection at the top left of the view pane.
Click the create button to create a rectangle.
Each of the graphical objects has its own set of parameters which can be edited and two or more handles represented as spots by which it can be directly manipulated (resized, moved and rotated). New instances of an object inherit the parameters’ of the last instance of that type that was created. This can be a little confusing when it appears in exactly the same position and overwrites the last object, so, when you create an object always pick up the highlighted item and move it to the required position. Multiple instances of a selected object can be created by using the copy button.

As an example, create a text item and set the font size to 60 change the fill colour and the stroke colour. In the text box enter Hello World (cr). While it is selected, hit copy. Align the second text under the first. Change the text of the second Hello World to Living Lab. (cr) Select the group select button: it turns green. Select Hello World then Living Lab in the view pane. Click the group button.
Our two text items have now become a single group. Note if you want to edit them, you need to select the group and ungroup it. (This will change in a future version)
Now we will attach some actions to the objects we have placed on the layer. Click the Actions tab on the lower pane and select fade in from the pull-down in that pane. For each object on the layer:
1.	Select it.
2.	Click create in the action pain. This creates a fade in action for the selected item, and places it in the action box.
3.	Set the opacity of the selected object to 0 either by typing 0 in the opacity parameter box or sliding the opacity slider to 0.
When you have done this for all the items, the layer should be blank and you should have a number of actions sitting in the action box.

Click layer start to set this as the start state for this layer in the project.
Click `show all`in the view pain. Click restore. This is a way of finding things that have their visibility set to false or their opacity set to 0. _Note that fade in and out apply to opacity which is continuous and can be timed to be slow or quick_. Appear and disappear apply to visibility and are instantaneous. 
(I use fades because I think they are easier on the eye.)
Save the project.

### Tutorial #2: Editing an Existing Living Lab Project

### Developer Notes

