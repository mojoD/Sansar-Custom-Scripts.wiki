The GranddadGotMojo Youtube Viewer is used in Sansar for playing Youtube Videos.

## Major Features
* Plays Youtube Videos
* Full Screen Mode
* Ad Free
* Play New Videos via Chat Dialog
* Will accept video commands only if user is on configured control list
* Pause Videos
* Resume Videos from where Paused
* Stop Video
* Preconfigure up to 15 videos that can be played via play1 - play15 chat commands
* Control Volume of Video while playing
* Help via a chat command

## Setting Up The Youtube Viewer
The Media Player requires the GranddadGotMojo Media Screen, an Audio Emitter and the YoutubeViewer Sansar Script. The Media Screen is placed in your Scene.  You get into Sansar in edit and place the Media Screen.  You then add an Audio Emitter.  No need to configure he Audio Emitter as the defaults work fine.  Lastly, you add the YoutubeViewer Script to the Media Screen.  The Media Screen will work without changing any of the Configuration values on the script.  These configuration values can be changed to add features to the Script.  The YoutubeViewer is configured in edit by editing the YoutubeViewer script.  

![](https://github.com/mojoD/Sansar/blob/master/images/YoutubeViewerConfig2.png)

The fields you can configure are:
* **Script**  - select YoutubeViewer from the drop down list.
* **UsersToListenTo** - type the list of users that you want to be able to control the Media Player.  If you want anybody to control it the type in ALL instead of a list of users.  Defaults to ALL when you initially load it.
* **Height** - Height of the logical screen on the media screen surface.  Only use this if you are not using the script in the GranddadGotMojo Media Screen.
* **Width** - Width of the logical screen on the media screen surface.  Only use this if you are not using the script in the GranddadGotMojo Media Screen.
* **Play1 - Play15** - enter up to 15 Youtube URLs to be preloaded to play.

## Using the Youtube Viewer

The Youtube Viewer can be controlled via a Chat Window Interface or using the optional Youtube Viewer Control Console.  The chat commands to control it are:

* **/video YoutubeVideoURL** - such as _**/video https://www.youtube.com/watch?v=rS1VmaB9JnM**_ This will start the video playing on the Media Screen.
* **/play1** - is an example how to play the preconfigured video in slot play1 in the configured script.
* **/pause** - will pause the video that is playing.
* **/resume** - will resume playing the paused video.
* **/stop** - stops the video playing and the media screen goes black.
* **/volume 30** - changes the volume.  Volume is from 0 to 100.  The video starts with volume at 50.  So, volume 30 lowers the volume and volume 60 raises the volume.  Volume 0 mutes the volume.
* **/commands** - displays the commands in chat with what they do.

Here is a Youtube Video showing all the features:
* https://www.youtube.com/watch?v=B2qQoMjWpWo



