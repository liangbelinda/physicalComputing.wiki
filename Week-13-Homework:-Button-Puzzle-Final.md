![](https://github.com/liangbelinda/creativecode/blob/master/week13/button.jpg)
**What is it?**

It is a puzzle game with a giant button and 4 LED lights. The user can interact with the button by placing their hands over it or by pressing the button. In return, there will be sound coming from the buzzer and flashing LED lights.

**What does it do?**

When the player places their hand over the button, the buzzer will sound and the lights will flash. When the player presses the button, the buzzer will continue to sound and the lights will continue to flash until the puzzle has been solved. If the player presses the button at the wrong time, the buzzer will become increasingly louder.

**How do you use it?**

This is a puzzle game, so players are free to play around with it to try to solve the puzzle by placing their hands over the button or pressing the button.

**How does it work?**

There is a motion sensor inside the button. If the motion sensor senses something on top of it, the buzzer will sound and lights will flash, but once the hand or item above the sensor is removed, the buzzer and lights will stop. However, if the player presses the giant button, the buzzer and lights will continue to sound and flash until the puzzle is solved. Once the button is pressed for the first time, if the player presses the button again at the wrong time, then the buzzer will become louder. If the player presses the buzzer at the right time, the buzzer will make a sound to indicate success and the sound and flash will come to an end.

SPOILERS: The LED lights are simply there for distractions and do not contribute to the puzzle. The answer to the puzzle is to listen to the buzzer. At random times, the buzzer will make a different "bling" sound, and the player has 3 seconds to press the button to stop the buzzer and lights. After 3 seconds, the player would have to wait for the next "bling" in order to stop the buzzer and lights.

**Who is your target audience?**

My target audience is anyone who enjoys puzzles. This game can be played by children and adults.

**Where is this meant to be seen?**

I always imagined this button puzzle to be a part of a social experiment. I would imagine that it would be randomly placed on the streets or in an empty room with no instructions at all. I am curious to see how people would interact with the button. Would people actually press the button if it makes an alarming sound when they place their hands over it?

**Why are you interested in it?**

I am interested in seeing how people would react to a giant button with no instructions attached explaining how to interact with it.

**Why should other people be interested in it?**

I think this puzzle game could be fun to figure out, but also once you figure it out, it will be fun to watch other people interact and try to figure it out as well.

Here is a [work-in-progress video](https://youtu.be/7KkKr4PLxCg) of all the working parts before I put it together.

Here is a [video](https://youtu.be/lS_FS7ncjPc) of my final project put together and pictures that document the process. The code is below.
![](https://github.com/liangbelinda/creativecode/blob/master/week13/week13_01.jpg)
I had to take the button apart, so that I can but the motion sensor inside the button. I connected the giant button, motion sensor, and buzzer to the Arduino.
![](https://github.com/liangbelinda/creativecode/blob/master/week13/week13_03.jpg)
I created a hole in the middle of the box to put the giant button through. Then I created four holes in the corners of the box to put the LED lights through.
![](https://github.com/liangbelinda/creativecode/blob/master/week13/week13_04.jpg)
This is how the inside of the box looks like. The button and LED lights will stick out on the top, then the buzzer and battery will connect from the back of the box.
![](https://github.com/liangbelinda/creativecode/blob/master/week13/week13_05.jpg)
After putting everything together, I realized my biggest problem was that the sensor wires could not come out from the bottom of the giant button because I needed to connect the toggle and button's LED to the bottom. I had to drill two holes on the side of the giant button in order to let the motion sensor wires to connect to the arduino.

Another problem that I encountered was that I wanted to use a 9v battery to power the arduino, but the giant button started to act weird. I thought it was a problem with my wiring, so I spent a lot of time rewiring everything, but then I realized it was a problem with my battery because everything worked fine after I powered it with my laptop. I will look into lipo batteries for future projects.

**Areas to improve:**
1. Find a different battery so that the game can function independently without having to plug in to laptop.
2. The volume of the buzzer could be louder and the "bling" sound could be more subtle.
3. I can modify the code to make different rules for how to win the game. Perhaps, I can add in an element that uses the motion sensor more, for example, if the user was waving hands from left to right, then the buzzer will sound differently.

Here is the code:
```
/***************************************************************************
  This is a library for the APDS9960 digital proximity, ambient light, RGB, and gesture sensor

  This sketch puts the sensor in proximity mode and enables the interrupt
  to fire when proximity goes over a set value

  Designed specifically to work with the Adafruit APDS9960 breakout
  ----> http://www.adafruit.com/products/3595

  These sensors use I2C to communicate. The device's I2C address is 0x39

  Adafruit invests time and resources providing this open source code,
  please support Adafruit andopen-source hardware by purchasing products
  from Adafruit!

  Written by Dean Miller for Adafruit Industries.
  BSD license, all text above must be included in any redistribution
 ***************************************************************************/

#include "Adafruit_APDS9960.h"
#include "Volume3.h"

//the pin that the interrupt is attached to
#define INT_PIN 3
int speakerPin = 9;
int button = 2;
// to make alarm sound
float sinVal;
int toneVal;
int v = 500;

bool on = false;
int buttonState;
int startTime, currentTime;
int chance = 0;
int led1 = 4;
int led2 = 5;
int led3 = 6;
int led4 = 7;
int ledState = LOW;             // ledState used to set the LED
unsigned long previousMillis = 0;        // will store last time LED was updated

//create the APDS9960 object
Adafruit_APDS9960 apds;

void setup() {
  Serial.begin(115200);
  pinMode(INT_PIN, INPUT_PULLUP);
  pinMode(button, INPUT);
  pinMode(9, OUTPUT);
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(led3, OUTPUT);
  pinMode(led4, OUTPUT);

  if(!apds.begin()){
    Serial.println("failed to initialize device! Please check your wiring.");
  }
  else Serial.println("Device initialized!");

  //enable proximity mode
  apds.enableProximity(true);

  //set the interrupt threshold to fire when proximity reading goes above 35
  apds.setProximityInterruptThreshold(0, 35); 

  //enable the proximity interrupt
  apds.enableProximityInterrupt();
}

void loop() {

  buttonState = digitalRead(button);
  if ((buttonState == LOW) && (chance == 0)){ //if user presses button when there is no "bling" sound
    on = true; //set button to on, so the alarm and lights will always be on
    v = v + 50; //increase volume
    Serial.println("PRESSSSSSS"); //for me to know that the button is pressed
  }

  currentTime = millis()/1000;
  if ((buttonState == LOW) && (chance == 1)){ //if user presses button and there was a "bling" sound
    if (currentTime <= startTime + 3){ //if user presses button within 3 seconds of the "bling" sound
      correct(); //user is correct
      on = false; //turn off buzzer and lights
      chance = 0; //reset chance to default
      v = 500; //reset volume to default
      digitalWrite(led1, LOW);
      
    }
  }
  
  if (currentTime == startTime + 3){ //after 3 seconds from "bling" sound, user no longer has chance to win
    chance = 0;
  }
  
  //print the proximity reading when the interrupt pin goes low
  if(!digitalRead(INT_PIN)){ //if user places hand over sensor
    Serial.println(apds.readProximity());
    play();
    alarm();
    light();
    //clear the interrupt
    apds.clearInterrupt();
  }
  if (on == true){ //if user presses button
    play();
    alarm();
    light();
  }
 
  else{
    vol.noTone();
    digitalWrite(led1, LOW);
    digitalWrite(led2, LOW);
    digitalWrite(led3, LOW);
    digitalWrite(led4, LOW);
  }
}

void alarm() { //play the alarm sound
  for (int x=0; x<180; x++) {
    // convert degrees to radians then obtain sin value
    sinVal = (sin(x*(3.1412/180)));
    // generate a frequency from the sin value
    toneVal = 2000+(int(sinVal*1000));
    vol.tone(speakerPin, toneVal, v);
    }
    delay(100);
}

void correct(){ //play the "bling" sound
  vol.tone(speakerPin,1025,1023); 
  delay(70);
  uint16_t v = 1000;
  while(v > 0){
    vol.tone(speakerPin, 2090, v); 
    delay(10);
    v-=10;
  }
}

void play(){
  int sound = random(0,35); //pick number between 0 to 35
  if (sound == 1){ // 1 out of 35 chances to play "bling" sound
    vol.tone(speakerPin,1025,1000);
    delay(15);
    startTime = millis() / 1000;
    chance = 1; //user has chance to win
    Serial.println("BLINNNGG");
  }
}

void light(){ //random LED lights
  unsigned long currentMillis = millis();
  int interval = random(100,1000);

  if (currentMillis - previousMillis >= interval) {
    // save the last time you blinked the LED
    previousMillis = currentMillis;

    // if the LED is off turn it on and vice-versa:
    if (ledState == LOW) {
      ledState = HIGH;
    } else {
      ledState = LOW;
    }
    int numPins = random(0,3); //choose random number of pins
    int counter = 0;
    while (counter <= numPins){ //light number of numPins up
      int pinNum = random(4,8); //randomly light numPins up
      digitalWrite(pinNum, ledState);
      counter = counter + 1;
    }
  }
}
  
```