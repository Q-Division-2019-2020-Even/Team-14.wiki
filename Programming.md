
# FINAL CODE

#include<Servo.h>

int buttonState1=0;

int buttonState2=0;

int buttonState3=0;

int buttonState4=0;


Servo servo1;

Servo servo2;

Servo servo3;

void setup()

{ pinMode(2,INPUT);

 pinMode(4,INPUT);

 pinMode(7,INPUT);

 pinMode(3,INPUT);

  pinMode(10, OUTPUT);
  
pinMode(11, OUTPUT); 

 
  pinMode(13, OUTPUT);

 servo1.attach(9);

 servo2.attach(5);

 servo3.attach(6);

}

void loop()

{
int cnt=0;

  buttonState1 = digitalRead(2);

  buttonState2 = digitalRead(4);

  buttonState3 = digitalRead(7);

   buttonState4 = digitalRead(3);
  
  
  if(buttonState1==HIGH)
{
  digitalWrite(13, HIGH);

    servo1.write(90);

  delay(1000);

    // Wait for 1000 millisecond(s)
    servo1.write(0);
  }

  else
{
  digitalWrite(13, LOW);

    servo1.write(0);

}
  delay(10);

  // Wait for 10 millisecond(s)
   if(buttonState2==HIGH)
{
  digitalWrite(13, HIGH);

    servo2.write(90);

  delay(1000);

    // Wait for 1000 millisecond(s)
    servo2.write(0);

  }
  else

{
  digitalWrite(13, LOW);

    servo2.write(0);
}

  delay(10);

  if(buttonState3==HIGH)

{
  digitalWrite(13, HIGH);

    servo3.write(90);

  delay(1000);

    // Wait for 1000 millisecond(s)
    servo3.write(0);

  }
  else
{
  digitalWrite(13, LOW);

    servo3.write(0);

}
  delay(10);

  if(buttonState4==HIGH)

  {cnt++;

  }

 delay(10);

 if(digitalRead(12)==HIGH)

{

  digitalWrite(10,HIGH);

    digitalWrite(11,LOW);

} //delay(1000); // Wait for 1000 millisecond(s)
 
 else

 {
  digitalWrite(10, LOW);

  digitalWrite(11, HIGH);


 }              

}
 
