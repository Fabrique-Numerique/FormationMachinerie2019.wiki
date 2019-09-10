## Jour 2
**A faire pour la fois prohaine**

- [ ] Chenillar - 6 *LED*
  - [X] Plan circuit imprimé sur *Fitzing*
    ![plan](images/Chenillard.jpg)
  - [ ] Réaliser le circuit sur une *Breadboard*
    ![Breadboard](images/montage.jpg)
  - [x] Réaliser un Chenillar version ***vague***

    ````C++

    int pinLed[] = {13, 12, 11, 10, 9, 8};
    int waitTime = 500;
    void setup()
    {
      for (int i = 0; i < 6; i++)
      pinMode(pinLed[i], HIGH);
    }
    void loop()
    {
      for (int i = 0; i < 6; i++)
      {
        digitalWrite(pinLed[i], HIGH);
        delay(waitTime);
      }
      for (int i = 0; i < 6; i++)
      {
        digitalWrite(pinLed[i], LOW);
        delay(waitTime);
      }
    }
    ````

  - [x] Réaliser un Chenillar version ***chargement***

```` C++
      int pinLed[] = {13, 12, 11, 10, 9, 8};
      int waitTime = 500;
      boolean lum = HIGH;
      void setup()
      {
        for (int i = 0; i < 6; i++)
          pinMode(pinLed[i], lum);
      }
      void loop()
      {
      for (int i = 0; i < 6; i++)
      {
        digitalWrite(pinLed[i], lum);
        delay(waitTime);
      }
      for (int i = 0; i < 6; i++)
      {
        digitalWrite(pinLed[i], !lum);
        delay(waitTime);
      }
````

  - [x] Code avec une fonction *delay*
  - [ ] Code avec une fonction *delay*, *Sens* et *Type*

  - [x] MAJ GitHub
    - [x] Page ***Arduino***
    - [x] Page ***Fritzing***
    - [x] To do list
