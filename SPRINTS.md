SPRINT 1
Sub system name: minute representation

fabrication plan:
we will take foam sheet and cut it into a circle shaped disk and drill a hole at the centre and then drill two more holes at the side for fixing the stepper motor and then after the drilling process we will make a needle for indication of minutes.
we will fix stepper motor first and then we will attach the needle to the stepper motor an dafter thet we need to calculate the angle between 1 minute and then apply the same in program.
program:



#include<Stepper.h>

int in1Pin = 2;
int in2Pin = 3;
int in3Pin = 4;
int in4Pin = 5;
int in5Pin =8;
int in6Pin=9;
int in7Pin=10;
int in8Pin=11;
int in9Pin=7;
int i;
Stepper motormin(512,in1Pin,in2Pin,in3Pin,in4Pin);
Stepper motorhr(512,in5Pin,in6Pin,in7Pin,in8Pin);
void setup()
{
  pinMode(in1Pin,OUTPUT);
  pinMode(in2Pin,OUTPUT);
  pinMode(in3Pin,OUTPUT);
  pinMode(in4Pin,OUTPUT);
  pinMode(in5Pin,OUTPUT);
  pinMode(in6Pin,OUTPUT);
  pinMode(in7Pin,OUTPUT);
  pinMode(in8Pin,OUTPUT);
  pinMode(7,INPUT);
  Serial.begin(9600);

  motormin.setSpeed(5);
  motorhr.setSpeed(10);
}
  void loop()
  {
  for(i=0;i<=11;i++)
  {
  motormin.step(170);
  delay(300000);
  }
  if(digitalRead(7)==1)
  { 
   motorhr.step(85);
  }
  }




![sprint 1](https://github.com/C-Division-2019-2020-Odd/Repo-09/blob/master/WhatsApp%20Image%202019-12-10%20at%207.50.16%20AM.jpeg)
 