For this homework, I have a potentiometer as input and four LEDs as output. I put the LED pins in an array and I used a for loop to set all the pins to output, and I also used a for loop to turn off all the LED pins.

How it works: The user can turn the potentiometer one way and the LEDs will turn on one by one in order. When turning the potentiometer the opposite way, the LEDs will turn off one by one.

Here is a [video](https://youtu.be/HYIZRYisMBg) and images to how it works, and the code is below.
![](https://github.com/liangbelinda/creativecode/blob/master/week04/week04_01.jpg)
![](https://github.com/liangbelinda/creativecode/blob/master/week04/week04_02.jpg)

```
int ledPin[4] = {5,6,9,10};
int potPin = 0;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  for (int i = 0; i < 4; i++){
    pinMode(ledPin[i], OUTPUT);
  }
  pinMode(potPin, INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:

  int val = analogRead(potPin);    // read the value from the sensor
  Serial.println(val);

  
  if (val < 256){
    analogWrite(ledPin[0], val);
    for (int i = 0; i < 4; i++){
      analogWrite(ledPin[i], 0);
    }
  }
  else if (val > 255 && val < 512){
    analogWrite(ledPin[0], 255);
    analogWrite(ledPin[1], (val % 256));
    for (int i = 0; i < 4; i++){
      analogWrite(ledPin[i], 0);
    }
  }
  else if (val > 511 && val < 768){
    analogWrite(ledPin[0], 255);
    analogWrite(ledPin[1], 255);
    analogWrite(ledPin[2], (val % 256));
    for (int i = 0; i < 4; i++){
      analogWrite(ledPin[i], 0);
    }
  }
  else{
    analogWrite(ledPin[0], 255);
    analogWrite(ledPin[1], 255);
    analogWrite(ledPin[2], 255);
    analogWrite(ledPin[3], (val % 256));    
    for (int i = 0; i < 4; i++){
      analogWrite(ledPin[i], 0);
    }
  }
}
```