Arduino Projekt: Blinkende Abstandserkennung mit LED

Eine LED blinkt, sobald ein Objekt näher als 100 cm an den Ultraschallsensor heran kommt. Je näher das Objekt heran kommt, um so schneller blinkt die LED


--> Ziel
    - Lernen: Arduino, Sensorik, Bedingungen, LEDs
    - Erstes Hardware-Projekt auf GitHub


--> Komponenten:
   - Arduino Uno R3 (hier von Miuzel)
   -  Breadboard
   -  Ultraschall Abstandssensor mit 4 Anschlüssen
   -  LED Grün
   -  Widerstand 220 Ohm
   -  Jumper (M-M)
   -  USB-Kabel

--> Schaltkreis via Tinkercad
![Schaltkreis](https://github.com/user-attachments/assets/8877c2a6-dc51-4682-ad6c-0289435b64fc)

 --> CODE
<img width="1248" height="552" alt="Code1" src="https://github.com/user-attachments/assets/d96696e8-8912-458d-b3b6-8b4c3c86e030" />
<img width="1264" height="590" alt="Code2" src="https://github.com/user-attachments/assets/c8e4fcaf-5ab0-4d41-a51d-90282a565a33" />
<img width="1260" height="628" alt="Code3" src="https://github.com/user-attachments/assets/0f563ac7-5901-4dca-a34d-60f076598011" />

--> Demo-Video
https://github.com/user-attachments/assets/5ff5af50-777c-494e-b93b-5dfba0484047

--> Zusammenfasung: Was passiert pro Durchlauf?
- Trigger Impuls (10µs) -> Sensor sendet Ultraschall
- pulseln() misst Echo-Zeit
- Zeit -> cm(/58.0)
   -> Schallgeschwindigkeit: 343m/s = 0,0343cm/µs
   -> Hin + Rückweg: 1cm -> 2cm Strecke ->58µs
   -> Daher: pulseln() / 58.0 = Abstand in cm
- Abstand wird gerundet + ausgegeben
- Wenn < 100cm -> LED blinkt (je näher, desto schneller)
- 50ms warten -> nächster Durchlauf


--> Quellen
- Schaltplan: Erstellt mit [Tinkercad](https://www.tinkercad.com) (Autodesk)  
- Ursprüngliches Projekt (ohne LED): Miuzei  DL Ordner  https://tinyurl.com/yc86mafj
- Code: Hilfe bei der Einbindung der LED von Grok
- Alles andere (Video, README): **Selbst erstellt im Rahmen meiner Umschulung zur Fachinformatikerin für Anwendungsentwicklung (IHK, seit 06/2025)**

Lizenz: MIT License – du darfst den Code frei nutzen, modifizieren und teilen.
