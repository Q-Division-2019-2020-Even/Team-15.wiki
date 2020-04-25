void setup()
{
pinMode(1,OUTPUT) ;  //Logic pins are also set as output
pinMode(2,OUTPUT) ;
}

void loop()
{
//For Clock wise motion , 1 = High , 2 = Low
digitalWrite(1,HIGH) ;
digitalWrite(2,LOW) ;


//Clockwise for 3 secs
delay(3000) ;     

//For brake
digitalWrite(1,HIGH) ;
digitalWrite(2,HIGH) ;
delay(1000) ;

//For Anti Clock-wise motion 1 = LOW , 2 = HIGH
digitalWrite(1,LOW) ;
digitalWrite(2,HIGH) ;
delay(3000) ;

//For brake
digitalWrite(1,HIGH) ;
digitalWrite(2,HIGH) ;
delay(1000) ;
 }