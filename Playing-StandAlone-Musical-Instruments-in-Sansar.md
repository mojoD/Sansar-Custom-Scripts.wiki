## The /jam command

The primary way that you communicate with the Stand Alone Instrument Scripts is through the Sansar Chat Window.  There is only one command to learn and that is the "/jam" command.  The **/jam** command controls the instrument/samples being used, the mapping of PC keyboard to musical notes, the volume and the panning of the instrument being played.  

### Basic Relationship of Scripts in the Trigger Volume

When you set up a Stand Alone Musical Instrument you must put at least two scripts in the Trigger Volume.  The first script you put in the Trigger Volume is the Sample Pack Script for the Instrument.  For example, PianoSamplePack1.cs.  

The sample pack is configured by identifying the samples/audio files to use.  For example for the piano, you load nine samples.  

![](https://github.com/mojoD/Sansar/blob/master/images/PianoSamplePack1.png)

The sample pack program then maps these samples to notes on the scale, by mapping each logical music note to a sample and a pitch offset.  For example, the C3 note (the third C on a normal 88 key piano) would be mapped to the BrightPianoC3 audio file with a pitch offset of 0, a D3 would be mapped to the BrightPianoC3 audio file with a pitch offset of 2, etc.

The second script in the Trigger Volume is the Stand Alone Musical Instrument, like StandAlonePiano.cs which requires no configuration.  It is hard coded to at least one Sample Pack Script.  For example the StandAlonePiano is hard coded to expect the PianoSamplePack1 Sample Pack.  This means that if both scripts are not in the Trigger Volume, it will not work.

###  Changing the Instrument

In many cases, the Stand Alone Instrument was intended to have more than one set of sounds associated with them.  For example, the StandAloneOrgan.cs script, was intended to have a Rock Organ, Church Organ and Percussive/Jazz Organ available to it.  Therefore you would have 3 Sample Pack scripts and the Stand Alone Instrument Script in the Trigger Volume.  Initially the StandAloneOrgan script is set to play the Rock (B3) Organ.  But, you can change the instrument to play either Church Organ or the Percussive Organ using the /jam commmand in the chat window.

The syntax for changing the instrument is **/jam inst(jazzorgan)** to change from the Rock Organ to the Percussive/Jazz Organ.  To change it back to the Rock Organ it is **/jam inst(b3)**.  The sample packs that are intended for the stand alone instrument are written to the chat window when you first enter the trigger volume.

![](https://github.com/mojoD/Sansar/blob/master/images/chatmessage.png)

### Changing PC Keyboard to Music Notes/Scales/Chords

The Stand Alone Instruments are played using the PC Keyboard.  The top row of numbers 1 to 0, the keypad numbers 0 - 9, the Shift Key plus the top row numbers 1 to 0 and the Shift Key plus the keypad numbers 0 to 9.  This means that you can play up to 40 notes using the PC keyboard.  How the PC Keyboard is mapped to the notes is controlled by the **scale** and the **octaves** options of the **/jam** command.  The **scale** option has two parts.  The first part is the base note.  This would be the note (i.e. c, d, eb, etc) and the octave (1, 2, 3, etc) of the base note.  For example, c3 would mean the third C note on the standard 88 key piano keyboard.  

The second part of the scale option is the scale to use.  There are dozens of scales to use which our documented in this wiki.  When you first enter the trigger volume the scale is set to the "chromatic" scale which means every 12 notes of the octave.  If you change the scale you are selecting a subset of every note.  For example, the if you chose the major scale it would only choose 7 notes in the octave (i.e. the white piano keys in the key of C).  The reason you do this is to make it easier to jam along with songs.  Selecting the right scale or chord means that any PC key you press will be in tune with the song (never play a wrong note in solo again).  

An example of setting up to play along with a blues tune would be selecting the major_pentatonic scale.

**/jam inst(jazzorgan) scale(c3, major_pentatonic)**

The last option to set when changing the instrument is the octaves option.  It is defaulted to 1 octave.  The octaves option tells the stand alone instruments how many times to repeat the scale to higher sounding notes.  For example, the major pentatonic scale only maps the five notes per ocatve to the PC keyboard.  This means that you would only hear a note play if you pressed the 1 through 5 pc keys on the upper row.  If you pressed the 6 key there is no sound.  If you set octaves to 2 and you pressed the 6 key on the pc keyboard you would hear the same note as the 1 key except it would be an octave higher.  

An example of full, properly configured jam command therefore would be:

**/jam inst(jazzorgan) scale(c3, major_pentatonic) octaves(3)**

### Volume and Pan Commands 

**vol()** - change in relative volume in decibel of the sample playing.  For example, vol(1) would change the volume higher by 1 decibel.

**pan** - change the relative direction of the instrument.  The values are from -10 to 10.  For example, pan(-10) would move the sound to the far left of the instrument.

An example of the /jam command with volume and pan commands.

**/jam inst(jazzorgan) scale(c3, major_pentatonic) octaves(3) vol(3) pan(-3)**

