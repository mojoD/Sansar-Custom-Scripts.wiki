The Timed Slide Show Script is used to play slides that have delays between the slides.  For example, it could play slide 1, wait 5 seconds, play slide 2, wait 10 seconds, play slide 9, wait 1 second, etc.  You can change the order of the slides to be played and the delay after each slide.  It has the ability to play 20 slides.  You put the graphics/textures you want to use on the slide by putting the SlideShowPlayer mesh into the scene and then changing the materials to the textures you want by choosing them from your computer.  You can sync it to music by adding a simple sound script and using the same starting event to start both the Slide Show Script and the Simple Sound Script.  This makes it fairly easy to set up a Karaoke player.  

![](https://github.com/mojoD/Sansar/blob/master/images/Slide1.png)

### Loading Materials

Load the SlideShowPlayer into a Scene.  Right 
When you set up a Boombox you must put at least two scripts in the Trigger Volume.  The first script you must load is the boombox.cs script which is the actual programming for the boombox functionality.  The Boombox is controlled via a set of chat commands inside of Sansar (see next Section). 

The next scripts you put in the Trigger Volume are the Sample Pack Scripts for the boombox.  Instead of short samples like in the Stand Alone Instruments, you will normally be loading full midi files or audio files that are songs when using the BoomBox.  The first parameter is the ScriptOrder parameter.  You put 1 if this is the first Sample Pack for the Boombox, 2 if it is the second Sample Pack for the Boombox, etc.  This keeps the loaded samples in order of the samples that have been configured.  In other words, the samples in the first Sample Pack will be loaded before the second Sample Pack.  In this way, you know what the next song will be (i.e. the next song in the configured Sample Pack Script after the one currently playing).  After the ScriptOrder parameter there are nine sample/midi files that you may load.  For example, this is an example of the first Sample Pack Script configuration (i.e. ScriptOrder = 1) along with 9 blues midi files that I loaded via the Custom Samples Pack that I use when using Boombox to play backing tracks for my jam practicing using the Stand Alone Instruments:



