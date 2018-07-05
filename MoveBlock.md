# MoveBlock

The move block application is very simple. It only provides a cube in the world space. This cube is draggable and has been used to test HoloToolkit properties. The scene has 4 different objects available at the root of the scene. 

The 5 objects are: MixedRealityCameraParent, DefaultCursor, InputManager, Cube. 

The MixedRealityCameraParent provides the camera and all the functionality that should be added. This is an object that has been made by the holotoolkit and implemented so that you won't have to try and get a camera working yourself. 

The DefaultCursor object provides a cursor to the scene. This cursor is the cursor you always see to show you where you're pointing at. This cursor also changes when you select something or look at something selectable. This object has also been made by the holotoolkit so a cursor doesn't have to be implemented on its own either. 

The third object is the InputManager. This inputmanager handles a number of events relating to input. This  has also been provided by the holotoolkit so input is handled easier. 

The cube object is the last object in the scene. It is just a standard Cube object but with the script Hand Draggable, from the HoloToolkit, attached to it. This makes it so that the cube can be dragged around by selecting it. 