# UR5Control 

The UR5Control scene is a scene that simply shows a UR5 model. This model contains a script that connects to ROS. The [node](https://github.com/fontysrobotics/ur_moving) it connects to sends the data it gathers from a connected UR3/UR5 and publishes this on the provided topic. The model then displays the pose that the actual arm is in as well. This is all automatic and no buttons need to be pressed. The scene has 4 different objects available at the root of the scene. 

The 5 objects are: MixedRealityCameraParent, DefaultCursor, InputManager, UR5. 

The MixedRealityCameraParent provides the camera and all the functionality that should be added. This is an object that has been made by the holotoolkit and implemented so that you won't have to try and get a camera working yourself. 

The DefaultCursor object provides a cursor to the scene. This cursor is the cursor you always see to show you where you're pointing at. This cursor also changes when you select something or look at something selectable. This object has also been made by the holotoolkit so a cursor doesn't have to be implemented on its own either. 

The third object is the InputManager. This inputmanager handles a number of events relating to input. This  has also been provided by the holotoolkit so input is handled easier. 

The UR5 object is the main object in this scene. The base contains the UR5Connection script, which provides the Ros connection. Under the main object there are control and joint objects. These show the meshes of the objects and the control points of the joints. These are all regulated by the UR5Connection script. 