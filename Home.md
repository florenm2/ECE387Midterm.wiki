#Flash Frames
##Mary Floren, 3/11/16

I bought a pair of RGB Shades and altered them to respond to music!

Video Clips of the glasses in action can be found at these links.  
https://youtu.be/sk2wwgkvWjA  
https://youtu.be/VhTfJnbv22w  
https://youtu.be/_OBXDdexKuk

##Navigating this GitHub Project
My final code is in the "master" branch. The original RGB Shades code is in the branch titled OriginalRGBShades and the original Audio Sensor code is in the branch titled OriginalAudioFiles. 

##Steps
I began by ordering the RGB Shades and learning how they work: playing around with the buttons, reading up on functionality, learning how to use the Arduino IDE to program the glasses.

I then ordered the Audio Sensor. Many audio sensors can be used for this project, I decided on the Shades Audio Sensor because they had the most documentation with these RGB Shades.

When the sensor came, I soldered the sensor to the I/O pins of the RGB Shades circuit. 

Then, I began to code. As you can see from the coding files, the code is an edited version of code I found in online documentation. The documentation is included in this project documentation and can also be found [here](http://docs.macetech.com/doku.php/shades_audio_sensor). I edited certain effects to fit how I wanted it to look and respond and I altered brightness and timing values to fit to my specific shades.
##Sources
The RGB Shades can be purchased here [hackaday.com](http://store.hackaday.com/products/rgb-shades-kit-v2), or for a slightly cheaper and less developed pair, they can be found here [macetech.com](http://macetech.com/store/index.php?main_page=product_info&cPath=14&products_id=60). 

The audio sensor can be found at the following link: [Audio Sensor](http://macetech.com/store/index.php?main_page=product_info&cPath=15&products_id=61). This audio sensor is built specifically for products like this and tutorials can be found on how to use this sensor with various projects. I found documentation on using this sensor with the RGB Shades and used the supplied code for my project, altering methods and syntax to work with my glasses and simplify the code.

Several websites helped me understand everything. I highly recommend these sites to anyone pursuing this project.  
 
[Understanding the chip](http://tronixstuff.com/2013/01/31/tutorial-arduino-and-the-msgeq7-spectrum-analyzer/)  
[Arduino code - working with Switch Cases](https://www.arduino.cc/en/Reference/SwitchCase)  
[Understanding Colors](https://github.com/FastLED/FastLED/wiki/FastLED-HSV-Colors)  
[Understanding ACG](http://www.electroschematics.com/248/automatic-gain-control-agc/)


##Requirements
The glasses require a computer for programming and a power source (such as a computer or portable battery pack).


##Price
The price of this project:
Glasses (with both the developed board and the hacker board) = $120
Audio Sensor = $15
Total = $135
Happiness gained = priceless


##Issues
My first problem came with soldering. As I soldered, the plastic on the headers kept melting. I learned that I was holding the soldering iron too high on the header, it was heating up the metal on the header and not heating up the metal on the I/O pins. When I learned to hold the soldering iron so it had contact with both the I/O pins and the headers to be connected, they heated up in unison and nothing was overheated. 

I had a few problems with the code along the way. First of all, my computer was having trouble recognizing that the ATmega328 on the RGB Shades had the appropriate driver burned to it in order to use the Arduino IDE. After hours of messing with this, I was able to fix this by telling the Arduino IDE that this was an older version of the microcontroller. Oddly, it would upload the code when I gave it a different identity. 

Once I could upload the code to the glasses, I input the code I found on the documentation of the Audio Senros. Immediately  I noticed that none of the effects were working as intended. They weren't responding to sound, or weren't showing up at all. I went through the code and changed values of brightness, timing, and equations that calculated what event should be a  trigger to certain methods.


##Time
Building RGB Shades - 1 hour
Soldering Audio Sensor - 1.5 hours
Setting up Code - 3 hours
Editing code to work on my glasses - 5 hours
Tweaking code - 5 hours

##Future
I do not consider this project complete. Though I completed my initial intent of making the glasses respond to sound, I see several cool things I want to add. For example, I spent a great deal of time trying to edit the buttons to switch from a mode where the glasses cycle through patterns to a mode where they respond to sound input. I was not successful with this attempt, however I plan to get this functionality to work in the future.
I would also like to find a better way to make these glasses portable. Currently I am using a portable cell phone charger when I want them to be portable, however this is large and not practical for going out of the house. 