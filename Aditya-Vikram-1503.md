# Movement Subsystem
## Code
void setup() 

{

  Serial.begin(9600);

pinMode(13,OUTPUT);         //code to activate pins to which 6 motors are connected

pinMode(12,OUTPUT);

pinMode(11,OUTPUT);

pinMode(10,OUTPUT);

pinMode(7,OUTPUT);

pinMode(6,OUTPUT);

pinMode(5,OUTPUT);

pinMode(4,OUTPUT);

}

void loop() 
{

digitalWrite(13,LOW);      //code to make all 6 motors run
   
digitalWrite(12,HIGH);
    
digitalWrite(11,LOW);
     
digitalWrite(10,HIGH);
      
digitalWrite(9,LOW);
       
digitalWrite(8,HIGH);
        
digitalWrite(7,LOW);
         
digitalWrite(6,HIGH);
          
digitalWrite(5,LOW);
           
digitalWrite(4,HIGH);
           
delay(1000);
  
}