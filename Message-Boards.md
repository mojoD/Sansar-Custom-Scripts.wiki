The Message Boards are associated with the Letter Scripts and allows people to preconfigure messages or dynamically update them using chat commands.    

## Videos:

* [Video of Karaoke using Timed Slide Show Script](https://www.youtube.com/watch?v=F7UjviTiLGU&t=25s)
* [Video of How To Set Up Timed Slide Show](https://www.youtube.com/watch?v=SIYd5Hf43tQ&t=3s)

## Message Boards

Message Boards come in all sizes.  You can make use of them in scoreboards, game shows, big message boards and small shout out DJ boards.  A number of preconfigured boards are available on the Sansar Store, but, this wiki will show you how customize and configure you own Message Board using the Letters3 animated mesh and the Message Board Script. 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/MessageBoard0.png)

Message Boards have two main components.  The Scripted Animated Mesh Letters and the Message Board Script which controls what is displayed using the letters.  If you look at a Message Board in Scene Objects you can there is a Board Mesh (Board2Line in this example) and a number of Letter Meshes that have the naming convention like R1C1 which means Row 1 Column 1 on the board.  For example, the 5th letter on the second line would be named R2C5.  This is only a convention to keep track of what is what letter and in reality could be named anything.  Each Letter Mesh has a script called Letters2 that control an animation that will bring the correct letter mesh to the front of the animated mesh.  

The letter script gets which letter it should change to through a simple message that can be sent a number of ways.  There is a general purpose script called Custom Message Board that allows you to configure messages/phrases that can be called using a key word (like Message1, or Song1, etc) in chat,  It can also be changed dynamically through the use of a command like /Line1 Hello which would send the world Hello to the first line.

You set up the Custom Message Board to have you own unique keywords that it will respond to from / chat commands.  The example above is configured as follows:

**Board Type** - this is unique to the application of the script.  Initially, the "Text" Board type refers to the general message board shown in the videos.  Also, the script has a "WOF" board type that is a prototype for a Wheel of Fortune like board game.  If you were to extend the code to you own logic you would set up a new Board Type, but, for now use "Text",

**Message Event** - this field identifies the key word that will be used in chat to call the preconfigured messages (Message1 Text thru Message9 Text) to display.  In the example, the keyword "Song" is used.  So, in Chat if you typed /Song1 it would display the message that had been configured in the Message1 Text configured strings.

    