##Jour 3

- Retour sur le code du Chenillard
- explication des tableaux de fonction
!(images/)

- Explication du fonctionnement des servomoteurs
- type de câblage
!(images)
- type d'alimentation
!(images)

- Explication du rôle des condensateurs
!(images)

- Exercice d'utilisation des servomoteurs
- prototypage du circuit sur *Tinkercad*(https://www.tinkercad.com/dashboard?type=circuits&collection=designs)
- utilisation d'une librairie dédiée aux servomoteurs
```C++
#include <Servo.h>
```
- exemple de code pour l'utilisation de servomoteur
``` C++
#include <Servo.h>

const int pinServo1 = 7;
const int pinServo2 = 6;
const int pinServo3 = 5;

Servo servo1;
Servo servo2;
Servo servo3;

void setup()
{
 servo1.attach(pinServo1);
 servo2.attach(pinServo2);
 servo3.attach(pinServo3);
  
}

void loop()
{
servo1.write(180);
servo2.write(0);
servo3.write(90);
delay(1000);
servo1.write(0);
servo2.write(0);
servo3.write(0);
delay(1000);
}
```
