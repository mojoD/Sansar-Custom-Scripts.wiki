Boombox is a set of scripts to play a specific song, iterate through a playlist or just play a set of songs like a jukebox.   The boombox is built on the same code base as the Stand Alone Instruments described in this wiki.  

### Basic Relationship of Scripts in the Trigger Volume

When you set up a Boombox you must put at least two scripts in the Trigger Volume.  The first script you must load is the boombox.cs script which is the actual programming for the boombox functionality.  The Boombox is controlled via a set of chat commands inside of Sansar (see next Section). 

The next scripts you put in the Trigger Volume are the Sample Pack Scripts for the boombox.  Instead of short samples like in the Stand Alone Instruments, you will normally be loading full midi files or audio files that are songs when using the BoomBox.  The first parameter is the ScriptOrder parameter.  You put 1 if this is the first Sample Pack for the Boombox, 2 if it is the second Sample Pack for the Boombox, etc.  This keeps the loaded samples in order of the samples that have been configured.  In other words, the samples in the first Sample Pack will be loaded before the second Sample Pack.  In this way, you know what the next song will be (i.e. the next song in the configured Sample Pack Script after the one currently playing).  After the ScriptOrder parameter there are nine sample/midi files that you may load.  For example, this is an example of the first Sample Pack Script configuration (i.e. ScriptOrder = 1) along with 9 blues midi files that I loaded via the Custom Samples Pack that I use when using Boombox to play backing tracks for my jam practicing using the Stand Alone Instruments:

![](https://github.com/mojoD/Sansar/blob/master/images/boomboxsamplepack.png)

In my video, you can see that I set up 4 sample packs each with 10 songs/midi files, so that I could play 40 songs in my boombox.  



### Play Command

The play command is used to play a specific song with the boombox.  It's syntax is the play command plus the midi or sample file you want to play.  For example:

**/play midi(Clapton)** - plays the midi file Clapton from an associated sample pack which is a jam along song that sounds like early Eric Clapton.

**/play sample(Whole Lotta Love)** - plays a mp3 file of the classic Led Zepplin song that would have been loaded via an associated sample pack.

## Loop Option of the play command

You can choose to have the existing song loop.  This is done if you primarily if you are practicing playing an instrument for soloing.  The loop command syntax is:

**/play midi(Clapton) loop** - which would loop the song for jamming until you issue a /stop command.

## Stop Command

The stop command is used to stop the song or midi file playing.  If you want to listen to another song while a song is playing, you must use the stop command to stop the song playing before playing the new song.  Otherwise, both songs will play at the same time.  It is good practice to always use the stop command before playing a song with either the play or next command.

**/stop**

## Next Command

The next command plays the next song in the playlist.  This make it easy to iterate through a list of songs.  Remember to use /stop if you are wanting to play the next song before the current song is finished.

**/next**

## Jukebox Command

The jukebox command just plays all the songs in your sample packs in a random order.  Be aware that once you start the jukebox there currently is no way to stop it until it has played all the songs have played.  Unfortunately, the stop and next command are ignored when playing the jukebox.  

**/jukebox**