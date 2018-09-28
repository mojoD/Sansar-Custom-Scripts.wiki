The Timed Slide Show Script is used to play slides that have delays between the slides.  For example, it could play slide 1, wait 5 seconds, play slide 2, wait 10 seconds, play slide 9, wait 1 second, etc.  You can change the order of the slides to be played and the delay after each slide.  It has the ability to play 20 slides.  You put the graphics/textures you want to use on the slide by putting the SlideShowPlayer mesh into the scene and then changing the materials to the textures you want by choosing them from your computer.  You can sync it to music by adding a simple sound script and using the same starting event to start both the Slide Show Script and the Simple Sound Script.  This makes it fairly easy to set up a Karaoke player.  

![](https://github.com/mojoD/Sansar/blob/master/images/Slide1.PNG)

### Loading Materials

You change the slides you want to show by changing the textures once the Slide Show Player has been placed in a scene.

* **Step1** - After placing the Slide Show Player in the Scene, right click the Slide Show Player in the scene objects.  Select the Materials option on the selection menu.  This will bring up the Materials Settings.

![](https://github.com/mojoD/Sansar/blob/master/images/Slide2.PNG)

* **Step2** - choose the slide texture you want to change.  Scroll down on the drop down selection menu and choose "Custom Texture File" and hit enter. 
![](https://github.com/mojoD/Sansar/blob/master/images/Slide3.PNG)

* **Step3** - Change the Albedo Map by selecting browse button.  This will bring up a Windows File Select Dialog for Textures to upload from your PC.

![](https://github.com/mojoD/Sansar/blob/master/images/Slide4.PNG)

* **Step4** - Select the Texture file you want to load into the Slide you are working on.  For best results, your texture should be a PNG file, with dimensions that are divisible by 4.  Also, the screen is a 4:3 ratio.  So, if your width should 1/3 bigger than your height.  Typical 4:3 settings are 640 X 480, 1280 X 960, etc.

![](https://github.com/mojoD/Sansar/blob/master/images/Slide5.PNG)

* **Step5** - After you have chosen your file it will be added to the Materials Settings.  You can change any of the other maps at this time as well.  

![](https://github.com/mojoD/Sansar/blob/master/images/Slide6.PNG)

* **Step6** - After selecting your file it will 

![](https://github.com/mojoD/Sansar/blob/master/images/Slide7.PNG)

### Configure Simple Collision Script in Trigger Volume

![](https://github.com/mojoD/Sansar/blob/master/images/Slide8.PNG)

### Configure Timed Slide Show Script in Slide Show Player

![](https://github.com/mojoD/Sansar/blob/master/images/Slide9.PNG)

### Configure Simple Sound in Slide Show Player

![](https://github.com/mojoD/Sansar/blob/master/images/Slide10.PNG)