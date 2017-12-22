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
* beats() - identifies how much time to wait in beats until replaying the sample in the loop.  You can play a single beat for each note with the beats(1) command to play a note or note from a note set every beat.  If it was 4/4 time the command beats(1) would represent a quarter note, beats(2) would be a half note, beats(0.5) would be an eighth note, etc.  Multibeat patterns can also be played using a set.  For example, /loop sample(bd_haus) beats([1,0.5,0.5] would play the bass drum, wait a quarter note, play it again, wait an eighth note, play it again, wait an eighth note, and the start the sequence over again of playing 1/4, 1/8, 1/8. 
* vol() - change in relative volume of the sample playing.
* pitch() - changes the pitch of the sample playing up or down in semitones (i.e. musical notes).
* rate() - changes the pitch of the sample being played by a percentage.  For example, rate(-10) would play the sample 10% slower.  You can also use simple ratios, such as (110/95) to for example to change a sample that was recorded at 95 bpm to match another sample that was recorded at 110 bpm.
* sync() - syncs this loop with another loop.  Which means that the current loop would not start until the loop it was synced with was at the top or beginning of playing it's loop.  This means that they would be in sync initially.  /loop4 sample(bd_haus) beats(1) sync(loop0) would mean this loop4 would not start until loop0 was beginning its playing of it's loop.

### Instrument Commands
* inst() - identifies the instrument to play.  The instruments are loaded using Instrument Packs which is also discussed later.
* notes() - is paired with instrument and identifies which note to play.  The notes are identified by the note and the octave.  notes(e3) means to play the e note on the 3rd octave.  For reference, middle C will be C4 being the 4th C on a 88 note piano.  You can play a single note during a loop like notes(g4).  You can play a set of notes with the command notes([g4,a4,c5,a4]) before the loop repeats.  Notes will normally play in a ring during the loop meaning it will play the first note, then the second note, then the third note etc.
* random - is an option associated with notes.  If you identify random it does not play the notes in the sequential ring pattern, but, plays one of the notes from the set randomly every time through the loop.
* beats() - identifies how much time to wait in beats until replaying the sample in the loop.  You can play a single beat for each note with the beats(1) command to play a note or note from a note set every beat.  If it was 4/4 time the command beats(1) would represent a quarter note, beats(2) would be a half note, beats(0.5) would be an eighth note, etc.  Multibeat patterns can also be played using a set.  For example, /loop4 inst(piano) notes([e4,g4,a4]) beats([1,0.5,0.5}) would play note e4, wait 1/4 beat, play note g4, wait 1/8 beat, play a4, wait 1/8 beat and then repeat the loop.  In this way, rudimentary melodies or bass patterns can be coded using Algoraver.
* scale() - plays all the notes in a given scale instead of having to enter them using a note set as shown earlier.  For example, scale(c4, major) would play all 8 notes of the major C scale starting at C4.  scale(eb3, minor_pentatonic) would play the five notes in the eb3 minor pentatonic scale. They could be played in a ring (sequentially) or randomly.  There are dozens of scales available.
* octaves() - is used in conjunction with note sets and scales.  It allows you to extend the set or scale beyond a single octave.  For example, /loop3 inst(piano) notes([e4,g4,a4]) octaves(1) beats(1) would play e4, g4, a4, e5, g5, a5 before repeating the loop.  It can be also used with scales.  Both ring and random options also work with octaves.  So, /loop5 inst(saw) scale(e4, blues_minor) octaves(3) random beat(0.25) would play the blues scale over 3 octaves randomly every sixteenth note.  In other words, you'd be jammin!
* chord() - plays an entire chord on the instrument.  For example, /loop6 chord(c4, chd9) beats(2) would play a C9 chord every half note.
* vol() - change in relative volume of the sample playing.
* pitch() - changes the pitch of the sample playing up or down in semitones (i.e. musical notes).
* rate() - changes the pitch of the sample being played by a percentage.  For example, rate(-10) would play the sample 10% slower.  You can also use simple ratios, such as (110/95) to for example to change a sample that was recorded at 95 bpm to match another sample that was recorded at 110 bpm.
* sync() - syncs this loop with another loop.  Which means that the current loop would not start until the loop it was synced with was at the top or beginning of playing it's loop.  This means that they would be in sync initially.  /loop3 inst(piano) notes([e4,g4,a4]) beats(1) sync(loop0) would mean this loop3 would not start until loop0 was beginning its playing of it's loop.