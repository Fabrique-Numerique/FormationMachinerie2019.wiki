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
    - test servomoteur
      - déplacement simple :
        - création d'une variable pour avancer
        - création d'une variable pour l'arret
        - création d'une variable pour la rotation
      - création d'une fonction de déplacement à partir des variables de déplacement
      - création d'une fonction de test de déplacement à partir de la fonction de déplacement

![pwm](images/bot.jpg)
