### Overview

The Design Screen is a single-screen interface used to create and manage Living Lab projects. This includes opening, saving and deleting projects, adding objects and events to the project, and creating playlists

### Tutorial
Note that only one design window can be open on any particular server.

Project+ pulls down:

*'new' – to create a new project.
*'projects' – lists current projects that have been saved on this server.
*'save' – the current project (a good idea to do this regularly during development!)
*'save as new' – creates a new copy which should usually be renamed to distinguish it from the old version which will remain on the project list.
Select new to create a new project.
The project root appears in the object hierarchy pane and it will be highlighted. The object parameters appear in the lower left pane. The parameters in boxes can be edited.
Projects consist in a set of layers. Layers consist in a set of graphical objects. Objects may be combined into groups so they behave as one. 
A layer is equivalent to a single slide in PowerPoint.
While the Project is highlighted, click Layers+ to add a layer to our project.
We can now add elements to our layer. These can be graphical objects that we have placed in the Library which is the bottom pane or on a member of a set of graphical elements from the new object pull down selection at the top left of the view pane.
Click the create button to create a rectangle.
Each of the graphical objects has its own set of parameters which can be edited and two or more handles represented as spots by which it can be directly manipulated (resized, moved and rotated). New instances of an object inherit the parameters’ of the last instance of that type that was created. This can be a little confusing when it appears in exactly the same position and overwrites the last object, so, when you create an object always pick up the highlighted item and move it to the required position. Multiple instances of a selected object can be created by using the copy button.
As an example, create a text item. Set the font size to 60, change the fill colour and the stroke colour. In the text box enter Hello World (cr). While it is selected, hit copy. Align the second text under the first. Change the text of the second Hello World to Living Lab. (cr) Select the group select button: it turns green. Select Hello World then Living Lab in the view pane. Click the group button.
Our two text items have now become a single group. Note if you want to edit them, you need to select the group and ungroup it. (This will change in a future version)
Now we will attach some actions to the objects we have placed on the layer. Click the Actions tab on the lower pane and select fade in from the pull down in that pain. For each object on the layer:
1.	Select it.
2.	Click create in the action pain. This creates a fade in action for the selected item, and places it in the action box.
3.	Set the opacity of the selected object to 0 either by typing 0 in the opacity parameter box or sliding the opacity slider to 0.
When you have done this for all the items, the layer should be blank and you should have a number of actions sitting in the action box.
Click layer start to set this as the start state for this layer in the project.
Click show all in the view pain. Click restore. This is a way of finding things that have their visibility set to false or their opacity set to 0. Note that fade in and out apply to opacity which is continuous and can be timed to be slow or quick. Appear and disappear apply to visibility and are instantaneous. (I use fades because I think they are easier on the eye.)
Save the project.

### Developer Notes

