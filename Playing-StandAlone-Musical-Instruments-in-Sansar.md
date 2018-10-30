## Playing an Instrument

To play an instrument, walk up to the instrument and bump it.  This starts the scripts.  You can play all the instruments in one of three ways:
* The first is to use the PC keyboard.  Notes have been mapped to the top number row and the keypad for 20 notes you can play.  In addition you can hold down the shift key and play these 20 notes for a total of 40 notes.  
* The second way is in desktop mode to hover the mouse over the instrument and click.  It will play different notes based on which part of the musical instrument you click.  If you click on the lower keys of a piano it will play lower notes or if you play on the higher notes of the piano it will play the higher notes.
* The third way is in VR.  You hover over the musical instrument and click the trigger to interact with the instrument.

###  Changing the Instrument

If an instrument has more than one "voice or patch" you can change the instrument in one of two ways:
* The first is to click on the menu attached to the instrument that has the names of the voices/patches you can change to.  Click on the one you want to select it and change how the instrument sounds.
* The second is to use the chat window with the /inst command.  The syntax for changing the instrument is **/inst(jazzorgan)** to change from the Rock Organ to the Percussive/Jazz Organ.  To change it back to the Rock Organ it is **/inst(b3)**.  

### Changing PC Keyboard to Music Notes/Scales/Chords

The Stand Alone Instruments are played using the PC Keyboard.  The top row of numbers 1 to 0, the keypad numbers 0 - 9, the Shift Key plus the top row numbers 1 to 0 and the Shift Key plus the keypad numbers 0 to 9.  This means that you can play up to 40 notes using the PC keyboard.  How the PC Keyboard is mapped to the notes is controlled by the **scale** and the **octaves** options of the **/jam** command.  The **scale** option has two parts.  The first part is the base note.  This would be the note (i.e. c, d, eb, etc) and the octave (1, 2, 3, etc) of the base note.  For example, c3 would mean the third C note on the standard 88 key piano keyboard.  

The second part of the scale option is the scale to use.  There are dozens of scales to use which our documented in this wiki.  When you first enter the trigger volume the scale is set to the "chromatic" scale which means every 12 notes of the octave.  If you change the scale you are selecting a subset of every note.  For example, the if you chose the major scale it would only choose 7 notes in the octave (i.e. the white piano keys in the key of C).  The reason you do this is to make it easier to jam along with songs.  Selecting the right scale or chord means that any PC key you press will be in tune with the song (never play a wrong note in solo again).  

An example of setting up to play along with a blues tune would be selecting the major_pentatonic scale.

**/scale(c3, major_pentatonic)**

The last option to set when changing the instrument is the octaves option.  It is defaulted to 1 octave.  The octaves option tells the stand alone instruments how many times to repeat the scale to higher sounding notes.  For example, the major pentatonic scale only maps the five notes per ocatve to the PC keyboard.  This means that you would only hear a note play if you pressed the 1 through 5 pc keys on the upper row.  If you pressed the 6 key there is no sound.  If you set octaves to 2 and you pressed the 6 key on the pc keyboard you would hear the same note as the 1 key except it would be an octave higher.  

