# How to run

How to run the project isn't too difficult, you just need to know. 

First, have all the tools installed, go to the [development page](Development) for that. 

## Setting up the project

After you've installed all the tools, open the project in Unity3D. You can then start one of the four scenes. After selecting a scene always press 'Mixed Reality Toolkit -> Configure -> Apply Mixed Reality Project settings' and 'Mixed Reality Toolkit -> Configure -> Apply Mixed Reality Scene settings'. Leave the defaults ticked and press apply. 

## Building

To build you need to press 'File -> Build settings'. After this, select Universal windows platform. All the settings should already be right. Then press Build. Create a 'Build' folder and select this. Then press Select Folder. The project will start building. After it has built you can then open the project in visual studio. Here you need to set the Architecture to x86 and then instead of local machine select Remote machine. Type in the ip address of the Hololens and press start. It will start building and deploying to the HoloLens. It will run automatically on the HoloLens. 

## Holographic Emulation

If you don't want to build the entire project over and over again, you can use holographic emulation. You can do 'Window -> Holographic Emulation'. This will open a tab where you can connect to the HoloLens via the Unity Editor. Open the Holographic Remoting Player on the HoloLens and press play in the unity editor. It will then run everything locally and stream the screen to the HoloLens. This will not use UWP, so if you want to test this you need to build. 

## ROS

If you want to connect to ROS you need to set the ip address of the ROS machine in the RosConnection file. For the HoloLensToROS scene you need to run three things. RosCore, turtlesim_node and rosbridge_websocket.launch. For the UR5 you need to run 3 as well. The demo.launch in ur3_ros_assignment, rosbridge_websocket.launch and ur_moving/ur_getter.launch. 
