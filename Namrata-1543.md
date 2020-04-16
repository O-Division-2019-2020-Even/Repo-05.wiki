# Subsystem : Sensing unit
## Code
### void setup()
{
pinMODE(2,OUTPUT);

pinMODE(13,OUTPUT);

Serial.begin(9600);

}


void loop()

{

digitalWrite(2,LOW);

delay(1000);

digitalWrite(13,HIGH);

delay(1000);

digitalWrite(2,HIGH);

delay(1000);

digitalWrite(13,LOW);

delay(1000);

}

## Explanation:
 When the obstacle is detected, LED lights glow.From the code LED is connected to digital output 2 in arduino. Mainly Ultrasonic sensor is used to detect the obstacle,where as LED indicates the presence of obstacle.
## Circuit diagram
![IMG-20200415-WA0004](https://user-images.githubusercontent.com/59943303/79455813-13003e00-800b-11ea-8ebb-48786ea2a0df.jpg)
