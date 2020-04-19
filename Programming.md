# PROGRAMS

## Program for DC Motor

const int pwm = 2 ; //initializing pin 2 as pwm


const int in_1 = 8 ;


const int in_2 = 9 ;


//For providing logic to L298 IC to choose the direction of the DC motor

void setup()
 {
   pinMode(pwm,OUTPUT) ; //we have to set PWM pin as output

   pinMode(in_1,OUTPUT) ; //Logic pins are also set as output

   pinMode(in_2,OUTPUT) ;
}


void loop() 

{
   //For Clock wise motion , in_1 = High , in_2 = Low

   digitalWrite(in_1,HIGH) ;
   
   digitalWrite(in_2,LOW) ;
   
   analogWrite(pwm,255) ;

   /* setting pwm of the motor to 255 we can change the speed of rotation

   by changing pwm input but we are only using arduino so we are using highest

   value to driver the motor */

   //Clockwise for 3 secs

   delay(3000) ;

   //For brake
   digitalWrite(in_1,HIGH) ;

   digitalWrite(in_2,HIGH) ;

   delay(1000) ;

   //For Anti Clock-wise motion - IN_1 = LOW , IN_2 = HIGH

   digitalWrite(in_1,LOW) ;

   digitalWrite(in_2,HIGH) ;

   delay(3000) ;

   //For brake

   digitalWrite(in_1,HIGH) ;

   digitalWrite(in_2,HIGH) ;

   delay(1000) ;

}






## program for rotation of servo motor

#include<Servo.h>

Servo servo;

int angle=0;

void setup()
{
servo.attach(8);

servo.write(angle);

}

void loop() 
{
for(angle=0;angle<180;angle++)
{
servo.write(angle);

delay(300);

}

for(angle=180;angle>0;angle--)

{
servo.write(angle);

delay(300);  //wait for 3 secs

}
}


## Program of IR sensor


int IRSensor = 2; // connect ir sensor to arduino pin 2


int LED = 13; // conect Led to arduino pin 13



void setup() 

{


  pinMode (IRSensor, INPUT); // sensor pin INPUT

  pinMode (LED, OUTPUT); // Led pin OUTPUT

}

void loop()
{

  int statusSensor = digitalRead (IRSensor);

  if (statusSensor == 1)
{
digitalWrite(LED, LOW); // LED LOW

  }


