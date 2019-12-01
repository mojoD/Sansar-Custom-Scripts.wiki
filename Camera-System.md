This Camera System in Sansar was built based on the API features added in the November 2019 Release.  This Camera System was designed to be used while hosting events or creating machinima movies in Sansar.  

## Videos:

* [Video of Message Board Configured for DJ Events](https://www.youtube.com/watch?v=qiKcYsRQWD0)
* [Video of Wheel of Fortune Prototype using Message Board](https://www.youtube.com/watch?v=SZa5iEsvsno)

## Camera System Functionality

This Camera System is controlled via Simple Message formatted events.  These events can be sent by you own script.  In this documentation you can learn how to control it via a chat command interface, PC Keyboard Command Data and via a Camera Control Panel that you can get in the store.  There are two basic modes to the Camera System.  The first is Scripted Camera Control where you configure in the script what you want the camera to do when it "hears" the matching Camera Event.  The second mode is Free Camera where you can move the Camera using the PC Keyboard Keypad Controller on the right hand side of the Keyboard.  

## Scripted Camera Movement Mode

In this mode you configure a Camera Movement using a Camera Control String.  These strings are stored in two lists that you can configure (Camera Movement1 & Camera Movement2).     

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera1.png)

Each List can have up to 20 strings stored in it.  Here is an example of 15 camera movement control strings.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Camera6.png)

### Configuring Scripted Camera Movement Strings

Each Camera Movement / Camera Angle entry is a comma delimited string that controls how the camera is moved.  The Camera Movement string has 13 parameters.

**Cut1,dummy,2,Dolly,Global,-7,-5,1.8,0,0,-90,0,0**

The parameters are:
* **Camera Movement Event:** This is the simple message event name the will trigger the camera movement.  In this example, if a script that fires the Event Message **Cut1** the Camera will move using the other parameters in the control string.
* **Done Event:** - This is the simple message event that is sent after the Done Event Delay has happened.  This makes it possible for you to do one Camera Movement and then trigger another.  By stringing together camera movements like this you can basically have the camera follow a path or do other coordinated movements such as dolly the camera and then zoom in for a closeup.  In this example, it is set to dummy.  If no other Camera Movement strings are listening for "dummy" no other camera movements will execute.    
* **Done Event Delay:** The camera will finish it's movement and then will use this parameter to insert a delay between camera movements.  In the above example, it will execute the camera movement and then wait 2 seconds and fire the "dummy" simple message event.
* **Camera Type:** This identifies the type of camera.  Basically, there can be a Dolly, LookAt or Orbit Camera Type.  The Dolly Camera is a camera that moves to a specific position and rotation over time.  The LookAt Camera is a camera that moves to a specific position but always points at the Camera Target (usually a "Host" or "Guest" as defined by the next parameter.  The Orbit Camera orbits a position at a specified radius as defined with other parameters.  
* **Target Type:** The Target Type defines whether the next parameters which define the Camera Position are Global or Local to a given person.  The valid values are Global, Host or Guest.  Global means that the following position and rotation parameters are global positions within the scene.  They will always move and rotate in the same way in the scene.  Host and Guest Target Types are local to the person that is the host and guest.  The term host and guest are used based on the idea of having a talk show that you have camera angles for.  The Host is the person that is sending the commands.  Later you will find out how you can send commands using chat or PC keyboard keys.  The Guest is identified by name in a couple of ways.  You can define the Guest by configuring the Guest Name during configuration.  You can change the Guest Name also dynamically while in the scene by the host sending the /Focus AvatarName chat command.  For example, /Focus GranddadGotMojo will find the position of the avatar GranddadGotMojo and then position and rotate the camera relative to this avatar position.  
* ** 