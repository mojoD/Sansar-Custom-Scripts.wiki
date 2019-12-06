This Random Prize Giver was built for events in order to randomly give prizes to avatars from a list of store items to be given as prizes.

## Videos:

* [Using Random Prize Giver Video](https://www.youtube.com/watch?v=mBWrI4alQwU)

## Random Prize Giver Functionality

The use case for the Random Prize Giver is you are having an event and you want to give out prizes from the Store to Avatars by randomly selecting the Avatar and randomly selecting the item on the store to offer to them to put into their inventory.  To use this script you place it in an object and then have to configure it.  The first thing to configure is the prizes which are items that are on the store.  These items can be listed or unlisted on the store.  You can load up to 30 prizes that will be randomly selected.  There are two lists Prizes1To20 and Prizes21To30.  You use the store GUID which you can find in the URL of your item in the store.  I have loaded 5 prizes to select from in the following configuration.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/RandomPrizeGiver.png)

You also need to configure Detection Range.  In this example, it is configured to 100 meters.  This means that it will look 100 meters in all directions from the object that this script was dropped in and find all the avatars within range and use this as the list of avatars in order to pick a winner from.  

The last thing to configure is the Random Prize Event.  This is the event the script is listening for to pick a random avatar winner to award a random prize to.  In this example, it is the wore "Winner".  An easy way to do this is to use the Trigger Multiple Chat Commands script which could be dropped into any object and configure it for the word "Winner".  Then 

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/TriggerMulitple.png)

Then if you type the word /Winner in the chat window it will execute this script and give a random prize to a random avatar.

![](https://github.com/mojoD/Sansar-Custom-Scripts/blob/master/images/GivePrize.png)

