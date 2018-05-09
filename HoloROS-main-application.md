# Main application

# Hierarchy

The project is made up of two scenes. These are found in the scenes folder. The two scenes are FirstUI and MoveBlock. 

## First UI

The first ui is a simple application that provides a simple ui for the cells in the lectoraat. Only 1 of the two cells was implemented which included a Sawyer and a UR5 robot. The scene has 5 different objects available at the root of the scene. 

The 5 objects are: MixedRealityCameraParent, DefaultCursor, InputManager, Canvas, Canvas. 

The MixedRealityCameraParent provides the camera and all the functionality that should be added. This is an object that has been made by the holotoolkit and implemented so that you won't have to try and get a camera working yourself. 

The DefaultCursor object provides a cursor to the scene. This cursor is the cursor you always see to show you where you're pointing at. This cursor also changes when you select something or look at something selectable. This object has also been made by the holotoolkit so a cursor doesn't have to be implemented on its own either. 

The third object is the InputManager. This inputmanager handles a number of events relating to input. This  has also been provided by the holotoolkit so input is handled easier. 

The two Canvas objects aren't provided and were made for this specific project. The first canvas object, the one that isn't greyed out, is a canvas that gives the option to enable the cells. This has just two buttons, one of which opens cell 0 and the other cell 1 (not implemented). This also turns off the canvas relating to the cells which makes it easier to handle the other canvas. 

The second canvas is the canvas that shows information about the cell that it's related to. This canvas includes several buttons, a panel and an object containing the text. The sawyer and ur5 panel show the data related to the robot. The turn off text button turns off the text object so that the panel is empty again, the turn off cell button turns off this cell and turns the other canvas back on so you can select that again. The panel object has a script named Hand Draggable. This script makes it so that when you select and hold on  this object you can drag the entire canvas around. It also provides a background to the text so it's easier to read the text instead of just floating letters. 