# Purpose

Provide a Script within Sansar for EDM Musicians and DJs to Interactively Create and Control Music for Live Performances.  The Musician utilizes the Chat Window to send commands to AlgoRaver that loop and play samples, instruments and other clips.  

# AlgoRaver Commands

## Song Level Commands

These commands effect the entire song being played.  The commands are: 
* bpm() - beats per minute to set the tempo of the song.  (i.e. bpm(60) would set a beat to play every second)
* stopall - stops all the loops playing.  It stops the loops after they complete the given loop they are playing.

## Loop Commands

Loop commands are used to play different samples.  They can be thought of as tracks.  For example, you might have one loop for the drums, one for the bass, one for a guitar, etc.  There are 8 loops/tracks available with V0 of AlgoRaver.  The loop command starts with a "/", the keyword "loop" and then a number 0 thru 7 to identify one of the eight loops that is being set up.   The loop command must be entered within one chat line before hitting enter.  An example, would be
/loop0 sample(bd_haus) beats(1)

There are two basic types of loop commands in Version 0.  The sample command which will play a sample in a loop and the instrument command which allows for play the notes of a musical instrument within the loop.

### Sample Commands

The options for the sample type command are:
* sample() - identifies a sample that should be played.  The samples are loaded using Sample Packs which will be discussed  later in this document.
* beats - identifies how much time to wait in beats until replaying the sample in the loop.
* 

* inst() - name of an instrument to play.  An instrument is a series of samples that have been stored and allows the Musician to play the notes from C0 to C9 of the instrument the samples are for.  An instrument would be a Piano.
* notes() - goes along with inst.  Identifies which notes to play on the instrument.  