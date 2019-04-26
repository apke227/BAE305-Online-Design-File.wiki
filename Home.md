# Online Design File

## By: Greta Phillips, Alyssa Kelly, and Collin O'Donnell

### Summary
The purpose of this project was to use engineering methods to demonstrate an innovative use of electronics, sensors and controls and ultimately construct a functional system. In this context, a functional system is defined as an electronic system that collects an input through a sensing device, processes the input signal and delivers a variable output. The functional system implemented was a scale replica of the popular iPhone game "Flappy Bird". In this once popular App Store game, the goal is to navigate a bird through a series of moving pillars by tapping the screen to keep the bird in the air and preventing the effects of gravity. This replica was created utilizing a TFT touch screen compatible with an Arduino board, and the Arduino program itself. The replica game possesses the animated bird, moving green pillars, as well as a way to keep track of score.   

### Materials
* Arduino Mega 2560
* TFT_320QVT_9341 Touchscreen
* TFT LCD Shield v2.0
* Arduino
* Micro-USB Cable
* UTFT Library for Arduino 
* URT Touch Library for Arduino 
* .jpg image of desired bird, converted to a .csv 

### Assembly Procedures
1. Aquire the needed materials (figure 1)
2. Place the shield over the Arduino so the pin numbers line up and then push into place 
3. Place the touch screen over the shield and line it up with the pin numbers and again push into place
   - A final side view picture is displayed in figure 2
4. Plug the micro USB cable into to Arduino and then into the computer

_figure 1_
![3 parts](https://github.com/apke227/BAE305-Online-Design-File/blob/master/file-2.jpeg)
_figure 2_
![side view](https://github.com/apke227/BAE305-Online-Design-File/blob/master/file1.jpeg)

5. Download the UTFT and URT touch libraries from Rinky Dink Electronics. These libraries allow for specific control of the TFT touch screen.
6. Download the converted .jpg image of the desired bird
6. Open Arduino and add the downloaded UTFT and UTRTouch libraries, the downloaded .csv file of the bird, as well as the Arduino sponsored EEPROM library to the script.
7. Initialize communications with the touch screen and Arduino itself as shown in figure 3.

_figure 3_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Code%201.png)

8. Create a function to convert the .csv file of the bird into a bitmap to be displayed on the touch screen, and create blue rectangles directly above and below the bird to match the background by converting all other pixels directly above and below the bird to blue, as seen in figure 4.

_figure 4_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Code%20Draw%20Bird.png)

9. Create a function to initiate the game, and color in both the pillars and the blue sky background, as seen in figure 5. This function utilizes commands synchronized with the UTFT screen library to control the red, blue, and green bits of the screen as well as pixel position to display text and color.

_figure 5_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Code%20Background%20and%20Pillars.png)

10. Utilize the UTR library, in combination with Boolean logic, to control the touch aspect of the touch screen, which can be seen in figure 6. 
11. Adjust the gravitation effect by changing the fall rate, which can be seen in figure 6.
12. Use the EEPROM library to keep track of, and increase score as the bird moves through the pillars, which can be seen in figure 6.
13. Use data collected from steps 10-12 to incrementally increase the speed of the bird bitmap after successfully completing every 5 pillars, as seen in figure 6.

_figure 6_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Code%20Main.png)

14. Utilize commands from all three libraries to create a game over function that restarts the game after the bird hits an obstruction. Clear the screen by setting the red, green, and blue bytes to black, and the font byte colors to white. Display the words "Game Over" in the center of the screen, and initialize a two second long countdown until the initiating loop resets. This can be seen in figure 7.

_figure 7_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Code%20Game%20Over.png)

 
### Test Equipment 
* Arduino IDE
* UTFT Touch Screen Calibration Arduino Code
* Timer

### Test Procedure
In order to test the functionality of the game, various tests were conducted. 

#### Test 1: 
The functionality of the touch screen was examined through the process of calibration. A calibration file was provided along with the UTFT Touch screen to check that all pixels and bits were functioning correctly. This process consisted of downloading the calibration code to the Arduino board and checking the display for full range of color functionality. The calibration code displayed several different colored bytes to each pixel along the screen. Results of this calibration are shown in figure 8.

#### Test 2:
The gravitational effect of the bird was explored by testing various values for the falling rate and the response time of the bird to fall from its position in the middle of the screen, to the ground, and cause the game to reset. The integer value of the falling rate was compared to the time, in seconds, it took for the screen to respond and restart. Results are shown in figure 9. 

#### Test 3: 
A test was performed to alter the .jpg image of the bird. This was conducted by finding an alternative bird image, converting the bird image into a .csv file, uploading that file to Arduino, and integrating it's bitmap into the code.


### Test Results
_figure 8_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Calibration.jpg)

The results of test 1 are displayed in figure 8. The calibration of the screen resulted in several different byte colors cascading across the screen. Each color byte was supposed to pass over each screen pixel over a certain period of time. The screen was calibrated incorrectly if certain colors left voids along any pixels. To correct this error, a separate debugger Arduino code could be run on the TFT screen to attepmpt to correct these pixel gaps. Once all gaps could display values between 0 and 255, the screen was calibrated. 

_figure 9_
![](https://github.com/apke227/BAE305-Online-Design-File/blob/master/Test%202.png)

The results of test 2 are displayed in figure 9. The variation of the gravitational effect of the bird was dependent on the alteration of bird velocity, which could be seen
figure 3, the moving rate of pillars, which can be seen in figure 6, as well as time. As pillar velocity increased with the amount of successfully avoided obstacles completed, the value of imitated gravitational acceleration could not be directly derived and scaled from calculations. Experimental values were required. By using a mean bird velocity of 5, and a minimum pillar velocity, assuming most beginners would not be able to pass enough obstacles for the increase in velocity of the pillars to be significant, experiments were conducted to observe the time it took (in seconds) for the bird to hit the ground and cause the game to restart at various values of the variable "Falling Rate" in order to maximize the effects of gravity without distorting the image of the bird on the touch screen. 

The results of test 3 were unsuccessful. Attempting to change the .jpg of the bird proved to be a more diffucult task than anticipated. Several of the .jpg images were too large and unable to be compressed to a small enough size for the Arduino to be able to process. Others could be compressed, but not converted to .csv files. Finally, a very few were able to be compressed and converted, but did not meet the specifications of the bitmap pattern encoded in the UTFT library. Ultimately, after several failed attempts, the results of testing to change the image of the bird were deemed a failure and could not be incorporated into the final product of the project.   

A fully functioning demonstration of the final product are shown below.

Click on the picture to watch the video of Flappy Bird.
[![](http://img.youtube.com/vi/uzfRr4QSvyc/0.jpg)](http://www.youtube.com/watch?v=uzfRr4QSvyc "Flappy Bird")

### Discussion
The capabilities of the system include responding when the screen is tapped, moving the bitmap file of the bird across the screen, a changing of the the velocity of the pillars with the successful completion of avoiding 5 obstacles, a customize able  pillar and background color, the ability to change the gravitational falling rate of the bird, the ability to change the velocity of the bird and pillars, as well as the ability to keep track of score and store the highest score internally. 

This design can function while connected via micro USB to any power source as long as the last version of the game code is uploaded onto the Arduino board. The power source can be a computer, wall charger, portable charger, or anything with a USB connection.

This design does not function 100% as intended. The lack of bird customization is a major drawback of the system. In terms of game functionality, the movement of the bird and pillars are as desired. However, the lag time present on the TFT touch screen is greater than the lag time on an iphone, the system the origional flappy bird game was designed for, making the graphics and movements slightly choppy. Another drawback of this design is that it requires the attachment of a Micro USB to play. It does not contain an internal power source and therefore is not wireless and not as entirely portable as desired.

The major limitations of this project was the lack of customization of the bird, the requirement of the Micro USB for functionality, as well as the unpredictability of Arduino. Several trial runs of the code after slight modifications resulted in an inability to compile, or a string output error previously not present. As a result, the entire program had to be restarted and the COM port forgotten and re selected. Tge unpredictability of Arduino could be considered a major drawback when looking to make updates or modifications to the code. 

A minor limitation of the system is a small error in the EEPROM Library that keeps track of and stores the highest score in the Arduino system. The high score does not reset after a new one is schieved, it is displaying the maximum possible score rather than the maximum score achieved.

A competent engineer could build on this project by attaching a power source to the Arduino. This idea was discussed within the group, however, the project timeline did not allow for the implementation of this idea. By adding a power source, the flappy bird game could be played anywhere without a laptop or outlet. This power source could be batteries or a rechargeable battery like those used in common devices, like phones. This would make the game even more portable and accessible than how it was initially designed, and therefore more desirable. Another modification that could be made is adding sound to the game. To add sound,  a small piezo speaker could be attached to the Arduino with an additional circuit, and the code could also be modified to play a sound on command to reflect this addition. A sound effect that could be added is a flapping sound as the screen is touched to make the bird fly up. 