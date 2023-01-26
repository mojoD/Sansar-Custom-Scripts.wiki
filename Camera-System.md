This Camera System in Sansar was built based on the API features added in the November 2019 Release.  This Camera System was designed to be used while hosting events or creating machinima movies in Sansar.  

## Videos:

* [Video of Camera System Functionality](https://www.youtube.com/watch?v=r_pyTUOWco0)

## Camera System Functionality

This Camera System is controlled via Simple Message formatted events.  These events can be sent by you own script.  In this documentation you can learn how to control it via a chat command interface, PC Keyboard Command Data and via a Camera Control Panel that you can get in the store.  There are two basic modes to the Camera System.  The first is Scripted Camera Control where you configure in the script what you want the camera to do when it "hears" the matching Camera Event.  The second mode is Free Camera where you can move the Camera using the PC Keyboard Keypad Controller on the right hand side of the Keyboard.  

## Scripted Camera Movement Mode

In this mode you configure a Camera Movement using a Camera Control String.  These strings are stored in two lists that you can configure (Camera Movement1 & Camera Movement2).     

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera1.png)

Each List can have up to 20 strings stored in it.  Here is an example of 15 camera movement control strings.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera6.png)

## Configuring Scripted Camera Movement Strings

Each Camera Movement / Camera Angle entry is a comma delimited string that controls how the camera is moved.  The Camera Movement string has 13 parameters.

**Cut1,dummy,2,Dolly,Global,-7,-5,1.8,0,0,-90,0,0**

The parameters are:
* **Camera Movement Event:** This is the simple message event name the will trigger the camera movement.  In this example, if a script that fires the Event Message **Cut1** the Camera will move using the other parameters in the control string.
* **Done Event:** - This is the simple message event that is sent after the Done Event Delay has happened.  This makes it possible for you to do one Camera Movement and then trigger another.  By stringing together camera movements like this you can basically have the camera follow a path or do other coordinated movements such as dolly the camera and then zoom in for a closeup.  In this example, it is set to dummy.  If no other Camera Movement strings are listening for "dummy" no other camera movements will execute.    
* **Done Event Delay:** The camera will finish it's movement and then will use this parameter to insert a delay between camera movements.  In the above example, it will execute the camera movement and then wait 2 seconds and fire the "dummy" simple message event.
* **Camera Type:** This identifies the type of camera.  Basically, there can be a Dolly, LookAt or Orbit Camera Type.  The Dolly Camera is a camera that moves to a specific position and rotation over time.  The LookAt Camera is a camera that moves to a specific position but always points at the Camera Target (usually a "Host" or "Guest" as defined by the next parameter.  The Orbit Camera orbits a position at a specified radius as defined with other parameters.  
* **Target Type:** The Target Type defines whether the next parameters which define the Camera Position are Global or Local to a given person.  The valid values are Global, Host or Guest.  Global means that the following position and rotation parameters are global positions within the scene.  They will always move and rotate in the same way in the scene.  Host and Guest Target Types are local to the person that is the host and guest.  The term host and guest are used based on the idea of having a talk show that you have camera angles for.  The Host is the person that is sending the commands.  Later you will find out how you can send commands using chat or PC keyboard keys.  The Guest is identified by name in a couple of ways.  You can define the Guest by configuring the Guest Name during configuration.  You can change the Guest Name also dynamically while in the scene by the host sending the /Focus AvatarName chat command.  For example, /Focus GranddadGotMojo will find the position of the avatar GranddadGotMojo and then position and rotate the camera relative to this avatar position.  
* **Position X:** The X Position in meters of the Camera either globally in the scene or local to an avatar depending on the Target Type. 
* **Position Y:** The Y Position in meters of the Camera either globally in the scene or local to an avatar depending on the Target Type. 
* **Position Z:** The Z Position in meters of the Camera either globally in the scene or local to an avatar depending on the Target Type. 
* **Rotation X:** - The X Rotation Angle of the Camera either globally in the scene or local to an avatar depending on the Target Type. (Tilts Camera Up or Down)
* **Rotation Y:** - The Y Rotation Angle of the Camera either globally in the scene or local to an avatar depending on the Target Type. (Tilts Camera Side to Side or Dutch Angle)
* **Rotation Z:** - The Z Rotation Angle of the Camera either globally in the scene or local to an avatar depending on the Target Type. (What you will normally use)
* **Time Duration:** How long it will take in seconds to do the camera movement.  For example, if you are moving the camera from one position to another it will smoothly transition the camera from the first position and rotation to the second position and rotation over this time duration.  This is called dollying the camera.  If this time duration is set to 0 it moves to the second position and rotation instantaneously.  This is usually called a cut camera.
* **Orbit Radius:** This parameter is only used by the orbit Camera Type.  It defines in meters how far away from the Target that the camera will orbit around it.

### Other Settings

The **CameraOn** and **CameraOff** parameters are then names of the simple message format events that are used to switch from the avatar control of the camera to the script control of the Camera.  When the simple message CameraOn is received it will switch to the Script controlling the scene camera.  When it is set to CameraOff it will return control for the camera back to the default mode where the avatar controls the camera.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/CameraActive.png)

The **Kill Camera Movement** parameter is the name of the simple message format event that is used to kill the current camera movement.  This is primarily used in the case when you might have one camera movement sending a done event that will start a second camera movement that when finishes calls the first camera movement by calling the first event using it's done event.  In this case the camera will basically ping pong between the two camera movements and the Kill Camera Movement Event must be sent so that it doesn't keep doing this indefinitely.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/KillCamera.png)

The **Guest Name** parameter allows you to configure the name of a default guest at configuration/build time that will be used when the Camera System sees a Guest Target Type Camera Angle.  This can also be done dynamically sending a Guest Event Simple Message via Chat.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/GuestCamera.png)

The **Free Camera Event** starts up the Free Camera Mode when this script sees a Simple Message Format of this name sent.  The Free Camera Mode is unlike the configured camera angles in the Camera Movement lists.  It allows the "Host" to take control of the scripted camera much like you do when you use F4 in the default Avatar Camera.  When you are in Free Camera Mode you use the PC Keypad on the right on hand of the keyboard to control moving the scripted camera.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/FreeCamera.png)

The **Auto Camera Mode** is used to randomly change camera angles in the Camera Movement variables.  The camera will move from angle to angle by varying the amount of time from one camera to another and selecting the camera angle randomly.  You put the camera angles you want to use at the beginning of the camera movement variables and then set the Auto Camera Positions variable to only use the X number of camera angles.  In this way you can have special camera movements not included in the auto camera.  For example in the example below there were 10 camera angles loaded in the camera movement variables.  The Auto Camera Position was set to 6 which means that when the Auto Camera is invoked using the Auto Camera Event "AutoCamera" it will randomly switch between the first 6 camera positions.  It will hold the camera angle a random number of seconds between 10 which is the minimum and 30 which was the Max Time at Position variable.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/AutoCamera.png)

The following PC keypad keys control the movement of the camera.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera7.png)

## Examples

The best way to learn the basic camera control that you can set up is to look at a few examples that come preconfigured when you get it into your inventory.

**Cut1,dummy,2,Dolly,Global,-7,-5,1.8,0,0,-90,0,0** - this is a classic cut camera.  It is called when it hears the Simple Event "Cut1".  It is a Global Camera that will take the Camera from it's current position and put is at the XYZ coordinates <-7,-5,1.8> in the world.  It will rotate it -90 degrees on it's Z axis.  It will do the camera movement in 0 seconds meaning it will look instantaneous and hence why it was called a cut camera.  After it finishes moving it, it send a dummy event after waiting 2 seconds.  By convention it makes sense to use the keyword dummy if you basically don't want a second camera movement triggered.

**Dolly1,dummy,2,Dolly,Global,-7,-5,1.8,0,0,-90,5,0** - a Dolly Camera.  This camera movement is exactly the same as the previous one except that the camera movement take 5 seconds to move and rotate.  Therefore, it goes to the same exact position and rotation as the first camera in the global coordinates but it takes 5 seconds for the move because the time duration has been set to 5 instead of 0.  This type of movement is the classic dolly movement.

**Orbit1,dummy,2,Orbit,Global,-7,-5,1.8,0,0,0,1,5** - an Orbit Camera.  This camera movement will do 360 orbit of a the global coordinates <-7,-5,1.8>.  The Rotation is set to <0,0,0> which will face the camera to the center/focus position as it orbits.  A Rotation of <0,0,180> would orbit the circle focus but point the camera away from it.  A Rotation of <0,0,90> would have the camera orbit with the camera always point in the direction of the circumference.  The second to last parameter is the time it takes to complete the circle.  The last parameter is the radius (how far in meters it is away from the foci (X,Y, Z position).  

**Tilt,Dutch,1,Dolly,Global,-1.54,-2.767,0.09,15,0,0.01,0,0** - a tilted camera.  This camera will go to global coordinates <-1.54,-2.767,0.09> and then tilt upward 15 degrees using the Rotation <15,0,0>.  It then waits 1 second and sends the simple message "Dutch".  This is how you tilt the camera up or down.

**Dutch,dummy,0,Dolly,Global,-1.54,-2.767,0.09,0,30,0,0,0** - this is a camera that is tilted from side to side.  It uses the Rotation on the Y axis of <0,30,0. to tilt the camera angle 30 degrees on it's side.

**Pan1,dummy,2,Dolly,Global,0,0,0,0,0,-90,5,0** - this just pans the camera 90 degrees over 5 seconds without changing position.

**Dolly2,Dolly3,2,Dolly,Global,-7,-5,1.8,0,0,0,5,0** 
**Dolly3,Dolly2,2,Dolly,Global,5,5,1.8,0,0,0,5,0** - this shows the technique of using two camera angles to ping pong a camera from one position and then back to the other and then keep repeating it.  Dolly2 moves it one spot and then calls Dolly3 which moves it to another spot.  Dolly3 then calls Dolly2 to move it back in a loop.  If you are controlling this camera script you break the loop by sending the simple message Kill Camera Movement command which in this case is "KillCamera".

**HostOTS1,dummy,2,Dolly,Host,-0.5,-1,1.8,0,0,0.001,0,0** - this is an example of a Target Camera for the Host instead of a Global Camera like the previous examples.  When hearing the HostOTS1 simple message event this camera movement will find the Host by finding the avatar of the person/agent controlling the camera (i.e. sending the commands).  Since this is a Dolly Camera it will then get the relative position and rotation local to the host avatar and set the camera there.  In this case the relative local position of <-0.5,-1,1.8> puts the camera behind and over the shoulder (OTS) of the host pointing in the direction the avatar is facing.

**GuestOTS1,dummy,2,Dolly,Host,-0.5,-1,1.8,0,0,0.001,0,0** - works just like the HostOTS1 camera, but, finds the currently defined Guest avatar before calculating the relative position and rotation of the camera.  The Guest avatar name can be configured at build time or during run time using the /Guest GuestName chat command.

**HostCU1,dummy,2,LookAt,Host,0.0,0.3,1.71,0,0,-180,0,0** - this shows the use of the LookAt Camera Type.  It is a Host Target Type, so if finds the Host and then positions the camera 0.3 meters in front of the host's face <0.0,0.3,1.71> looking at the host <0,0,-180>.  Using the LookAt Camera Type and a Z Rotation it will always look at the Host regardless of where the Camera is positioned.  If you positioned the Camera at an X & Y position behind the host you would still use the Z rotation of -180 to look at the host from behind.  If you set the Z Rotation of 0 degrees it would look directly away from the Host instead of at them.  

**LongLookAtHost,HostZoom1,2,LookAt,Host,0,10,2,0,0,-160,0,0**
**HostZoom1,dummy,2,LookAt,Host,0,0.3,1.68,0,0,-180,5,0** - This is an example of using two camera angles to start out at a position 10 meters in front of the Host looking at them, waiting 2 seconds and then sending the HostZoom1 event which will  trigger the HostZoom1 Camera Movement that will Zoom In over a 5 second duration to a Close Up on the Host. 

## Using the Camera System

The Camera System uses the Trigger Multiple Chat Commands Script that allows you to send chat commands with the name of the Camera Movement Events to control the Camera.  An example session would be.  Type /CameraOn in the chat window.  The Camera will then move to the default position of the Camera in the Scene.  Type /HostZoom1 to execute the Camera Movement that will zoom in on the host.  If you add new Camera Movements or change the name of any of the camera movements you must add that string (Camera Event Name) to the list of Chat Commands in the Trigger Multiple Chat Commands.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera8.png)

The Camera System also by default assigns Keys on your PC Keyboard when using the Camera Angles Movement Control Strings.  It goes through the Camera Angles and then assigns the keys sequentially.  The top row of keys will be assigned to the first 10 positions.  Then the Keypad will be assigned to the next 10 positions. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera9.png)

## Summary

This camera system can be used for hosting shows, doing machinima movies, and setting up easy to stream Sansar events.  
Having predefind Camera Angles that can be called via chat commands or using your PC Keyboard makes it easy to switch angles while streaming your Sansar Event.
 
The use of the Free Camera Mode of this Camera System is often better than using the Avatar controlled POV camera that is initiated using the F4 key when in the default camera mode because the names of the avatar will not display and the movement is smoother. 