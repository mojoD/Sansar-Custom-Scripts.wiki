This Dance Fog System in Sansar is for generating and changing fog effects at Dance Events.

## Videos:

* [Video of Dance Fog System Functionality](https://https://www.youtube.com/watch?v=CPXUnLYVXVg)

## Dance Fog System Functionality

This Dance Fog System is controlled via Simple Message formatted events.  These events can be sent by your own simple scripts.  In this documentation you can learn how to control it via a chat command interface.  The basic features of the fog is that you can hide/unhide it and change the color and opacity of the fag.  

## Setting up the Fog

You buy the fog in the store.  The fog was originally created by Tiki for Sansar.  These scripts were added to hide/unhide it and change it's appearance.  You set up the fog by placing it in the scene.  You may use multiple copies of the mesh depending on how much coverage you want for the fog.  In this example, two fog Collection Objects (WhiteThickFog and WhiteThinFog) are used.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/FogInSceneObjects.png)

Each of the fog Collection Objects contain 50 meshes.  The collection object must be set to be Movable for the Script.  Also, each of the 50 Static Meshes must be set up to be scriptable and movable.         

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/ScriptableVisible.png)

The first script is the basic fog script.  It controls the fog animation.  It has a smoke in and smoke out command that you assign to two events.  In this case, the smoke in command listens for the **fogon** event and begins the animation of the fog which starts with it coming in from above and settling near the ground.  The smoke out command listens for the **fogoff ** event which animates the fog to drop through the floor to disappear.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/BasicFogScript.png)

There is a hide/unhide script that will iterate through the 50 meshes and hide or unhide the meshes based on hearing an event that you define.  In this case, when this script hears the **fogoff** simple script event it hides the fog and when it hears the **fogon** simple script event in makes the fog visible.  You can also set the initial fog's visibility. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/HideAndUnhide.png)

The Fog's appearance can change in color and other material properties.  Link many of the gotMojo scripts it is controlled by a series of command strings that you configure at run time to do various things that will change the appearance.  The MultipMeshMaterialsAPI script will adjust the color and appearance of each mesh contained in the Fog Object.  It has a set of Material Control Strings that are in a list.  There can be up to 20 control strings added to control the fog.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/ChangeAppearance.png)  

The Parameters of the Control Strings are:

* **Change Appearance Event Name** - the event it listens to change the fog's appearance.
* **Fog Brightness** - the brightness of the fog.  0.2 is the default value. 
* **Fog Emissive** - change the emissive/glow of the fog.  This is set to "none" which is normal as the current Sansar shaders don't support emissive billboard textures.
* **Fog Random Color** - this can be set to a number of key words that effect how the appearance will change.  The following are the key words used"
  * **change** - use the following Red, Green, Blue and Alpha Parameters to set the color of the fog.
  * **randomX:Y** - with X being a number that represents the number of times to change the fog color and Y being the number of seconds to wait until picking the next random color.  For example, random5:9 will change the fog color 5 times and wait 9 seconds between changing the color.
  * **mixed** - the normal mode for changing the color of the fog is to have all the meshes have the same color.  If you use the key word **mixed** then each mesh in the fog will be a different random color instead of all the meshes being the same color.  
  * **nochange** - do not change the color.
* **Fog Red Color** - if the Fog Random Color parameter was missed this is the Red component of the RGBA color format.  This is a value from 0 to 1.
* **Fog Green Color** - if the Fog Random Color parameter was missed this is the Green component of the RGBA color format.  This is a value from 0 to 1.
* **Fog Blue Color** - if the Fog Random Color parameter was missed this is the Blue component of the RGBA color format.  This is a value from 0 to 1. 
* **Fog Alpha Color** - if the Fog Random Color parameter was missed this is the Alpha component of the RGBA color format.  This is a value from 0 to 1.
* **Flipbook Frames** - not currently used in the fog as the billboard material is being used instead of a flipbook texture.
* **Material Duration** - this is the duration it takes for the color to change.  For example, if the fog was a red color and then a command was issued to change it to green and the Material Duration to turn it to green was 5, this means that it would change the shade from red to green over 5 seconds passing through every color in the color wheel between red and green. 
* **Material Interpolation** - how the duration is accomplished over time.  The settings are easein, easeout, linear, smoothstep and step.  Smoothstep is the most common approach and is also the default.
 
## Examples of Control Strings

The following are some of the examples of how to set up the fog to change appearance of it:

**redfog,0.2,none,change,1,0,0,1,none,3.0,smoothstep** - changes the fog to a red color (RBBA = 1,0,0,1) over a 3 second duration when it sees a "redfog" simple script event that was triggered.

**intensity,3.0,none,nochange,0,0,0,0,none,3.0,smoothstep** - this changes the intensity of the fog from the default 0.2 brightness to 3.0 with not changing the color of the fog when it sees a "intensity" simple script event that was triggered.

**randomslow,0.2,none,random5:9,0.0,0.0,0.0,0.0,none,3.0,smoothstep** - this changes the fog to a random color, waits 9 seconds, changes the color again, waits 9 seconds, etc .... for 5 times/loops.  Each color change has a 3 second transition as it changes the color.  This command is executed when it sees a "randomslow" simple script event that was triggered.

**mixed,0.2,none,mixed,1.0,0.0,0.0,1.0,none,3.0,smoothstep** - this changes the color of each mesh in the fog (50 meshes) to a random color.  This means the fog instead of being a uniform color will have patches of fog that are all different colors when it sees a "mixed" simple script event that was triggered. 

## Using Default Chat Window for Changing Fog

You can set up any of number of ways to trigger the fog changes with your own simple event triggers.  As a default, the **TriggerMultipleChatCommands** script is used.  Simple put all the commands used to hide/unhide the fog and the events to change the appearance in a comma delimited string like the following:

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/TriggerMultipleChatCommands.png)

You then can control the fog scripts using chat commands that have the slash(/) character prefix.  For example:

* **/fogon** in chat would cause the fog to become visible and start animating.  
* **/fogoff** in chat would hide the fog.
* **/redfog** in chat would turn the fog color to red.
* **/mixed** in chat would change the colors using the mixed functionality.

Remember if you add new control strings that you must put the command in this chat command string in order for it to work via the chat window.  This script is attached to the collection object which sits above the mesh objects (i.e. MixedWhiteFog) in this example.


