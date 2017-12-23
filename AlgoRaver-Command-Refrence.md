# Purpose

Provide a Script within Sansar for EDM Musicians and DJs to Interactively Create and Control Music for Live Performances.  The Musician utilizes the Chat Window to send commands to AlgoRaver that loop and play samples, instruments and other clips.  

# AlgoRaver Commands

## Song Level Commands

These commands effect the entire song being played.  The commands are: 
* **bpm()** - beats per minute to set the tempo of the song.  (i.e. **bpm(60)** would set a beat to play every second)
* **stopall** - stops all the loops playing.  It stops the loops after they complete the given loop they are playing.

## Loop Commands

Loop commands are used to play different samples.  They can be thought of as tracks.  For example, you might have one loop for the drums, one for the bass, one for a guitar, etc.  There are 8 loops/tracks available with V0 of AlgoRaver.  The loop command starts with a "/", the keyword "loop" and then a number 0 thru 7 to identify one of the eight loops that is being set up.   The loop command must be entered within one chat line before hitting enter.  An example, would be
**/loop0 sample(bd_haus) beats(1)**

There are two basic types of loop commands in Version 0.  The sample command which will play a sample in a loop and the instrument command which allows for play the notes of a musical instrument within the loop.

### Sample Commands

The options for the sample type command are:
* **sample()** - identifies a sample that should be played.  The samples are loaded using Sample Packs which will be discussed in another section in this document.

* **beats()** - identifies how much time to wait in beats until replaying the sample in the loop.  The sample command plays the sound, the beats command tells algoraver to wait the number of beats identified before playing the sample again.   If it was 4/4 time the command beats(1) would represent a quarter note, beats(2) would be a half note, beats(0.5) would be an eighth note, etc.  Multibeat patterns can also be played using a set.  For example, **/loop sample(bd_haus) beats([1,0.5,0.5]** would play the bass drum, wait a quarter note, play it again, wait an eighth note, play it again, wait an eighth note, and the start the sequence over again of playing 1/4, 1/8, 1/8. 

* **vol()** - change in relative volume in decibal of the sample playing.

* **pitch()** - changes the pitch of the sample playing up or down in semitones (i.e. musical notes).

* **rate()** - changes the pitch of the sample being played by a percentage.  For example, rate(0.9) would play the sample 10% slower.  You can also use simple ratios, such as (110/95) for example to change a sample that was recorded at 95 bpm to match another sample that was recorded at 110 bpm.

* **sync()** - syncs this loop with another loop.  Which means that the current loop would not start until the loop it was synced with was at the top or beginning of playing it's loop.  This means that they would be in sync initially.  **/loop4 sample(bd_haus) beats(1) sync(loop0)** would mean this loop4 would not start until loop0 was beginning the playing of it's loop.

* **stop** - stops the given loop after it completes playing.

### Instrument Commands
* **inst()** - identifies the instrument to play.  The instruments are loaded using Instrument Packs which is also discussed in another section.  Instruments play musical notes on the given instrument identified.

* **notes()** - is paired with instrument and identifies which note to play.  The notes are identified by the note and the octave.  notes(e3) means to play the e note on the 3rd octave.  For reference, middle C will be C4 being the 4th C on a 88 note piano.  You can play a single note during a loop like notes(g4).  You can play a set of notes with the command notes([g4,a4,c5,a4]).  Notes by default play in a ring (sequentially) during the loop meaning it will play the first note, then the second note, then the third note etc.

* **random** - is an option associated with notes.  If you identify random it does not play the notes in the sequential ring pattern, but, plays one of the notes from the set randomly every time through the loop.

* **beats()** - identifies how much time to wait in beats until playing the notes in the loop.  The notes command plays the samples, the beats command tells algoraver to wait the number of beats identified before playing the next note.   If it was 4/4 time the command beats(1) would represent a quarter note, beats(2) would be a half note, beats(0.5) would be an eighth note, etc.  Multi-beat patterns can also be played using a set.  For example,** /loop4 inst(piano) notes([e4,g4,a4]) beats([1,0.5,0.5])** would play note e4, wait 1/4 beat, play note g4, wait 1/8 beat, play a4, wait 1/8 beat and then repeat the loop.  In this way, rudimentary melodies or bass patterns can be coded using Algoraver.

* **scale()** - plays all the notes in a given scale instead of having to enter them using a notes set as shown earlier.  For example, **scale(c4, major)** would play all 8 notes of the major C scale starting at C4.  **scale(eb3, minor_pentatonic)** would play the five notes in the eb3 minor pentatonic scale. They could be played in a ring (sequentially) or randomly.  There are dozens of scales available.

* **octaves()** - is used in conjunction with note sets and scales.  It allows you to extend the set or scale beyond a single octave.  For example, /loop3 inst(piano) notes([e4,g4,a4]) octaves(1) beats(1) would play e4, g4, a4, e5, g5, a5 before repeating the loop.  It can be also used with scales.  Both ring and random options also work with octaves.  So, **/loop5 inst(saw) scale(e4, blues_minor) octaves(3) random beat(0.25)** would play the blues scale over 3 octaves randomly every sixteenth note.  In other words, you'd be jammin!

* **chord()** - plays an entire chord on the instrument.  For example, **/loop6 chord(c4, chd9) beats(2)** would play a C9 chord every 2 beats.

* **vol()** - change in relative volume in decibal of the sample playing.

* **sync()** - syncs this loop with another loop.  Which means that the current loop would not start until the loop it was synced with was at the top or beginning of playing it's loop.  This means that they would be in sync initially.  **/loop3 inst(piano) notes([e4,g4,a4]) beats(1) sync(loop0)** would mean this loop3 would not start until loop0 was beginning its playing of it's loop.

* **stop** - stops the given loop after it completes playing.

## Examples of Common Commands

**/loop0 sample(loop_amen) beats(6) **  - plays the famous amen drum break that was basically the birth of hip hop waits 6 beats before playing it again.  

**/loop0 sample(BassFunkyC3_8_100) beats(8) vol(-10)** - plays a funky bass loop waiting eight beats before playing it again.  Adjust the volume of the loop from it's default (i.e. what it was recorded at) down by 10 decibals.

**/loop0 sample(BassFunkyC3_8_100) beats(8) pitch(12)** - plays the funky bass loop waiting eight beets before repeating it.  It plays it a full octave higher (i.e. C4) than it would recorded at.  Pitch(12) means move the pitch of the sample 12 semitones (notes) higher which is an octave.  Remember that using pitch higher like this will also cause the sample to play for a shorter time period as it works like fast forward on a tape recorder.

**/loop0 sample(loop_amen) beats(8) rate(1.2)** - plays the loop amen break again, but, adjust the rate it is played back at by 120% making it playback faster.  This means the sample will be a higher pitch and shorter in length than the original.  This is 20% faster than the original and has nothing to do with being a certain number of notes higher and lower as it is a percentage and not a semitone. 

**/loop1 sample(Drums_Soulness_32_100) beats(32) rate(80/100)** - this plays a drum loop and slows it down by a ratio.  This would typically be done because this loop was recorded at 100 beats per minute.  For naming convention sake many of the samples in the sample packs end with two numbers like this one.  The 32 says how many beats long the sample is and the 100 identifies that it was originally recorded at 100 bpm.  So the rate(80/100) command would be used if you were mixing a song and the songs beats per minute was 80 and you wanted to use this drum pattern/loop with was recorded at 100 bpm, so, you play it a rate of 80/100 or .8.  This would slow the drum loop to the tempo of the song.  This is often referred to as beat matching.

**/loop0 sample(BassFunkyC3_8_100) beats(8) vol(-10) pitch(12)** - more than one option can be identified for a loop.

**/loop0 sample(loop_amen) beats(8) sample(loop_safari) beats(12)** - you can stack samples and beats in a given loop.  This would play the loop_amen break wait 4 beats and then start the loop_safari drum loop wait 12 beats and then repeat the loop.  It does not wait for the first loop to finish before starting the second loop, so, if the loop_amen break was 12 beats long that means that the loop_safari loop would start before the loop_amen break finished.  You can do some very cool beats this way, but, you can also end up with a real mess.

**/loop0 beats(1) sample(bd_haus) beats(2) sample(drum_cymbal_closed)**  - samples don't have to come before the beats command.  For example, this basically does a 1 beat rest, plays a bass drum, waits 2 beats and then plays a closed hihat and then repeats the loop.

**/loop0 inst(piano) notes(e3) beats(1)** - plays the e3 note on the piano instrument every beat.

**/loop0 inst(piano) notes([e3,g3,a3,g3]) beats(1)** - plays the set of notes (uses the square brackets to represent a set).  It plays e3, waits 1 beat, plays g3, waits 1 beat, plays a3, waits a beat, plays g3, waits a beat and then repeats the loop.  

**/loop0 inst(piano) notes(e3) beats([1,0.5,2])** - beats can use sets too.  This plays the e3 note, waits 1 beat, plays the e3 note, waits 1/2 a beat, plays e3, waits 2 beats and then repeats.

**/loop0 inst(piano) notes([e3,g3,a3,g3]) beats([1,0.5,.025,0.25])** - sets can be used for both notes and beats on a given loop.  Be aware the notes and beats are independent.  So, if you are playing a standard melody or repeating pattern this way there should be the same number of entries in the notes and beats sets.  

**/loop0 inst(piano) notes([e3,g3,a3,g3]) random beats(1)** - the keyword random is associated with notes and instructs the algoraver to play the notes in the set, but, play them randomly and not in order.  Version 0 does note have an equivalent function for beats.  The beats sets currently play only in a ring(i.e. sequentially).

**/loop0 inst(piano) scale(e3, minor_pentatonic) beats(1)** - you can identify a scale instead of individually defining notes for a set.  What scale does is behind the scenes built a notes set.  The minor pentatonic scale is the base note, go up 3 steps, go up 2 steps, go up 2 steps, go up 3 steps.  The first entry identifies the base note.  So, scale(e3, minor_pentatonic) would mean that it would build the notes set by first using the e3 as the first entry, go up 3 steps and use g3 as the second entry, go up 2 steps and use a3 as the third entry, go up 2 steps and use b3 as the fourth entry, go up 3 notes and use d4 as the fifth entry.  So the resulting notes set would be [e3,g3,a3,b3,d4].  Scales by default play sequentially, but, you can also use the random option on scales, just like regular notes sets.

**/loop0 inst(piano) scale(e3, minor_pentatonic) octaves(2) beats(1)** - works the same way as the above example, except it repeats the process for two more octaves.  So, the resulting notes set generated would be [e3,g3,a3,b3,d4,e4,g4,a4,b4,d5,e5,g5,a5,b5,d6].  Again, a notes set extended by octaves can be played sequentially or randomly.

**/loop0 inst(piano) chord(c3, chdmajor7) beats(1)** - in addition to playing single notes, you can ask algoraver to play chords (multiple notes).  This means it basically constructs a notes set behind the scenes, but, rather than playing the notes individually it plays them all at the same time.  This example, would play a C major seventh chord (awfully pretty chord) which is notes c3, e3, g3, b3, e4.  The chord structure can be played also as a scale.  So, for example scale(c3, chdmajor7) would play this same notes set, but, it would play the notes individually (sequentially or random).

**/loop0 stop** - stops the loop0 from playing after it completes it's loop.






