## Get Instrument From Store

![](https://github.com/mojoD/Sansar/blob/master/images/Buy%203d%20Model%20of%20Instrument.png)


## Get Link in Store Listing to Get Zip File of Samples & Scripts from Dropbox

![](https://github.com/mojoD/Sansar/blob/master/images/Get%20Link%20for%20Samples%20and%20Scripts%20in%20Dropbox.png)


## In Dropbox Download Zip File

![](https://github.com/mojoD/Sansar/blob/master/images/Get%20Sample%20Pack%20Zip%20File%20from%20Dropbox.png)


## Unzip Samples

![](https://github.com/mojoD/Sansar/blob/master/images/Extract%20from%20Zip%20File.png)


## Upload Samples to Sansar

![](https://github.com/mojoD/Sansar/blob/master/images/upload%20audio%20files%20(samples)%20to%20Sansar%20from%20Sample%20Pack.png)


## Upload Scripts to Sansar

![](https://github.com/mojoD/Sansar/blob/master/images/upload%20c%23%20script%20files%20to%20Sansar%20from%20Sample%20Pack.png)


## Place Instrument in Experience

![](https://github.com/mojoD/Sansar/blob/master/images/Place%20object%20in%20Experience.png)


## Create Trigger Volume

![](https://github.com/mojoD/Sansar/blob/master/images/Create%20Trigger%20Volume.png)

## Add Stand Alone Instrument Script to Trigger Volume and Configure It

![](https://github.com/mojoD/Sansar/blob/master/images/ConfigureStandAloneInstrument.png)

The scale option takes two arguments.  The first is the base note of the scale/chord you are selecting.  In this example it is c2 which means it selecting the second c on a piano keyboard as the starting note.  The second argument is the scale or chord.  In this example it is the chromatic scale (which is the 12 notes of the chromatic scale) per octave.  There are many prebuilt scales and chords that you can use as the second parameter in the scale option.  They are documented [here](https://github.com/mojoD/Sansar/wiki/Scales-and-Chords).

The next option is the name of the instrument/voice to use.  This is the name of the instrument in the sample pack.  In this case it is piano.  The instruments that you put in the parenthesis next to inst (i.e. piano in the example) are documented [here](https://github.com/mojoD/Sansar/wiki/Available-Instruments).

The last option is a welcome message that will be displayed in chat when the person enters the trigger volume to play the stand alone instrument.  

## Add Sample Pack Scripts to Trigger Volume and Configure Them

![](https://github.com/mojoD/Sansar/blob/master/images/ConfigureSamplePackforStandAloneInstrument.png)

You use the CustomSamplePack28.cs script for all instances of the Sample Packs associated with the StandAlone Instrument.  The sample packs needed for each instrument (i.e. piano) are:  [Sample Pack Contents](https://github.com/mojoD/Sansar/wiki/Available-Sample-Packs-and-Samples)


# Playing the Stand Alone Music Instrument

Save and build the experience.  To play the instrument just enter the area you placed the trigger volume, give it a few seconds to load the samples and then hit the number keys across the top of the PC key board (1 through 0) and the keypad numbers.  This will give you 20 keys to play.  Add a shift to those keys to get the next higher 20 notes of the instruments.  

# Change the Instrument Playing

If you have loaded more than one sample pack, this means that you have different instruments/voices loaded for the Stand Alone Instrument.  For example, the Moog Synthesizer has at least two sample packs loaded which represent a saw wave and a square wave.  The instrument names are saw and square.  Let's say you have set up the StandAlone Instrument to be "saw". You can change the instrument that is being played to the square wave instrument by going to the chat window and typing:

/inst(square)


By default it is set to the chromatic scale meaning the black and white keys of the piano.  You can change this to map to various scales for making playing easier (i.e. never hit a wrong note).

To change the key for the notes to be played when hitting the numbers on your PC keyboard use the following command in the chat window:

## /jam inst(piano) scale(c2, minor_pentatonic) octaves(4)

### The instruments that you put in the parenthesis next to inst (i.e. piano in the example) are documented [here](https://github.com/mojoD/Sansar/wiki/Available-Instruments).

The scale option takes two arguments.  The first is the base note of the scale/chord you are selecting.  In this example it is c2 which means it selecting the second c on a piano keyboard as the starting note.  The second argument is the scale or chord.  In this example it is the minor_pentatonic scale (which is 5 notes instead of the 12 notes of the chromatic scale) per octave.  The last option is octaves.  This is now many octaves to assign notes to the PC keyboard.  In this example, this is 4.  That means that the PC keyboard will assign the 5 notes per octave starting at C2 for 20 (5 X 4) notes across the PC numbers on the top of the keyboard and the num pad key.  

### There are many prebuilt scales and chords that you can use as the second parameter in the scale option.  They are documented [here](https://github.com/mojoD/Sansar/wiki/Scales-and-Chords).


