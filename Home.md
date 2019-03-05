Welcome to the ECE387_Midterm wiki!


**General Information**

The main goal of this repository is to showcase the application of a keypad for a basic security function by implementing the keypad via an Arduino microcontroller. The main file you will find within this repository details the code for the arduino to communicate with the keypad and display simple information to the LCD as well.


**What is a keypad, and how does it work?**

A keypad or keyboard is one of the most basic forms of input used since the first computers were being used by the general population. Put simply, it is a piece of equipment composed of an arrangement of keys used as electronic switches to send information to a computer. Most computers have an integrated circuit known as a "keyboard controller" which is solely responsible for processing data inputted from the keyboard before sending it to the operating system. The computer will usually check to see if the input is a system level command, or simply a command directed at the operating system. While it is responsible to sending information to a computer/microcontroller, it does not receive anything back. 


Here is the general layout of a 4x4 matrix keypad:


![](http://www.circuitbasics.com/wp-content/uploads/2017/05/Arduino-Keypad-Tutorial-4X4-Keypad-Schematic-610x494.png)



Under the keypad's surface lies a grid of circuits. Each of the circuits are broken below a certain key. When a key is pressed, a circuit is completed, allowing a small amount of current to flow through the corresponding row and column pins connected to a computer/microcontroller. There are 4 steps required for this to work.

1.) When no pins are pressed at first, the column pins are held at HIGH, and the row pins are held at LOW.

2.) When a button is pressed, the column pin will be pulled to LOW, because the current from the HIGH state column will move to the pin at LOW. 

3.) At this point the Arduino will now know which column the button is in, because its output is now LOW. Since it must find the row now, it will switch each row pin to HIGH to detect which row's current flows back to a column to return a column to HIGH. 

4.) When the column pin goes HIGH again, the Arduino detects which row's current flowed to the corresponding column. Now that the Arduino knows which row and column are in the HIGH state, it also knows which button was pressed.

**Information about the code**

The .ino file included in this repository shows a layout I used to create a simple security lock application using the keypad, a 16x2 LCD display, some LEDs, and an Arduino microcontroller. There is a library within the repository (Keypad.h)  which handles the pins and polling the rows and columns to determine which button was pressed, as well as a library for the LCD display (LiquidCrystal.h). If you wish to build this system yourself, I have included a [schematic](https://github.com/popege/ECE387_Midterm/blob/master/Keypad%20Schematic.png)  showcasing the design of my application, as well as a sample [picture](https://github.com/popege/ECE387_Midterm/blob/master/Keypad_Actual.jpeg) of how mine looked.

In addition, I have included a [video](https://www.youtube.com/watch?v=g9EtRbRmWvQ&feature=youtu.be) showing how mine works.

The first lines of code before the setup method are initializing variables such as the number of rows and columns on the keypad, the position of the keypad's press on the LCD, and the 2D array used to layout the actual buttons on the keypad, so that when a specific button is pressed on the keypad, the arduino will send the proper character to the LCD. The password itself is a simple array of 4 characters which can be changed to the user's liking. The setup() method simply activates the LCD, as well as setting the two LEDs to outputs. The setLocked() method is used to determine if the password has been entered correctly.

The loop() method first welcomes the user and asks the user to enter a password. Each time a key is pressed, the arduino displays the key on the LCD in the first position, as well as stores the specific character in an array known as keypadPW. Both the position variable and the keypadPW array are incremented with each keypress until they reach a value of 4. Once the value of 4 is reached, the arduino will compare the keypadPW array to the actual password array to see if they match. If they do match, the green LED will light up and a welcome message will be displayed to the LCD.

If they do not match, the red LED will light up and the LCD will display that the wrong password was inputted, and the keypad will not be usable for another 30 seconds. 


**Total Cost**

4x4 matrix keypad - $3.50 [(link)](https://www.amazon.com/Matrix-Membrane-Switch-Keyboard-Arduino/dp/B01869L9TW/ref=pd_day0_hl_421_6/143-8620697-1689003?_encoding=UTF8&pd_rd_i=B01869L9TW&pd_rd_r=dd2b0c52-3d29-11e9-b080-effca2c605a4&pd_rd_w=49jHm&pd_rd_wg=T4Pus&pf_rd_p=ad07871c-e646-4161-82c7-5ed0d4c85b07&pf_rd_r=8XVQ8CRYHV5YBKWG72YK&psc=1&refRID=8XVQ8CRYHV5YBKWG72YK)

Arduino Uno - $22 [(link)](https://www.mouser.com/ProductDetail/Arduino/A000066?qs=BC3YYPaifMrIue9b%252BHtKQg%3D%3D&gclid=CjwKCAiA8OjjBRB4EiwAMZe6yymwQff0Rh1JbULFDRDQXy_dl7OZUc2rCqFG5UzHFouCRgNubNWduBoC0xYQAvD_BwE)

16x2 LCD - $6.50 [(link)](https://www.amazon.com/SunFounder-Backlight-Raspberry-Character-Background/dp/B071Y6JX3H/ref=sr_1_1_sspa?keywords=16x2+LCD&qid=1551558735&s=gateway&sr=8-1-spons&psc=1)

LEDs (200pcs) - $9.99 [(link)](https://www.amazon.com/EDGELEC-200pcs-Emitting-Assorted-Resistors/dp/B077XBFZH9/ref=sr_1_1_sspa?keywords=LEDs&qid=1551558795&s=gateway&sr=8-1-spons&psc=1)

Total: $41.99



**Other applications?**

Some other ways you could use this would be by integrating a servo motor onto the breadboard as well, so when the password is correctly entered the servo motor would start working, which could possible be used to open a lock on a door. Piezo buzzers or speakers could also be hooked up so when a password is entered incorrectly it tells someone on the opposite side of a door that someone is trying to enter.


**References**

Learning about the matrix keypad
http://www.circuitbasics.com/how-to-set-up-a-keypad-on-an-arduino/

Learning about the 16x2 LCD:

https://www.arduino.cc/en/Tutorial/LiquidCrystalDisplay












