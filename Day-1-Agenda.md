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
6.Resistors 10k ohm    13. Temperature sensor  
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
####What is code?
####What is a microcontroller?
Small dumb computer.  
CPU, INPUTS, OUTPUTS, and MEMORY  
  
####What is Arduino?
Arduino IDE (C++) -> Compiler (assembly) -> ftdi chip (usb to serial) -> serial bootloader (software that programs chip w/o programmer) -> AVR microcontroller memory

##9.Your first code
####Blank sketch
    setup()
    {
        //Setup name is misleading. Code in this area runs once when microcontroller boots up.
    }
  
    loop()
    {
        //Commands in loop repeat infinitely after setup runs once
    }  
  
  
####Your First Code
    setup()
    {
        pinMode(13,OUTPUT);
        digitalWrite(13,HIGH);
    } 
    loop()
    {
        //empty
    }  

 