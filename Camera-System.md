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

**Cut1,dummy,2,Dolly,Global,-7,-5,1.8,0,0,-90,0,0**