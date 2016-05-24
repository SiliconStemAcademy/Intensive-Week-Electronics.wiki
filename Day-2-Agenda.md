#Day 2 Agenda
  
DAY 2
Review: for() loop, user function (talk about void briefly), user function with input

##Animations the simple way
-make animations the simple way with if/else if/else statement and variable array. Different ways to initialize array.

    void blinkPin(int pin)
    {
        pin = constrain(pin,6,13);
        digitalWrite(pin,HIGH);
        delay(delayTime);
        digitalWrite(pin,LOW);
        delay(delayTime);
    }
    void easyAnimate(int lightArray[])
    {
        for(int i=0; lightArray[i] != NULL; i++)
        {
            blinkPin(lightArray[i]);
        }
    }
            
            
##How to random  
-Use random  
  
     long randNumber;  
     void randomPin() 
     {
        // if analog input pin 0 is unconnected, random analog
        // noise will cause the call to randomSeed() to generate
        // different seed numbers each time the sketch runs.
        // randomSeed() will then shuffle the random function.
        randomSeed(analogRead(0));

        // print a random number from 0 to 299
        randNumber = random(300);
        blinkPin(randNumber);

        // print a random number from 10 to 19
        randNumber = random(10, 20);
        blinkPin(randNumber);
        delay(50);
     }
  
##Add a button (digitalRead, INPUT vs INPUT_PULLUP)
-add a software on/off button to the circuit. digitalRead(), two ways to setup pinMode INPUT vs INPUT_PULLUP, two ways to set up button for INPUT

    void setup()
    {
        pinMode(3,INPUT);
        pinMode(4,INPUT_PULLUP)
    }
    void loop()
    {
        if(button1Pressed())
        {
            //blink or animate
        }
    }
-add another button in the opposite way. Write user function with return for button1Pressed() and button2Pressed(), return type
   
    bool button1Pressed()
    {
        if(digitalRead(3) == true)
        {
            return true;
        }
        else
        {
            return false;
        }
    }
    
    bool button2Pressed()
    {
        if(digitalRead(4) == false)
        {
            return true;
        }
        else
        {
            return false;
        }
    }
        
-IF/else logic between the two buttons. AND OR XOR NOR  
  
-while() loop, loop after button pressed, different infinite loops while(1) for(;;)  
  
    void loop()
    {
        while(!button1Pressed());
        while(true)
        {
            //your code
        }
    }

-while loop, loop while button pressed  
  
    void loop()
    {
        while(button1Pressed())
        {
            //your code
        }
    }

##Add a potentiometer (analogRead, serial.write)
-add potentiometer, read values to serial console. analogRead(). voltage divider, Serial.begin(), serial.println()  

    int pinReading = 0; 
    void setup()
    {
        Serial.begin(9600);
        pinMode(A0,INPUT);
    }
    void loop()
    {
        pinReading = analogRead(A0);
        Serial.println(pinReading);
        delay(50);
    }
        
-make if/else to select animations with potentiometer  
  
    void loop()
    {
        if(pinReading >= 0 && pinReading < 5) animation1; 
        else if() animation2;
        else off();
    }
    
##Fading LED (analogWrite)
-remove all light except ~ pin, fade led w/ analogWrite(), misleading, PWM vs true analog, ADC, rc filter, PWM other uses
-observe servo w/ pwm, -add another pwm led. Use potentiometer to crossfade between the two. map(), constrain(),
##RGB LED
-RGB LED, HSV to RGB function
-Use temperature and or light sensor data to interact with RGB and regular LEDS, map() constrain()
