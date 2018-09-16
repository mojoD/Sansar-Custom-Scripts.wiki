The GranddadGotMojo Youtube Viewer is used in Sansar for playing Youtube Videos.

## Major Features
* Plays all Videos
* Accepts youtu.be shortened format videos
* Full Screen Mode for Youtube Videos
* Ad Free in Full Screen Mode
* Play New Videos via Chat Dialog
* Has a Control List where you can set who you want to control videos playing
* Pause Videos Full Screen Videos
* Resume Videos from where Paused for Full Screen Videos
* Stop Video for Full Screen Videos
* Preconfigure up to 15 videos that can be played via play1 - play15 chat commands
* Control Volume of Video while playing for Full Screen Videos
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

**Special Command to Force Videos**
When uploading videos some people set their permissions to not allow people to embed their videos outside of Youtube.  They can only be played from within the Youtube Site.  If you have one of these videos you will get the following error screen:

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/videounavailable.png)

In order to play this type of video in the Granddad GotMojo Media Player there is a special command:
* **/forcevideo YoutubeVideoURL** - will play this type of video from the Youtube Site in a non full screen mode.

Here is a Youtube Video showing all the features:
* https://www.youtube.com/watch?v=B2qQoMjWpWo



