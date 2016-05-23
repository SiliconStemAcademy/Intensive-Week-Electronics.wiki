#Day 1 Agenda
Introduction of Staff  
Tour of Facility  
Introduction of Students - Name, age, favorite website  
Overview of Day
  1. What the class does and does not cover
  2. Why should we care about learning this?
  3. Philosophy behind course. 
  4. Identification of parts in SIK
  5. Basics of Electricity
  6. Lighting an LED
  7. Building a DIY switch
  8. What is code? What is a microcontroller? What is Arduino?
  9. Your first code
  10. Blink LED
  11. Multiple LED's 
  

***


##1.What this class does and does not cover
This class is an introduction to the foundations of programming through the use of Arduino and an introduction to various types of electronic prototyping and development specific hardware.  
This class does not cover computer science or electrical engineering. We are simply learning to use simple tools that allow for the rapid testing of ideas.  
IE Using Legos to build a model rather than carving from wood.  

  

##2.Why should we care about learning this?
  1.Building things is fun.  
  2.Creation vs Consumption  
  3.Having examples of things you make/code/do on your resume = GOLD  
  4.It's artistic and creative. You can realize strange new ideas: Dead cat album  
  5.Freelance opportunities  
  
##3.Philosophy Behind Course
#####EXPLORATION -> LEARNING -> SYNTHESIS  
  
  -You have to explore to become interested in something new.  
  -Further independent exploration leads to learning.  
  -After learning enough you have the confidence, tools, and vision to create from scratch  
  
This course is mainly focused on exploration. Do not feel pressured to "learn" anything. You will not be tested. Have fun playing with something new. Be creative and relax. Explore your ideas.  
  
##4.Identification of Parts in SIK
    1.Arduino / Redboard  8. LED's  
    2.Jumper Wires        9.10K Potentiometer  
    3.USB Cable           10.Buttons  
    4.Servo               11.Photoresistor  
    5.Breadboard          12. RGB LED  
    6.Resistors 10k ohm   13. Temperature sensor  
    7.Resistors 330 ohm  
  
##5.Basics of Electricity
####Electricity
Form of energy. Like all energy it flows from high to low. Electricity is mainly measured by two properties.
####Voltage(Potential)
Electric potential or electromotive force. If electricity is water flowing through a pipe, the voltage would be the pressure of the the water.
####Current
The current is the measure of the amount of flow of electricity. In the water analogy, raising current would be the same as increasing the size of the pipe. If the water source maintains the same pressure then more water will be flowing through the pipe.  
  
##6.Lighting an LED
Materials: Breadboard, Arduino, 330 ohm resistor, Jumper wires

    5v----[330ohm]----|  (positive)
                      |D) <-LED
    GND---------------|  (negative)
#
    _|0|_  LED
    |   |
    |   |
        |
    
    -   +  
*Observe what happens when you swap the 330 ohm for a 10k ohm.
  
##7.Building a DIY switch
Materials: 2x Jumper wires, Copper tape, Paper  
Wire between resistor and LED positive.  
  
    5v----[330ohm]---[switch]-|     (positive)
                               |D) <-LED
    GND-----------------------|     (negative)
  
  
##8.What is code? What is a microcontroller? What is Arduino?
####What is a programing language or code?
Code is exactly what is sounds like. Its a language of regular everyday words that has a hidden meaning. In our case the language is the programming language and the hidden meaning is the 1's and 0's that the computer speaks in. What are those 1's and 0's anyway? How a computer works. Memory is a series of addresses with numbers stored at those addresses. The computer looks at certain addresses for commands. It then does computations on addresses. Old computers directly read the bytes at each address with lights or punch cards. Computers became COOL when someone decided to map those byte numbers to alpha numeric characters and the first computers with monitors and keyboards we're born. Not quite a GUI, but far from the 1's and 0's directly represented on punch cards.

####What is a microcontroller?
Small dumb computer.  
CPU, INPUTS, OUTPUTS, and MEMORY  
  
####What is Arduino?
Arduino is a microcontroller ecosystem spanning many hardware platforms. It consists of a C++ variant language referred to as Arduino, a serial bootloader, a hardware development and prototyping board, and an IDE also called Arduino. Arduino is popular and powerful because it is simple to set up and begin developing.

######Arduino IDE (C++) -> Compiler (assembly) -> ftdi chip (usb to serial) -> serial bootloader (software that programs chip w/o programmer) -> AVR microcontroller memory

##9.Your first code
1.Create an account on codebender.cc  
2.The codebender interface: making a new sketch, boards, naming, saving, libraries, add files
3.Syntax: indentation, brackets, and commenting

####Blank sketch
    void setup()  //void is return type, setup() is the name of the function
    {
        //Setup name is misleading. Code in this area runs once when microcontroller boots up.
    }
  
    void loop()
    {
        //Commands in loop repeat infinitely after setup runs once
    }  
  
  
####Your First Code
    void setup()
    {
        pinMode(13,OUTPUT);   //Set pin 13 to an output, see diagram of uC internal, INPUT VS OUTPUT  
        digitalWrite(13,HIGH); //Set pin 13 to send 5v, DIGITAL VS ANALOG, HIGH VS LOW
    } 
    void loop()
    {
        //empty
    }  
  
  
##10.Blink an LED
make led blink: digitalWrite(), delay(), declare a variable,scope-> delayTime and LED_pin, camel case vs underscore

######16Mhz = 16 million cycles per second, 1 cycle for digitalWrite, 3 cycles for reads  
    void setup()
    {
        pinMode(13,OUTPUT);
    }
    void loop()
    {
        digitalWrite(13,HIGH);
        digitalWrite(13,LOW);
    }
######Add delay()
    void setup()
    {
        pinMode(13,OUTPUT);
    }
    void loop()
    {
        digitalWrite(13,HIGH);
        delay(500);
        digitalWrite(13,LOW);
        delay(500);
    }
######Add variables
    int LED_pin = 13;
    delayTime = 500;
    void setup()
    {
        pinMode(LED_pin,OUTPUT);
    }
    void loop()
    {
        digitalWrite(LED_pin,HIGH);
        delay(delayTime);
        digitalWrite(LED_pin,LOW);
        delay(delayTime);
    }

##11.Multiple LEDs's
add more leds: make your first user function for different animations, ,scope
####Setup pinMode() with a for loop
    setup()
    {
        for(int i=0; i<8; i++)  //for(setup;test;increment)
        {
            pinMode(5+i,OUTPUT); //using the i variable to count through the pins
                                 //Scope: i is only accessible from within this for loop
        }
    }
  