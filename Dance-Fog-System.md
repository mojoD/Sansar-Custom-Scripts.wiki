This Dance Fog System in Sansar is for generating and changing fog effects at Dance Events.

## Videos:

* [Video of Dance Fog System Functionality](https://www.youtube.com/watch?v=r_pyTUOWco0)

## Dance Fog System Functionality

This Dance Fog System is controlled via Simple Message formatted events.  These events can be sent by your own simple scripts.  In this documentation you can learn how to control it via a chat command interface.  The basic features of the fog is that you can hide/unhide it and change the color and opacity of the fag.  

## Setting up the Fog

You buy the fog in the store.  The fog was originally created by Tiki for Sansar.  These scripts were added to hide/unhide it and change it's appearance.  You set up the fog by placing it in the scene.  You may use multiple copies of the mesh depending on how much coverage you want for the fog.  The new initial fog object which contains 50 meshes must be set up to be scriptable and movable.         

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/BasicFogScript.png)

There is a hide/unhide script that will iterate through the 50 meshes and hide or unhide the meshes based on hearing an event that you define.  In this case, when this script hears the fogoff simple script event it hides the fog and when it hears the fogon simple script event in makes the fog visible.  You can also set the initial fog's visibility. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Hide and Unhide.png)
