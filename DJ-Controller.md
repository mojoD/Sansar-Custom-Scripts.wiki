# DJ Controller

The DJ Controller Script is a script that allows you to control many DJ type functions like switching audio streams, controlling lights, playing drops/sound effects and changing dance floors.  It can be used with the gotMojo DJ lights, Audio Controller Script and Dance Floor products on the store.

The DJ Controller is a touch screen much like an I-Pad.  You start by clicking on the opening page to get started.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/OpeningScreen.png)

You are taken to the first screen which is the Drums Screen.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Drums.png)

All the screens have the same basic layout.  The top row is the Navigation Row.  You click on these to navigate to a new page.  For example if you click on the Synths button on the top row you go the Synths Page.  Of the pages you can go to the Drums, Synth, Ambient, Effects1, Effects2 and Drops are used to play audio.  In these type of pages the button below the top Navigation Row play various sounds to use in your DJ set.  

For example, on the Drops Page I have many of the Drops Bluebell and I use during our DJ shows.  Don't worry you can change them to yours which we will show later.  I would click on the Harvest Dance button and the audio promo "Harvest Dance" would play.
     
![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/drops.png)

There are two special screens.  The first is the main DJ Control Panel.  

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/DJScreen.png)

The DJ Screen has many of the things that you might want to do during a DJ show.  The things you can do are arranged in columns.  The first column is Audio Streams.  The first 3 I have set up are Bluebell's stream, Granddad's stream and then a Guest DJ slot.  These are configurable and you can change them to your streams.  The last one is Media and that basically means that the Media Audio is used instead of the Shoutcast streaming.  The last is none with shuts off the streams audio if you have something else you want to do and you want to kill the music.  

The next 3 columns are used to control the DJ Lights in the Store.  Light Motion controls how the DJ lights move Still (they are stationary), Spin and PingPong (move back and forth).  The second is the spot light colors or effect.  Currently the Spot 1 color changes the lights to their single default color, the Spot Random changes the color of the lights based on how you configure the DJ Lights, Pulse changes the intensity up and down in a pulsing manner and strobe turns them into a bright flashing strobe light.  Off turns off the light.  The next column for lights is not currently implemented as it will be laser lighting.  

The next column set aside for planned effects again which haven't been implemented yet.  The next two columms say Media which are not yet implemented either.   The last column controls the Dance Floor which you configure.  The first 4 dance floors are set aside for flipbook dance floors.  The last one which says "Milkdrop" will have the dance floor play the media that you are streaming (it is basically a media stream). You control the Media that will play on the dance floor by Navigating from the top row to the Media screen.  There are 5 videos configured to play milk drop visualizations.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Media.png)
 
# Configuring

The structure of the DJ Control Panel when you look at it in edit is:

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/DJControllerStructure.png)

It is a Collection type object.  The components that start with a "." are all sound pages.  They all operate the same basic way.  For example, you could configure the Drops page to use your DJ drops instead of BlueMojo's which come loaded by default.  

## Configuring Sounds (Drums, Synths, Ambient, Effects1, Effects2, Drops)

The Drops Configuration looks like:

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/soundsconfig.png)

To change the drop you change the Sample Name and Sound Resource for the button you want to change.  The buttons are arranged by row and column of the screen.  For example, R1 Sample Names and R1 Sound Resources are for the 8 buttons of the first row.  R2 Samples Names and R2 Sound Resources are for the second row, etc.  For example, S1 Sound Resources #3 is for the fourth button on the first row and if you press it, it will play the Bluemojoandriod2 audio file.  You could change this to your own Drop by first adding an audio file with the drop you want to play like GreatDJ.wav.  Then you would change the S1 Sound Resources #3 entry to GreatDJ.  This will change the sound to play when DJing.  

You would also want to swap out the png file with the graphic for this screen and change the png to one that had GreatDJ instead of BlueMojo2.  You do this by selecting the .Drops Grid component, right clicking on the materials and swapping out the current texture in both the Albedo and Emssive Maps to your new texture.  You can get the textures that ship with DJ controller that you can use as the basis of your new png file you are creating at XXXXXXX.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Materials1.png)

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Materials2.png)

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/Materials3.png)




**Initial Volume** - the initial volume of the audio source.