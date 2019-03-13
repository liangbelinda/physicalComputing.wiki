For this week's homework, I connected the servo and ran the example code. The example moves the servo in a sweeping motion. I modified the code by adding two LEDs as a limit indicator. When the servo reaches the end of it's sweep, one of the LEDs will blink. When the servo reaches the other end of it's sweep, another LED will blink.

Here is the [video](https://youtu.be/p9aNvdfELOE), and the code is below:
![](https://github.com/liangbelinda/creativecode/blob/master/week06/week06.jpg)

```
/* Sweep
 by BARRAGAN <http://barraganstudio.com>
 This example code is in the public domain.

 modified 8 Nov 2013
 by Scott Fitzgerald
 http://www.arduino.cc/en/Tutorial/Sweep
*/

#include <Servo.h>

Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0;    // variable to store the servo position
int ledPin1 = 7;
int ledPin2 = 6;

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
  
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
    if (pos == 180){
      digitalWrite(ledPin1, HIGH);
      delay(500);
      digitalWrite(ledPin1, LOW);
      delay(500); 
    }
  }
  
  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
    if (pos == 0){
      digitalWrite(ledPin2, HIGH);
      delay(500);
      digitalWrite(ledPin2, LOW);
      delay(500); 
    }
  }
}

```