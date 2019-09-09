## Jour 2

- Première approche des cartes électroniques


- Création de carte électronique à l'aide d'Eagle
    - Commande en ligne des cartes personnalisées possible par :
        - [Seedstudio](https://www.seeedstudio.com/)
        - [JLCPCB](https://jlcpcb.com/)


  - Révision des lois électriques
    - Point sur le calcule des résistances


  - Prototypage électronique
      - Branchement d'une *LED* avec une *résistance*
      ![Branchement1](images/)
      - code simple pour faire clignoter une *LED*
      ``` C++
      void setup()
      {
        pinMode(13,OUTPUT);
      }

      void loop()
      {
        digitalWrite(13,HIGH);
        delay(1000);
        digitalWrite(13,LOW);
        delay(1000);
      }
      ```
      - Branchement de deux *LED* avec *résistances*
      ![Branchement2](images/)
      - code avec varible, incrémentation et si/sinon
      ``` C++
      const int pinLed = 13;
      const int pinLed2 = 12;
      boolean etat = true ;
      int mult = 1 ;

      void setup()
      {
        pinMode(pinLed, OUTPUT);
        pinMode(pinLed2, OUTPUT);
      }

      void loop()
      {
        digitalWrite(pinLed, !etat);
        delay(200 * mult);
        digitalWrite(pinLed, etat);
        delay(200 * mult);

        //Incrementation
        //mult = mult + 1;
        //mult++;
        //mult+=1;
        //mult+=2;

        //Si/sinon
        if {
        } (mult > 6)
        {
          mult = 1;
          digitalWrite(pinLed2, false);
        }
        else
        {
          if (mult >= 4) digitalWrite(pinLed2, true);

          mult++;
        }
        }
      ```
      - exemple de code avec *for*
      ```C++
      void loop()
      {
        for (int i=0;i<4;i++)
        {
          digitalWrite(pinLed, !etat);
          delay(200 * mult);
          digitalWrite(pinLed, etat);
          delay(200 * mult);
        }
      }
      ```
      - exemple de fonction
      ```C++
      void clignot();

      void setup()
      {}

      void loop()
      {}

      void clignot(int ti, int t2)
      {
        digitalWrite(pinLed, !etat);
        delay(t1);
        digitalWrite(pinLed2, etat);
        delay(t2);
      }
      ```
      -
