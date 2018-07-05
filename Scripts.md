# Scripts

The scripts folder is a folder where all self made scripts are located. 

## Ros messages

The RosMessages folder contains all files that are used for the ROSBridge connection. 

### geometry\_msg\s_twist

This script only contains a data class, the geometry_msgs_twist class. This class is a RosMsg. 

|Variables|Description|
|:---|:---|
|geometry\_msgs\_vector3 linear|Data object for linear movement|
|geometry\_msgs\_vector3 angular|Data object for angular movement|

### geometry\_msgs\_vector3

This script only contains a data class, the geometry\_msgs\_vector3 class. This class is a RosMsg. 

|Variables|Description|
|:---|:---|
|double x|x value of the vector3|
|double y|y value of the vector3|
|double z|z value of the vector3|

### PublishMessage

This script only contains a data class, the PublishMessage class. This class is a type of message sent over the websocket. 

The class contains three variables. 

|Variables|Description|
|:---|:---|
|string op|The opcode for which type of message is it. Is always "publish"|
|string topic|The string that contains the full name of the topic to publish this message to.|
|RosMsg msg|The message that contains the data that is sent to the included topic|

### RosMsg

This script only contains a class which is used as a base class for data types. The class contains no variables or functions. 

### SubsribeMessage


This script only contains a data class, the Subscribe class. This class is a type of message sent over the websocket. 

|Variables|Description|
|:---|:---|
|string op|The opcode for which type of message is it. Is always "publish"|
|string topic|The string that contains the full name of the topic to publish this message to.|
|int throttle\_rate|This integer contains the throttle rate of the subsribe message.|


## Integer

This script is used in the HoloLensToROS scene, where the buttons alter the data by using the provided methods, and where the UR3Connection script can get the data to send to ROS. 

|Variables|Description|
|:---|:---|
|double d|The double that contains the data|
|Text text|The Text ui element that shows the data|

|Method|Description|
|:---|:---|
|void AddPointOne()|Adds 0.1 to the data|
|void SubtractPointOne()|Subtracts 0.1 of the data|
|void AddOne()|Adds 1 to the data|
|void SubtractOne()|Subtracts 1 of the data|

## RosConnection

This script contains a class that provides a ROS abstraction layer to the websockets. It uses either the editor or the HoloLens websocket connection, depending on if the program is built within the editor or not. This is done through the UNITY\_EDITOR macro. It also provides a delegate for the callbacks. 

|Variables|Description|
|:---|:---|
|string url|This string contains the url to the websocket.|
|WebsocketConnection connection|This variable is the connection to the websocket.|
|Dictionary<string, CallbackDelegate> callbacks| This dictionary provides all the callbacks connected to the topics.|

|Method|Description|
|:---|:---|
|RosConnection()|Constructor that initalizes the dictionary and the websocketconnection.|
|void OpenConnection()|Opens the websocket connection and sets the callback for receiving messages.|
|void CloseConnection()|Closes the websocket connection.|
|void Subscribe(string topic, CallbackDelegate cb, int throttle = 0)|Provides a way to Subscribe to messages, you need to give it a topic, a callback function and optionally a throttle\_rate.|
|void Publish(RosMsg msg, string topic)|Provides a way to Publish messages to ROS, you need to give it a RosMsg and a topic to send.|
|void MessageReceived(object e, WebsocketSharp.MessageEventArgs args)|Provides a callback for the websocketSharp implementation of websockets, a sender object and a data argument need to be provided.|
|void MessageReceived(string data)|Provides a callback for the UWP implementatio of websockets, only a string of data has to be provided.|


## Sawyer

This script provides data about the Sawyer for the first UI scene. 

|Variables|Description|
|:---|:---|
|string[] SawyerData|Array of data about sawyer|
|Text[] UIElements|Array of UI Text elements|

|Method|Description|
|:---|:---|
|void Start()|Initializes the data about the Sawyer in the Array.|
|void FillUI()|Sets the data of the sawyer in the UIElements|


## TurtleSimConnection

This script provides the basics for the HoloLensToROS scene's connection to ROS. It sets the proper topics and sends/receives data as needed by the UI. 

|Variables|Description|
|:---|:---|
|Text text|UI Text object to show data|
|string t|String to contain data to set in the Text object.|
|Double linear|A Double object of the scene to represent linear movement|
|Double angular|A Double object of the scene to represent angular movement. |
|RosConnection ros|A Rosconnection object to provide a connection to ROS.|

|Method|Description|
|:---|:---|
|void Start()|Starts up the rosConnection and initalizes t to an empty string.|
|void Update()|Sets the string t in the Text object.|
|void Open()|Open the RosConnection.|
|void Close()|Closes the RosConnection.|
|void Send()|Publishes the getJSon object to the topic "/turtle1/cmd\_vel" through the RosConnection|
|void Subscribe|Subscribe to "/turtle1/pose" through the RosConnection|
|void MessageReceived(string data)|Logs the string data and puts it in the string t|
|RosMsg getJson()|Converts the Doubles to a geometry\_msgs\_twist message and returns this message.|
|void OnApplicationQuit()|Called when the application shuts down, closes the RosConnection|


## Ur5Connection

This script provides the connection to ROS for the ur5control scene. It sets proper topics and parses data received over the websocket. 

|Variables|Description|
|:---|:---|
|Rosconnection ros|A Rosconnection object to provide a connection to ROS.|
|GameObject[] jointList|An array of Objects to represent the joints of the UR5|
|Vector3[] rotations|An array of Vectors to show the rotations of the joints|
|GameObject RobotBase|An object to set the robotBase to, so the script knows which object to gather data from.|

|Method|Description|
|:---|:---|
|void Start()|Calls methods to initialize the joints, start the rosconnection, open it and subscribe to "/move\_ur/getAllJoints"|
|void Update()|Sets the joints rotations to the rotations set in the rotations array|
|void MessageReceived(string data)|Callback to receive the data of the subscription, parses the Json and sets the rotations in the rotations array. |
|void initializeJoints()|Gathers all the joints from the world space and puts them in the array.|
|void OnApplicationQuit()|Called when the application shuts down, closes the RosConnection|

## UR5

This script provides data about the UR5 for the first UI scene. 

|Variables|Description|
|:---|:---|
|string[] UR5Data|Array of data about UR5|
|Text[] UIElements|Array of UI Text elements|

|Method|Description|
|:---|:---|
|void Start()|Initializes the data about the UR5 in the Array.|
|void FillUI()|Sets the data of the UR5 in the UIElements|

## WebSocket-Editor

This script provides the WebsocketEditor namespace and provides a WebsocketConnection class with the .Net core. 

|Variables|Description|
|:---|:---|
|string url|The url for the websocket connection|
|WebSocket websocketClient|The websocketSharp websocketClient connection.|

|Method|Description|
|:---|:---|
|WebsocketConnection(string url)|Constructor where new Websocket get initialized with the url.|
|public void SetCallback(CallbackDelegate callbackFunction)|Sets the callback in the websocket connection to the provided delegate.|
|void Open()|Opens the connection|
|void Send(string msg)|Sends a string over the websocketConnection.|
|void Close()|Closes the websocketConnection|


## WebSocket-UWP

This script provides the WebsocketHoloLens namespace and provides a WebsocketConnection class with the UWP core. 

|Variables|Description|
|:---|:---|
|string url|The url for the websocket connection|
|MessageWebSocket messageWebSocket|The websocket connection with UWP.|
|Uri server|The server endpoint.|
|DataWriter dataWriter|The DataWriter to write data to the websocket.|
|DataReader dataReader|The DataReader to read data from the websocket.|
|CallbackDelegate callback|The delegate to return the caught data to.|
|bool con|Boolean to show whether the websocket is connected or not. |

|Method|Description|
|:---|:---|
|WebsocketConnection(string url)|Constructor where new Websocket get initialized with the url.|
|public void SetCallback(CallbackDelegate callbackFunction)|Sets the callback in the websocket connection to the provided delegate.|
|void Open()|Opens the connection|
|void MessageReceived(MessageWebSocket sender, MessageWebSocketMessageReceivedEventArgs args)|Callback received from the websocket where data gets read and then publishes on the set callback.|
|void Send(string msg)|Sends a string over the websocketConnection.|
|void Close()|Closes the websocketConnection|
|void NetworkConnectedHandler(IAsyncAction asyncInfo, AsyncStatus status)|Method that gets called when the websocket has properly connected, starts the datawriter when websocket has started.|



