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






## program for controlling the rotation of  servo motor with the help of IR sensor
(For opening of slots)

// Include the Servo library 
#include <Servo.h> 
// Declare the Servo pin 
// Create a servo object 
Servo Servo1; 
Servo Servo2;
Servo Servo3;

int r=7;
int g=6;
int b=5;

void setup() { 
   // We need to attach the servo to the used pin number 
   Servo1.attach(9); 
  Servo2.attach(10);
  Servo3.attach(11);
  pinMode(r,INPUT);
  pinMode(g,INPUT);
  pinMode(b,INPUT);
  Serial.begin(9600);
}
void loop(){ 
  Serial.println("enter the value for ir sensor 1:");
  delay(6000);
  r=Serial.read();
  Serial.println(r);
  delay(6000);
  Serial.println("enter the value for ir sensor 2:");
  delay(6000);
  g=Serial.read();
  Serial.println(r);
  delay(6000);
  Serial.println("enter the value for ir sensor 3:");
  delay(6000);
  b=Serial.read();
  Serial.println(r);
  delay(6000);
  
  if((r==1)&&(g==0)&&(b==0))
  {
    for(int i=0;i<=90;i++)
    {
      Servo1.write(i);
      delay(1000);
    }
  }
  else if((r==0)&&(g==0)&&(b==0))
  {
    for(int i=90;i<=180;i++)
    {
      Servo1.write(i);
      delay(1000);
    }
  }
  
 else if((r==0)&&(g==1)&&(b==0))
  {
    for(int i=0;i<=90;i++)
    {
      Servo2.write(i);
      delay(1000);
    }
  }
  else if((r==0)&&(g==0)&&(b==0))
  {
    for(int i=90;i<=180;i++)
    {
      Servo2.write(i);
      delay(1000);
    }
  }
  else if((r==0)&&(g==0)&&(b==0))
  {
    for(int i=0;i<=90;i++)
    {
      Servo3.write(i);
      delay(1000);
    }
  }
  
  else if((r==0)&&(g==0)&&(b==0))
  {
    for(int i=90;i<=180;i++)
    {
      Servo3.write(i);
      delay(1000);
    }
  }
  
}


## Program of IR sensor
(Sensor placed on conveyer senses the ball)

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


