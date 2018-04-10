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

