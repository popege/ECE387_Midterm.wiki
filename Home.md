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

The .ino file included in this repository shows a layout I used to create a simple security lock application using the keypad, a 16x2 LCD display, some LEDs, and an Arduino microcontroller. There is an included [library](https://www.arduinolibraries.info/libraries/keypad):  which handles the pins and polling the rows and columns to determine which button was pressed.


`#include <Keypad.h>
#include <LiquidCrystal.h>

#define greenLED 1
#define redLED 13

char password [4]= {'8', '3', 'E', '4'}; //initializing password
char keypadPW[4]; //password applied to keypad
int position = 0; //keypad position

const byte ROWS = 4; //rows and columns for keypad
const byte COLS = 4;
int passwordcount = 9; //beginning index on LCD to print inputted password characters

char keys[ROWS][COLS] = {
  {'1', '4', '7', '0'},
  {'2', '5', '8', 'F'},
  {'3', '6', '9', 'E'},
  {'A', 'B', 'C', 'D'}
};

byte rowPins[ROWS] = {A0, A1, A2, A3};

byte colPins[COLS] = {A4, A5, 3, 2};


Keypad newKeypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

LiquidCrystal disp (7, 8, 9, 10, 11, 12); //corresponding pins on LCD


int i = 0;`









