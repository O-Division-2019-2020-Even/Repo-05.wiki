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
 When the obstacle is detected, LED lights glow.LED is connected to digital output 2.
## Circuit diagram