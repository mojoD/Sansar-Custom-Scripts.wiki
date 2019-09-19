The Message Boards are associated with the Letter Scripts and allows people to preconfigure messages or dynamically update them using chat commands.    

## Videos:

* [Video of Message Board Configured for DJ Events](https://www.youtube.com/watch?v=qiKcYsRQWD0)
* [Video of Wheel of Fortune Prototype using Message Board](https://www.youtube.com/watch?v=SZa5iEsvsno)

## Message Boards

Message Boards come in all sizes.  You can make use of them in scoreboards, game shows, big message boards and small shout out DJ boards.  A number of preconfigured boards are available on the Sansar Store, but, this wiki will show you how customize and configure you own Message Board using the Letters3 animated mesh and the Message Board Script. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard0.png)

Message Boards have two main components.  The Scripted Animated Mesh Letters and the Message Board Script which controls what is displayed using the letters.  If you look at a Message Board in Scene Objects you can there is a Board Mesh (Board2Line in this example) and a number of Letter Meshes that have the naming convention like R1C1 which means Row 1 Column 1 on the board.  For example, the 5th letter on the second line would be named R2C5.  This is only a convention to keep track of what is what letter and in reality could be named anything.  Each Letter Mesh has a script called Letters2 that control an animation that will bring the correct letter mesh to the front of the animated mesh.  

The letter script gets which letter it should change to through a simple message that can be sent a number of ways.  There is a general purpose script called Custom Message Board (which is usually attached to the Board Mesh) that allows you to configure messages/phrases that can be called using a key word (like Message1, or Song1, etc) in chat,  It can also be changed dynamically through the use of a command like /Line1 Hello which would send the world Hello to the first line.

You set up the Custom Message Board to have you own unique keywords that it will respond to from slash "/" chat commands.  The example above is configured as follows:

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard1.png)

**Board Type** - this is unique to the application of the script.  Initially, the "Text" Board type refers to the general message board shown in the videos.  Also, the script has a "WOF" board type that is a prototype for a Wheel of Fortune like board game.  If you were to extend the code to you own logic you would set up a new Board Type, but, for now use "Text",

**Message Event** - this field identifies the key word that will be used in chat to call the preconfigured messages (Message1 Text thru Message9 Text) to display.  In the example, the keyword "Song" is used.  So, in Chat if you typed **/Song1** it would display the message that had been configured in the Message1 Text configured list of strings.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard3.png)

**Row Name** - This is the keyword name that will be used to dynamically update the board from a chat command.  In this example, the key word "Line" is used.  So, if you were in chat and typed /Line1 Hello and then typed /Line2 World, the Two Line Shoutout Board would change and have the word **Hello** on the first line and **World** on the second line. 

**Board Rows** - the number of rows on the board.  In this example, it is configured for a two row Shout Out and DJ Song Artist & Title Message Board.  But, any number of rows are available on a custom board.

**Board Columns** - the number of columns or letters on each row on the board.  Every row must have the same number of letters.  It his example, there are 25 letters for each row of the board.

**Center Text** - if set to true this will center the text you type in chat within the rows.

**Space is Black** - if the message board is using a white background letter this controls the space between words.  If it is set to true this means that the letter space in between words on a row will be filled with a black space instead of a white space.

**Message1 Text** - this is an array of strings to be used by the Message Board when it hears a Message Event.  In this example, if **/Song1** was typed in Chat, then the first Row would have "Daft Punk" and the second Row would have "Something About Us".  There are 9 Messages that can be preconfigured.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard3.png)

**Match Sound** - this is used for the prototype Wheel of Fortune game that is included in the script.

**Miss Sound** - this is used for the prototype Wheel of Fortune game that is included in the script.

**Valid User List** - this script can be set to respond to all chat commands (ALL) or only to chat commands from a list of Avatar names.

**Note** - also shown is another script called TriggerMultipleChatCommands that you can get from the gotMojo Sansar Store for free.  It enables that chat commands sent with the slash "/" command are turned into simple script messages with the same name.  In this example, Song1 through Song Song9 have been set up because the configured Message Event that the Message Board Script is listening for is Song1 through Song9.  You can send these simple messages many other ways that you can set up, but, for convenience it comes preconfigured to listen for chat commands using the TriggerMultipleChatCommands script. 
 
## Letters

Each Letter on the Message board is configured too listen to specific row and column numbers.  For a given phrase, a message is sent for each letter that has the row, column and letter to display.  Therefore, the letter script has to be configured to identify what line and column it has in the message board. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard2.png)

In this example, this is the first letter on the first row of the scoreboard.  It is configured to listen to "Line1" and Letter Position "0".  The letter position is a zero based array so it will be one less than the column number.  So, as another example, the second row, fifth letter would be configured for Letter Event - "Line2" and Letter Position - "4" (i.e. 1 less than 5).   