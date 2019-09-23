## Jour 4

  - Décryptage d'un code de capteur Infra-rouge fonctionnant sur une broche ***PWM***
````C++
const int analogInPin = A0;  
const int analogOutPin = 3;
int sensorValue = 0;        
int outputValue = 0;        
void setup() {
  Serial.begin(9600);
}
void loop() {
  sensorValue = analogRead(analogInPin);
  outputValue = map(sensorValue, 100, 730, 255, 0);
  analogWrite(analogOutPin, outputValue);
  Serial.print("sensor = ");
  Serial.print(sensorValue);
  Serial.print("\t output = ");
  Serial.println(outputValue);
  delay(2);
}
````
      - ``SerialBegin`` :
        - initie une connexion
        - unité : baud
      - ``AnalogWrite`` :
        - Uniquement sur port ***PWM***
        - Entre 0 et 255
        - Port digital mais permet avec un *map* d'avoir une variable

![pwm](images/pwm3.jpg)

  - interêt d'une broche ***PWM***
    - broche digital pouvant *simuler* l'envoie de valeurs d'une broche analogique
      - joue sur la résolution élevée de valeurs envoyées pour en créer une moyenne pouvant être fluctuante

![pwm](images/pwm1.jpg)

![pwm](images/pwm2.jpg)

  - Fonctionnement du capteur infra-rouge
    - ne se base pas sur le temps d'émission et de réception de l'onde émise mais sur l'angle avec lequel elle revient sur le capteur

![pwm](images/ir.jpg)

  - Test robot prototypé
    - test servomoteur avec des déplacement simple :
        - création d'une variable pour *avancer*
````C++
#include <Servo.h>
const int pinMotorG = 10;
const int pinMotorD = 9;
Servo motorG;
Servo motorD;
int avG = 0;
int avD = 180;
void setup()
{
  motorG.attach(pinMotorG);
  motorD.attach(pinMotorD);
}
void loop()
{
  motorG.write(avG);
  motorD.write(avD);
}
````

        - création de variable pour *reculer*
        ````C++
        #include <Servo.h>
        const int pinMotorG = 10;
        const int pinMotorD = 9;
        Servo motorG;
        Servo motorD;
        int arrG = 180;
        int arrD = 0;
        void setup()
        {
          motorG.attach(pinMotorG);
          motorD.attach(pinMotorD);
        }
        void loop()
        {
          motorG.write(arrG);
          motorD.write(arrD);
        }
        ````
        - création de variable pour l'*arret*
        ````C++
        #include <Servo.h>
        const int pinMotorG = 10;
        const int pinMotorD = 9;
        Servo motorG;
        Servo motorD;
        int arretG = 95;
        int arretD = 90;
        void setup()
        {
          motorG.attach(pinMotorG);
          motorD.attach(pinMotorD);
        }
        void loop()
        {
          motorG.write(arretG);
          motorD.write(arretD);
        }
        ````
      - création de fonction de *déplacement* à partir des variables de *déplacement*
      ````C++
      #include <Servo.h>
      const int pinMotorG = 10;
      const int pinMotorD = 9;
      void setMotorSpeed (int speedG, int speedD, int temps);
      Servo motorG;
      Servo motorD;
      int avG = 0;
      int avD = 180;
      int arrG = 180;
      int arrD = 0;
      int arretG = 95;
      int arretD = 90;
      void setup()
      {
        motorG.attach(pinMotorG);
        motorD.attach(pinMotorD);
      }
      void loop()
      {
      setMotorSpeed (0, 0, 1000); //arret
      setMotorSpeed (-100, -100, 1000); // recule
      setMotorSpeed (100, 100, 1000); // avance
      }
      void setMotorSpeed (int speedG, int speedD, int temps)
      {
        speedG = map(speedG, -100, 100, arrG, avG);
        if (speedG >= 80 && speedG <= 100) speedG = arretG;
        speedD = map(speedD, -100, 100, arrD, avD);
        if (speedD >= 80 && speedD <= 100) speedD = arretD;
        motorG.write(speedG);
        motorD.write(speedD);
        delay(temps);
      }
      ````      
      - création de fonction de test de déplacement à partir de l'utilisation du capteur infra-rouge, dela fonction de *déplacement* et de la fonction *chenillard* utilisant les *LED*
````C++
#include <Servo.h>
const int pinMotorG = 10;
const int pinMotorD = 9;
const int pinServo = 8;
int waiTime = 1000;
Servo motorG;
Servo motorD;
Servo servo;
void setMotorSpeed (int speedG, int speedD, int temps);
void chenillard ();
void testDeplacement ();
int arrG = 180;
int arrD = 0;
int avG = 0;
int avD = 180;
int arretG = 95;
int arretD = 90;
int pinLed[] = {7, 6, 5, 4, 3, 2};
int waitTimeLed = 50;
const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to
int sensorValue = 0;        // value read from the pot
void setup()
{
  motorG.attach(pinMotorG);
  motorD.attach(pinMotorD);
  servo.attach(pinServo);
  for (int i = 0; i < 6; i++)
    pinMode(pinLed[i], HIGH);
}
void loop()
{
  // read the analog in value:
  sensorValue = analogRead(analogInPin);
  if (sensorValue >= 300)
  {
    setMotorSpeed (0, 0, 1000);
    chenillard();
    setMotorSpeed (-100, -100, 1000);
    setMotorSpeed (-100, 100, 500);
  }
  else
  {
    setMotorSpeed (20, 20, 1000);
  }
  //testDeplacement ();
}
void setMotorSpeed (int speedG, int speedD, int temps)
{
  speedG = map(speedG, -100, 100, arrG, avG);
  if (speedG >= 80 && speedG <= 100) speedG = arretG;
  speedD = map(speedD, -100, 100, arrD, avD);
  if (speedD >= 80 && speedD <= 100) speedD = arretD;
  motorG.write(speedG);
  motorD.write(speedD);
  delay(temps);
}
void chenillard ()
{
  for (int i = 0; i < 6; i++)
  {
    digitalWrite(pinLed[i], HIGH);
    delay(waitTimeLed);
  }
  for (int i = 0; i < 6; i++)
  {
    digitalWrite(pinLed[i], LOW);
    delay(waitTimeLed);
  }
}
void testDeplacement ()
{
    // test avance
  setMotorSpeed(100, 100, 1000);
  setMotorSpeed(0, 0, 1000);
  chenillard();
  setMotorSpeed(-100, -100, 1000);
  setMotorSpeed(0, 0, 1000);
  chenillard();
  // test rotation
  setMotorSpeed(100, -100, 500);
  setMotorSpeed(0, 0, 1000);
  chenillard();
  setMotorSpeed(-100, 100, 500);
  setMotorSpeed(0, 0, 1000);
  chenillard();
}

![pwm](images/bot.jpg)
