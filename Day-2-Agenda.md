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
-https://learn.sparkfun.com/tutorials/sik-experiment-guide-for-arduino---v32/experiment-3-driving-an-rgb-led  
  
    void showRGB(int color)
    {
        int redIntensity;
        int greenIntensity;
        int blueIntensity;

        // Here we'll use an "if / else" statement to determine which
        // of the three (R,G,B) zones x falls into. Each of these zones
        // spans 255 because analogWrite() wants a number from 0 to 255.

        // In each of these zones, we'll calculate the brightness
        // for each of the red, green, and blue LEDs within the RGB LED.

        if (color <= 255)          // zone 1
        {
            redIntensity = 255 - color;    // red goes from on to off
            greenIntensity = color;        // green goes from off to on
            blueIntensity = 0;             // blue is always off
        }
        else if (color <= 511)     // zone 2
        {
            redIntensity = 0;                     // red is always off
            greenIntensity = 255 - (color - 256); // green on to off
            blueIntensity = (color - 256);        // blue off to on
        }
        else // color >= 512       // zone 3
        {
            redIntensity = (color - 512);         // red off to on
            greenIntensity = 0;                   // green is always off
            blueIntensity = 255 - (color - 512);  // blue on to off
        }

        // Now that the brightness values have been set, command the LED
        // to those values

       analogWrite(RED_PIN, redIntensity);
       analogWrite(BLUE_PIN, blueIntensity);
       analogWrite(GREEN_PIN, greenIntensity);
}

  
#HSV to RGB
     rgb hsv2rgb(hsv in)
    {
        double      hh, p, q, t, ff;
        long        i;
        rgb         out;

        if(in.s <= 0.0) {       // < is bogus, just shuts up warnings
            out.r = in.v;
            out.g = in.v;
            out.b = in.v;
            return out;
        }
        hh = in.h;
        if(hh >= 360.0) hh = 0.0;
        hh /= 60.0;
        i = (long)hh;
        ff = hh - i;
        p = in.v * (1.0 - in.s);
        q = in.v * (1.0 - (in.s * ff));
        t = in.v * (1.0 - (in.s * (1.0 - ff)));

        switch(i) {
        case 0:
            out.r = in.v;
            out.g = t;
            out.b = p;
            break;
        case 1:
            out.r = q;
            out.g = in.v;
            out.b = p;
            break;
        case 2:
            out.r = p;
            out.g = in.v;
            out.b = t;
            break;

        case 3:
            out.r = p;
            out.g = q;
            out.b = in.v;
            break;
        case 4:
            out.r = t;
            out.g = p;
            out.b = in.v;
            break;
        case 5:
        default:
            out.r = in.v;
            out.g = p;
            out.b = q;
            break;
        }
        return out;     
    }
  
##Libraries
-RGBlink
-SerialCommand
-Neopixel

##Solder Feather
-Diagram

##Using Neopixel library

  

