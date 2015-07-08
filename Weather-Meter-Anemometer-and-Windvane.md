#Introduction

weathermeter ใช้วัดความเร็วลม(Anemometer) และทิศทางลม(Windvane)

#Anemometer

การวัดความเร็วลมใช้หลักการของสวิตซ์ เมื่อใบพัดหมุนถึงจุดๆหนึ่งจะทำให้สวิตซืทำงาน ซึ่งความเร็วลมประมาณ 2.4km/h จะทำให้สวิซต์ทำงาน 1 ครั้ง ในเวลา 1 วินาที
         #include <TimerOne.h>
         int analogPin = A0;     // potentiometer wiper (middle terminal) connected to analog pin 3
         int val = 0;  
         int count = 0;
         float velocity=0;
         int check=0;

        void setup(){

        Serial.begin(9600);          //  setup serial
        Timer1.initialize(1000000);
        Timer1.attachInterrupt(calculation);

         }

        void loop(){
        delay(50);
        val = analogRead(analogPin);    // read the input pin
        if(val == 1023){
           count++;
        }
        if(check == 1){
           Serial.println(val);
           Serial.println(count);
           Serial.println(velocity);
           Serial.println("Km/h");
           check =0;
        } 
        }

       void calculation(){
       velocity = 2.4 * count;
       count = 0;
       check=1;

       }




