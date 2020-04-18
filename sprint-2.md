# Subsystem 2 :Sensing Unit 
## Circut Diagram on sensing unit:
![ultrasonic](https://user-images.githubusercontent.com/59927949/79380360-fc5fd580-7f7d-11ea-9ad3-7eaa487104be.PNG)
##  Code for subsystem 2:

 #define trigPin 13

#define echoPin 12

#define led 11

void setup()

{ 
/*Ultrasonic sensor has 4 pin configuration trigger,echo,vcc and GND.*/

  Serial.begin (9600);

pinMode(trigPin, OUTPUT);

pinMode(echoPin, INPUT);

pinMode(led, OUTPUT);

}

void loop()

{ long duration, distance;/*initialisation*/

digitalWrite(trigPin, LOW);

delayMicroseconds(2);

digitalWrite(trigPin, HIGH);

delayMicroseconds(10);

digitalWrite(trigPin, LOW);

duration = pulseIn(echoPin, HIGH);

distance = (duration/2) / 29.1;

if (distance < 20) /* distance measurement should be less the 20 cm */

{ digitalWrite(led,HIGH);

}

else {
/* obstacle detection takes place so the bot stops */
digitalWrite(led,LOW);

}

Serial.print(distance);

Serial.println(" cm");

delay(500);
}
## explanation:
### As ultrasonic sensors which can measure the distance up to 2cm to 2 metre. As there  are 3 pins available vcc,GND,SIG.The signal pin bi-directional pin configuration as trigger and echo.Trigger pin is used to trigger the ultarasonic  sound pulse when the reflect signal is received .The length of the pulse is proportional to the time took for the transmitted signals to be detected.
