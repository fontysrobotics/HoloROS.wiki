# HoloLensToROS

The HoloLens to ROS scene is pretty simple. It contains a ui with a number of buttons. These buttons either add or subtract from a Double object, or interact with the ROS environment. The scene has 7 different objects available at the root of the scene. 

The 5 objects are: MixedRealityCameraParent, DefaultCursor, InputManager, Canvas, GameManager, Angular, Linear. 

The MixedRealityCameraParent provides the camera and all the functionality that should be added. This is an object that has been made by the holotoolkit and implemented so that you won't have to try and get a camera working yourself. 

The DefaultCursor object provides a cursor to the scene. This cursor is the cursor you always see to show you where you're pointing at. This cursor also changes when you select something or look at something selectable. This object has also been made by the holotoolkit so a cursor doesn't have to be implemented on its own either. 

The third object is the InputManager. This inputmanager handles a number of events relating to input. This  has also been provided by the holotoolkit so input is handled easier. 

The fourth object is the Canvas. The canvas contains all the UI elements to interact with the program. This includes adding or subtracting from the Angular and Linear gameObjects, or talking to ROS. This includes connecting, disconnecting, sending messages and subscribing. 

The fifth object is the GameManager. This object only contains the TurtleSimConnection script, but it provides a necessary function to this project. 

The sixth and seventh objects are almost the same. They both provide a Double object, one of which is for linear data while the other is for angular data. Other than this the objects don't do anything. 







