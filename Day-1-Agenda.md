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

 