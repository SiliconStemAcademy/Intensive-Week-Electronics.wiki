#Welcome to the Intensive-Week-Electronics wiki!
##Projects
###Mini SIK Kit Projects
-Basic Circuit: Light an LED w/ 5v and Gnd.
--Lessons: How electricity flows, potential, hi to lo. Polarity. How a breadboard works. Resistance, observe 10k vs 330ohm.
-Build DIY Button and add it to circuit
--Lessons: How a button works. Broken circuit.
  
Introduction to code: What is code?, different kinds of code, low level vs high level, stack.  What is a microcontroller?, uC functional model. What is Arduino?, translation story.   
-Codebender Accounts, Intro to codebender interface, Arduino cheat sheet  
-Intro to Arduino syntax, setup() and loop(), indentation, brackets, commenting   
-first sketch: Power button circuit with pin 13. pinMode(), digitalWrite(), digital vs analog, HIGH vs LOW    
-make led blink: digitalWrite(), delay(), declare a variable,scope-> delayTime and LED_pin, camel case vs underscore  
-add more leds: make your first user function for different animations, setup pinMode with a for loop,scope   
-make animation bit into a user function with input  
  
DAY 2  
-make animations the simple way with if/else if/else statement and variable array. Different ways to initialize array.

-add a software on/off button to the circuit. digitalRead(), two ways to setup pinMode INPUT vs INPUT_PULLUP    
-add another button in the opposite way. Write user function with return for button1Pressed() and button2Pressed()  
-IF/else logic between the two buttons. AND OR XOR NOR  
-while() loop, loop after button pressed, different infinite loops while(1) for(;;)  
-add potentiometer, read values to serial console. analogRead(). voltage divider, Serial.begin(), serial.write()  
-make if/else to select animations with potentiometer  
-remove all light except ~ pin, fade led w/ analogWrite(), misleading, PWM vs true analog, ADC, rc filter, PWM other uses  
-observe servo w/ pwm, silly rube goldberg machine with diy switch and random() function  x
-add another pwm led. Use potentiometer to crossfade between the two. map(), constrain(),   
-RGB LED, HSV to RGB function   
-Use temperature and or light sensor data to interact with RGB and regular LEDS, SUPERCIRCUIT  
-Use random

-SOLDERING: solder two wires together, solder some resistors on scrap pcb.   
-solder neopixel feather matrix kit   

-#include libraries<-this is what makes arduino powerful  
-declaring an object, what is an object, object oriented programming  
-Neopixel play, adafruit neopixel library, fast led library, neomatrix library?   
-set neopixel brightness  
-Char display on neopixel   
-make neopixel animations and control schemes, interact with physical buttons and sensors  

Assemble NODE MCU / ESP8266, Dev boards vs actual parts, prototyping vs finished product  
3.3v vs 5v. 3.3v port on arduino NO NO, reading the data sheet. Max current on pins.  
cmdArduino library  
Building a GUI in ESPBASIC  
Communicating between ESP and Arduino w/ serial, SoftwareSerial library  
   
###Mini NeoPixel Array  
Step away from arduino and control Neopixel directly with ESP Basic  

###NeoPixel String  
-solder power board    
-Mount LED's, power board, and Arduinos on Pegboard     
-Communicating with two arduinos from one esp8266, serial1 and 2 in ESPBasic

Team 1: build wifi and power distro board
Team 2: program animations and settings for strip
Team 3: Mount Led strips on pegboard
Team 4: Program User interface    
