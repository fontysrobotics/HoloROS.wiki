# Plugins

The plugins folder contains all libraries. Due to C# being used, these libraries come in the form of .dll (dynamic linked libraries) files. 

The Plugins folder is special in Unity, in a way that it does not compile the same way as other folders. Anything placed in this folder will be picked at compile time to see whether or not it should be included. If something should not be included, it won't compile. This is used in this project due to compiling for both the Unity editor and for the HoloLens. The unity editor uses the [.NET](https://en.wikipedia.org/wiki/.NET_Framework/) core and the HoloLens uses [UWP](https://en.wikipedia.org/wiki/Universal_Windows_Platform). Therefor, libraries that compile for one of these, won't compile for the other. 

# websocket-sharp

Websocket sharp is a websocket library, used to provide websocket functionality to C#. This library has been compiled for the .NET core and not for UWP. 

For more information about websocket-sharp go [here](https://github.com/sta/websocket-sharp)