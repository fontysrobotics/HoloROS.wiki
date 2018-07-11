# Development

To develop for this project it is necessary to have some Unity3D experience and some HoloLens experience. Both of these can be gained from tutorials online. 

HoloLens (Install the tools mentioned on a windows machine. Unity 2017.3.1f1 was used for initial development), at least 100 + 101, preferred 210, 211, 212: [https://docs.microsoft.com/en-us/windows/mixed-reality/holograms-100](https://docs.microsoft.com/en-us/windows/mixed-reality/holograms-100)

Unity3d, at least section 1 + 2, preferred section 3: [https://unity3d.com/learn/beginner-tutorials](https://unity3d.com/learn/beginner-tutorials)

The rest of the installables are for a Linux machine running ROS. 

Some knowledge in ROS and ROSBridge is pretty handy. 

ROS, at least 1 + 2, preferred up to 13: [http://wiki.ros.org/ROS/Tutorials](http://wiki.ros.org/ROS/Tutorials)

RosBridge: [http://wiki.ros.org/rosbridge_suite](http://wiki.ros.org/rosbridge_suite)

The rospackages that are used to connect to the arm are in this tutorial. You don't need to follow the entire tutorial, only installing and starting the demo/real system. 

Ros assignment: [https://github.com/RoboHubEindhoven/ur3_ros_assignment_2](https://github.com/RoboHubEindhoven/ur3_ros_assignment_2)

Another package made to use with this is ur_moving, which provides packages for the ur5Control scene. 

ur_moving: [https://github.com/fontysrobotics/ur_moving](https://github.com/fontysrobotics/ur_moving)

Run this is in the same folder as the ur_assignment folder:
```
git clone https://github.com/fontysrobotics/ur_moving
```

The last package to install is turtlesim. This is used for the HoloLensToROS scene. 

turtlesim: [http://wiki.ros.org/turtlesim](http://wiki.ros.org/turtlesim)

When you've installed everything you can test it on the [how to run page](HowToRun). After everything works you can start developing for this project! No more knowledge is necessary. 




