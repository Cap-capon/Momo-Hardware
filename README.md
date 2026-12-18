# Momo-Hardware

**Deutsch** · [English](#english) (English version below)

Hier liegen die Druckdateien von Momo, einem zweibeinigen Roboter auf Basis von
[Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini). Es sind dieselben Teile wie auf MakerWorld ([Link](https://makerworld.com/de/models/3805812)), dazu STEP-Dateien
für alle, die etwas ändern wollen.

<p align="center">
  <img src="bilder/momo_foto_vorn.jpg" alt="Der gebaute Momo / Momo, fully built" width="36%">
  <img src="bilder/01_robot_front.jpg" alt="Momo im CAD / Momo in CAD" width="56%">
</p>

## Herunterladen

Alles auf einmal: **Code → Download ZIP**. Einzelne Teile öffnest du im Ordner `stl/` und lädst sie mit „Download raw file“.

| Ordner | Inhalt |
|---|---|
| `bambu_projekte/` | fertige Platten für Bambu Studio, je Paket ein Projekt; `Momo_alle_Teile.3mf` enthält alle Platten |
| `stl/` | 96 STL-Dateien nach Paketen, die Zahl vorn im Namen ist die Stückzahl (`4x_leg_spacer.stl` also viermal drucken) |
| `step/` | 79 STEP-Dateien unserer eigenen und geänderten Teile zum Weiterkonstruieren |
| `alternativ/` | filigrane Variante vom Elektronikfach im Unterarm |

Aufbauanleitung (Deutsch und Englisch), Anschlussbuch und Teileliste liegen im Repo
[Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung).

## Die Pakete

![Paket 1: Beine und Hals / legs and neck](bilder/10_parts_legs_neck.jpg)
![Paket 2: Arme / arms](bilder/11_parts_arms.jpg)
![Paket 3: Rumpf / body](bilder/12_parts_torso.jpg)
![Paket 4: Kopf / head](bilder/13_parts_head.jpg)
![Paket 5: Schwarze Teile / black parts](bilder/14_parts_carbon.jpg)

| Paket | Teile | Material |
|---|---|---|
| 0 Probeteil | ein Beinteil, um Servo, Horn und Einsätze zu prüfen | PETG |
| 1 Original-Körper | Beine, Füße, Rahmen unten, Halsplatten, Kopfring | PETG-GF weiß, Sohlen TPU |
| 2 Arme | Schulterbügel, Oberarm, Ellbogen, Unterarm, Handgelenk | PETG-GF weiß, Greifer-Pads TPU |
| 3 Rumpf | Bauchdeckel, Rahmen oben, Hals-Bügel, Akkuhalter, Rucksack | PETG-GF weiß, PETG blau, Not-Aus TPU |
| 4 Kopf | Kopfschale, Deckel, Bodenplatte, Schallwände, Antennen, Blende | PETG-GF weiß, PETG-CF, Antennenkugeln TPU |
| 5 Schwarze Teile | Schulterjoch, Front mit Akkufach, Jetson-Rahmen, Hände, Finger | PETG-CF schwarz |
| 6 Prüfstand | Halter und Pendelarme zum Messen der Servos (optional) | PETG |
| 7 Ständer | Boden, Vorderfuß, Säule, Sattel, vordere Stütze, drei Distanzplatten | PETG |

## Der Ständer

<p align="center">
  <img src="bilder/staender_mit_momo.jpg" alt="Momo auf dem Ständer, die Füße hängen frei / Momo on the stand, feet off the ground" width="48%">
  <img src="bilder/staender_teile.jpg" alt="Die Teile vom Ständer / Parts of the stand" width="48%">
</p>
<p align="center">
  <img src="bilder/staender_foto_schraeg_vorn.jpg" alt="Der gedruckte Ständer / The printed stand" width="31%">
  <img src="bilder/staender_foto_unterseite.jpg" alt="Unterseite mit Gummifüßen / Underside with rubber feet" width="31%">
  <img src="bilder/staender_foto_momo_auf_staender.jpg" alt="Momo sitzt auf dem gedruckten Ständer / Momo sitting on the printed stand" width="31%">
</p>
<p align="center">Die Fotos zeigen den Druck noch ohne die vordere Stütze / The photos show the print without the front support</p>

Ohne Strom sackt Momo zusammen. Auf dem Ständer liegt er mit Bauch und Rucksack auf, die Beine hängen frei, und die Füße sind 45 mm über
dem Boden. So lassen sich die Servos einlernen und Bewegungen testen. Die Ladebuchse bleibt frei. Der Ständer
ist gedruckt und trägt Momo mit seinen knapp 5 kg, einen längeren Belastungstest gibt es noch nicht.

**Neu (14.12.2026): vordere Stütze.** Ohne sie gibt der Sattel vorne nach. Die Stütze steht auf dem Boden, trägt den Sattel vorn und braucht keine
Schrauben. Im Rechenmodell nickt der Sattel bei einem Stoß nach vorn damit 0,3° statt 2,8°. Sie ist im CAD geprüft, aber noch nicht gedruckt.
Alle anderen Teile sind unverändert. Wer den Ständer schon hat, druckt nur die letzte Platte aus dem Projekt von Paket 7 nach.

Auf MakerWorld: [Ständer für Roboter Momo](https://makerworld.com/de/models/3808408).

- Druck: PETG, 4 Wände, 20 % Gyroid, keine Stützen. Der Boden ist 248 × 240 mm groß, die Säule 246 mm hoch.
- Schrauben M3: 10 × 14 mm und 2 × 8 mm, dazu 12 Gewindeeinsätze M3 (Ø 4,0 × 5,7 mm) und 6 Gummifüße Ø 12 mm.
- Einsätze: 6 hinten in den Sattel, 4 von unten in die Säule, 2 von unten in den Vorderfuß.
- Zusammenbau: Vorderfuß von unten an den Boden (2 × M3 × 8), Säule von unten auf den Boden (4 × M3 × 14), Sattel von hinten durch die
  Säule (6 × M3 × 14), zuletzt die Gummifüße. Momo von vorn auf den Sattel setzen.
- Vordere Stütze: vor der Montage vom Sattel auf den Mittelsteg setzen, die Lippen greifen in die vorderen Fenster vom Boden. Der Sattel liegt dann zwischen den
  Wangen. Zum Nachrüsten den Sattel kurz abschrauben.
- Jede Distanzplatte zwischen Boden und Säule hebt Momo um 10 mm. Die vier Schrauben dort sind dann 25, 35 oder 45 mm lang. Die vordere Stütze passt
  nur ohne Distanzplatten.

## Drucken

- Eingestellt für Bambu Lab P1S, Düse 0,4 mm, Bett 256 × 256 mm. Bei kleinerem Bett die STL nehmen und neu anordnen.
- Mit Paket 0 anfangen und die Passung prüfen, dann 1, 3, 4 und 5, zuletzt die Arme (2).
- Die Stützen haben eine Kontaktschicht aus PLA ohne Abstand. In dem Slot muss wirklich PLA stecken, sonst schweißt die Stütze an.
- Die Stütze im Käfig des Hals-Bügels als Block herausziehen. Beim Heraushebeln ist uns der Bügel gebrochen.
- PETG-GF und PETG-CF brauchen eine gehärtete Düse.
- Gewindeeinsätze: ruthex M2, M2,5 und M3.

## Was am Original geändert wurde

Geändert sind Unterschale, Bauchdeckel, Rahmen oben, Front, Kopf-Roll-Halter und der Ring `head_yaw_to_roll`. Der Hals-Bügel ersetzt
`head_pitch_to_yaw`, schlankere Abdeckungen ersetzen `left_cache` und `right_cache`. Arme, Kopf, Rucksack, Schulterjoch,
Prüfstand und Ständer sind neu. Die übrigen Teile von Paket 1 sind unverändert, ihre Quelldateien liegen beim
[Original](https://github.com/apirrone/Open_Duck_Mini). Für Hals-Bügel v5 und Ring v5 gibt es bisher nur STL.

## Lizenz

Apache 2.0 (`LICENSE`), Herkunft der Teile in `NOTICE`.

## Das Projekt Momo

![Momo im CAD, vorne](bilder/01_robot_front.jpg)

Momo ist ein etwa 49 cm großer, zweibeiniger Roboter auf Basis von [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini)
von Antoine Pirrone. Die Beine stammen vom Original. Dazu kommen zwei Arme mit Greifern, ein Würfelkopf mit
5″-Touchdisplay als Gesicht, Kamera, Mikrofone, Lautsprecher, zwei bewegliche Antennen und ein Rucksack für ein NVIDIA Jetson.
Hören, Verstehen, Sprechen, Sehen und Gedächtnis laufen auf dem Roboter, ohne Cloud.

### Software

| Repo | Inhalt |
|---|---|
| [Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard) | Gehirn-Software für den Jetson mit dem Dashboard im Browser, Inbetriebnahme, Firmware, Prüfsuite, Anleitungen und Teileliste |
| [Momo-Studio](https://github.com/Cap-capon/Momo-Studio) | Digitaler Zwilling: Momo als MuJoCo-Modell, Studio im Browser, Training der Laufpolicy |
| [Momo-Spine](https://github.com/Cap-capon/Momo-Spine) | Rückenmark auf dem Raspberry Pi: Laufen, Gleichgewicht, Reflexe, Leitung zum Jetson |
| [Momo-Hardware](https://github.com/Cap-capon/Momo-Hardware) | Druckdateien: STL, Bambu-Studio-Projekte und STEP-Dateien |

Die Druckdateien liegen auch auf MakerWorld ([Link](https://makerworld.com/de/models/3805812)).

### Videos

<p align="center">
  <a href="https://youtu.be/IfxdehQvkIY"><img src="bilder/video_laufen_lernen.jpg" alt="Video: My robot learns to walk in Unreal Engine first" width="70%"></a>
</p>
<p align="center">
  <a href="https://youtu.be/sEM6cMlf3gU"><img src="bilder/video_training.jpg" alt="Video: My robot fell 176 times in one night, this is how he learns to walk" width="45%"></a>
  <a href="https://youtu.be/ZptQTxMdi90"><img src="bilder/video_trainingsraum.jpg" alt="Video: 3 centimeters are too high for my robot, now he has a training room" width="45%"></a>
</p>
<p align="center">
  <a href="https://youtube.com/shorts/BzE-x8MvPJA"><img src="bilder/short_fusion.jpg" alt="Short: From sketch to real robot" width="22%"></a>
  <a href="https://youtube.com/shorts/3jip40DY8Pk"><img src="bilder/short_hinfallen.jpg" alt="Short: Falling doesn't count in Unreal Engine" width="22%"></a>
  <a href="https://youtube.com/shorts/EisUNX_PUuY"><img src="bilder/short_arme.jpg" alt="Short: My robot thinks he has no arms" width="22%"></a>
</p>

Alle Videos der Reihe: [Playlist „Momo: Mein Roboter lernt laufen“](https://www.youtube.com/playlist?list=PLMTWflSGlIiM).

Bauen und Training: [BRAINCRAFT X](https://www.youtube.com/@BRAINCRAFT-X). Momos eigener Kanal: [Momo-Robot](https://www.youtube.com/@Momo-Robot).

### Stand

Momo ist ein laufendes Projekt, kein fertiger Bausatz.

- Komplett zusammengebaut: Beine, Rumpf, Hals, Kopf mit Gesicht, Kamera und Mikrofonen, Antennen, zwei Arme mit Greifern.
- In Betrieb: Gehirn-Software mit Dashboard (Hören, Sprechen, Sehen, Gedächtnis), Gesicht, Rückenmark.
- Laufen: Die Laufpolicy für Momo wird im digitalen Zwilling trainiert (Repo [Momo-Studio](https://github.com/Cap-capon/Momo-Studio)). Die Gelenke sind eingerichtet, ein erstes Stehmodell wird am Roboter getestet. Laufen ist am Roboter noch gesperrt.
- Greifen: mechanisch fertig, Software folgt.
- Studio und Training werden laufend weiterentwickelt; die Repositories werden aus dem Projekt neu erzeugt.

### Warum er so gebaut ist und wo er schwächelt

Der Akku ist nach wie vor das schwächste Glied. Geplant waren zuerst zwei Packs im Bauch mit zusammen 97 Wh. Reingepasst hat am Ende
ein einziges 3S-Pack aus drei Molicel M65A, rund 70 Wh, direkt hinter der Front. Etwas Besseres bekommen wir dort nicht unter. Eine
vierte Zelle in Reihe geht nicht, weil die Servos nur 12,6 V vertragen. Die Laufzeit ist eine Rechnung vom Oktober, ein bis zwei
Stunden, je nachdem, wie viel er sich bewegt. Gemessen ist sie noch nicht, und auch nicht, wie weit die Spannung einbricht, wenn alle
Beinservos gleichzeitig ziehen. Zum Wechseln schraubt man die Front ab. Eine Akkuklappe gibt es nicht, weil Klappen bei Stürzen aufgehen.

Der Not-Aus schaltet alles ab, auch den Jetson. Schöner wäre es, nur die Motoren zu trennen, aber für Relais und zusätzliche Kabel war
kein Platz. Wenn es geht, den Jetson vorher herunterfahren.

Momo wiegt etwa 4,7 kg, das Original 2,1 kg. Die 12-V-Servos sind stärker (laut Datenblatt 30 statt 19,5 kg·cm), das gleicht es aber
nicht ganz aus. Der Laufalgorithmus des Originals ist für einen viel leichteren Roboter trainiert, deshalb braucht Momo einen eigenen.

Kopf und Hals wiegen mit Kabeln 1,3 kg, und der erste Hals-Bügel ist gebrochen. Version 5 ist kräftiger und lässt den Kabeln mehr Platz.
Die Halter für die Elektronik sind aus PETG-GF und nicht aus PETG-CF, weil Kohlefaser leitet.

Angefangen hat Momo mit einem Orin Nano mit 8 GB. Sprache, Sehen und Sprachmodell gleichzeitig waren dafür zu viel, jetzt ist es ein
Orin NX mit 16 GB. Das Laufen liegt auf einem eigenen Raspberry Pi, damit ein Absturz der KI nie bei den Beinen ankommt.

### Aufbau

```
                 ┌──────────── Kopf ─────────────┐
                 │ CrowPanel 5″ (Gesicht, Touch) │
                 │ USB-Kamera · ReSpeaker Lite   │
                 │ 2 Lautsprecher · 2 Antennen   │
                 └──────────────┬────────────────┘
                                │ USB
┌──────────── Gehirn ───────────┴───────┐   UART   ┌──────── Rückenmark ────────┐
│ NVIDIA Jetson Orin NX 16 GB           │◄────────►│ Raspberry Pi Zero 2 W      │
│ Hören (whisper.cpp), Denken           │          │ Laufen, Gleichgewicht,     │
│ (llama.cpp), Sprechen, Sehen,         │          │ Reflexe, Not-Halt          │
│ Gedächtnis, Dashboard (Port 8080)     │          │ BNO055 · Fußschalter       │
│ Arme 12 V über Bus-Adapter            │          │ INA226 · Beine und Hals    │
└───────────────────────────────────────┘          └────────────────────────────┘
```

- **Gehirn** (Repo [Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard)): Spracherkennung, Sprachmodell, Stimme, Gesichts- und Stimmerkennung, Weckwort „Momo“,
  Gedächtnis als kleines Wiki, Alltagsfunktionen (Wecker, Erinnerungen, Wetter, Musik), Spiele, Controller-Steuerung.
  Optional darf Momo für schwierige Fragen ein eigenes großes Sprachmodell im Netz fragen (abschaltbar).
- **Rückenmark** (Pi Zero 2 W): Laufpolicy, Lage, Fußschalter, Akkustrom. Laufen und Reflexe hängen nie an der KI;
  hängt das Jetson, hält das Rückenmark den Roboter. Software im Repo [Momo-Spine](https://github.com/Cap-capon/Momo-Spine).
- **Gesicht**: ELECROW CrowPanel Advance 5.0 mit 49 Grundausdrücken, Firmware als Binärdatei in `gesicht_firmware/` im Repo Momo-Dashboard.
- **Sensorik vorn**: ESP32-S3 mit VL53L5CX, 4 × VL53L1X und Ultraschall (`esp32_front/` im Repo Momo-Dashboard).
- **Strom**: 3S Li-Ion (Molicel 21700) mit BMS, Hauptsicherung 15 A, Strommesser INA226, Not-Aus als XT60-Brücke im Rücken
  (trennt den ganzen Roboter vom Akku), Hauptschalter, Lötbaum mit Goldsteckern, Abgänge mit eigenen Sicherungen.

### Neu gegenüber dem Original

- **Arme**: je Arm 5 Servos (3 × STS3215 12 V, 2 × STS3032 5 V aus einem Step-down im Unterarm), Schulter im Schulterjoch gelagert,
  Kabel innen geführt, Greifer mit kugelgelagertem Finger und TPU-Pads.
- **Kopf**: Würfelkopf mit 5″-Touchdisplay als Gesicht, USB-Kamera 105°, ReSpeaker Lite (2 Mikrofone), 2 Lautsprecher 40 mm in
  eigenen Kammern, 2 Antennen auf STS3032.
- **Rumpf**: breitere Bauchwanne mit Hauptschalter, Akku vorn in der Front, Rucksack und Rückenhaube für das Jetson,
  Elektronikträger im Bauch.
- **Hals**: verstärkter Hals-Bügel für Köpfe über 1 kg, Kabelkanal zum Kopf.
- **Sicherheit**: Not-Aus im Rücken, Strommessung, getrennte Sicherungen je Abgang.

![Momo von hinten: Rucksack für das Jetson, Arme mit Greifern](bilder/02_robot_back.jpg)

### Hardware (Hauptteile)

| Bereich | Teile |
|---|---|
| Antrieb | 20 × Feetech STS3215 12 V (10 Beine, 4 Hals/Kopf, 6 Arme), 6 × Feetech STS3032 (4 Arme, 2 Antennen), 2 × Waveshare Bus Servo Adapter (A) |
| Gehirn | NVIDIA Jetson Orin NX 16 GB auf dem Träger des Orin Nano Super Developer Kit (Orin Nano 8 GB geht, der Speicher wird knapp), NVMe-SSD |
| Rückenmark | Raspberry Pi Zero 2 W, Adafruit BNO055, Fußschalter, INA226 |
| Kopf | ELECROW CrowPanel Advance 5.0, Seeed ReSpeaker Lite mit XIAO ESP32S3, USB-Kamera 105°, 2 Lautsprecher 40 mm 4 Ω |
| Strom | 3S Li-Ion aus Molicel INR21700-M65A, BMS 3S 40 A, Sicherungen 15 A / 5 A / 3 A, Step-down Mini560 5 V |
| Mechanik | Kugellager 6804ZZ, 6805ZZ, 6802ZZ, 623ZZ, 6701ZZ, Gewindeeinsätze M2/M2,5/M3, Zylinderschrauben |

Alle Kaufteile mit Menge, Zweck, Shop-Link und Preis: [`anleitung/Momo_Teileliste_DE-EN.pdf`](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung) (auch als CSV).
Gedruckt wird in PETG-GF, PETG-CF, PETG und TPU auf einem Bambu Lab P1S (Bett 256 × 256 mm).

### Anleitungen

Ordner [`anleitung/`](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung):

| Datei | Inhalt |
|---|---|
| `Momo_Aufbauanleitung_DE_v1.9.pdf` | 38 bebilderte Schritte, Schrauben, Einsätze, Werkzeug und Anschlüsse je Schritt, Prüfung vor dem ersten Einschalten |
| `Momo_Assembly_Guide_EN_v1.9.pdf` | dieselbe Anleitung auf Englisch |
| `Momo_Bau-und-Anschlussbuch_DE_v1.9.pdf` | zusätzlich Kabel- und Anschlussplan Pin für Pin, Software, Servo-Konfiguration, Inbetriebnahme |
| `Momo_Teileliste_DE-EN.pdf` / `.csv` | alle Kaufteile, Deutsch und Englisch |

Der Kabelplan ist der des ersten Momo und als Beispiel gedacht.

### Mitmachen

Fehler gefunden, ein Teil passt nicht oder ein Schritt in der Anleitung ist unverständlich? Mach ein Issue im passenden Repo auf. Pull
Requests sind auch willkommen, und manches lässt sich ohne Roboter ausprobieren. Am meisten Hilfe brauchen wir beim Akku und beim
Laufen auf dem echten Roboter. Wie es abläuft, steht in [`CONTRIBUTING.md`](CONTRIBUTING.md).

### Datenschutz

Gedächtnis, Gesichter, Stimmabdrücke und Protokolle bleiben auf dem Roboter (`/opt/momo/…`) und gehören nicht in dieses Repository.
Momo merkt sich etwas über Menschen nur mit deren Erlaubnis, im Gäste-Modus gar nichts. Ein neu eingerichteter Momo kennt
niemanden, keinen Ort und keinen Erbauer; er lernt alles selbst. Unter Einstellungen → Erweitert lässt sich sein ganzes Gedächtnis
löschen (Haken setzen, Knopf drücken, LÖSCHEN oder ERASE eintippen). Die Prüfsuite nutzt erfundene Namen.

### Sicherheit

- Li-Ion-Akku nur mit BMS und Sicherung, Laden unter Aufsicht in einer LiPo-Tasche.
- Erste Tests am Labornetzteil mit Strombegrenzung, Roboter aufgehängt oder auf dem Prüfstand.
- Laufen und Reflexe nie an die KI hängen. Nichts in dieser Software darf den Not-Aus umgehen.

### Herkunft und Lizenz

Basiert auf [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini) und
[Open_Duck_Playground](https://github.com/apirrone/Open_Duck_Playground) von Antoine Pirrone, Apache License 2.0.
Momo-Software, Teile und Anleitungen: Apache License 2.0 (`LICENSE`). Fremddateien und ihre Lizenzen: `NOTICE`.

Entwickelt von Steffen Huntscha (Koreva eG, Magdeburg), gedruckt bei elbe3D.

---

---

<a id="english"></a>
## Momo-Hardware (English)

These are the print files for Momo, a bipedal robot based on [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini). They are
the same parts as on MakerWorld ([link](https://makerworld.com/de/models/3805812)), plus STEP files for anyone who wants to change something.

### Download

Everything at once: **Code → Download ZIP**. For single parts, open the `stl/` folder and use "Download raw file".

| Folder | Contents |
|---|---|
| `bambu_projekte/` | ready-made plates for Bambu Studio, one project per package; `Momo_alle_Teile.3mf` has all plates |
| `stl/` | 96 STL files by package, the number in front is the quantity (print `4x_leg_spacer.stl` four times) |
| `step/` | 79 STEP files of our own and modified parts |
| `alternativ/` | a lighter version of the electronics bay in the forearm |

Assembly guide (English and German), wiring book (German) and parts list are in
[Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung).

### Packages

Pictures of all parts are in the German section above.

| Package | Parts | Material |
|---|---|---|
| 0 Test part | one leg part to check servo, horn and inserts | PETG |
| 1 Original body | legs, feet, lower frame, neck plates, head ring | PETG-GF white, TPU soles |
| 2 Arms | shoulder bracket, upper arm, elbow, forearm, wrist | PETG-GF white, TPU gripper pads |
| 3 Body | belly cover, upper frame, neck bracket, battery holder, backpack | PETG-GF white, PETG blue, TPU e-stop |
| 4 Head | head shell, lid, base plate, baffles, antennas, bezel | PETG-GF white, PETG-CF, TPU antenna balls |
| 5 Black parts | shoulder yoke, front with battery bay, Jetson frame, hands, fingers | PETG-CF black |
| 6 Servo test rig | holders and pendulum arms for measuring the servos (optional) | PETG |
| 7 Robot stand | base, front foot, column, saddle, front support, three spacer plates | PETG |

### The robot stand

Without power, Momo collapses. On the stand he rests on his belly and backpack, his legs hang free and his feet are 45 mm off the ground,
so you can calibrate the servos and try out movements. The charging port stays accessible. The stand is printed and holds Momo at just
under 5 kg. We have not done a longer load test yet.

**New (14 Dec 2026): front support.** Without it, the saddle gives way at the front. The support stands on the base, carries the front of the saddle and
needs no screws. In the simulation, a push to the front now tilts the saddle by 0.3° instead of 2.8°. It is checked in CAD but not printed yet.
All other parts are unchanged. If you already have the stand, just print the last plate of the package 7 project.

On MakerWorld: [Stand for robot Momo](https://makerworld.com/en/models/3808408).

- Printing: PETG, 4 walls, 20 % gyroid, no supports. The base is 248 × 240 mm, the column is 246 mm tall.
- M3 screws: 10 × 14 mm and 2 × 8 mm, plus 12 M3 heat-set inserts (Ø 4.0 × 5.7 mm) and 6 rubber feet, Ø 12 mm.
- Inserts: 6 into the back of the saddle, 4 into the column from below, 2 into the front foot from below.
- Assembly: front foot to base from below (2 × M3 × 8), column to base from below (4 × M3 × 14), saddle from behind through the column
  (6 × M3 × 14), then the rubber feet. Place Momo on the saddle from the front.
- Front support: place it on the centre bar before you mount the saddle, the lips go into the front windows of the base. The saddle then sits between its
  cheeks. To add it later, unscrew the saddle for a moment.
- Each spacer plate between base and column raises Momo by 10 mm. The four screws there then need to be 25, 35 or 45 mm long. The front support only fits
  without spacer plates.

### Printing

- Set up for Bambu Lab P1S, 0.4 mm nozzle, 256 × 256 mm bed. For smaller beds, use the STL files and re-arrange them.
- Print package 0 first and check the fit, then 1, 3, 4 and 5, the arms (2) last.
- Supports use a PLA interface with zero gap. Load real PLA into that slot, otherwise the support fuses to the part.
- Pull the support out of the neck bracket cage as one block. Ours broke when we pried it out.
- PETG-GF and PETG-CF need a hardened nozzle.
- Heat-set inserts: ruthex M2, M2.5 and M3.

### Changes to the original

Modified: lower shell, belly cover, upper frame, front, head roll mount and the ring `head_yaw_to_roll`. The neck bracket replaces
`head_pitch_to_yaw`, slimmer covers replace `left_cache` and `right_cache`. Arms, head, backpack, shoulder yoke, servo test rig and robot
stand are new.
The other parts of package 1 are unchanged, their source files are in the
[original repo](https://github.com/apirrone/Open_Duck_Mini). Neck bracket v5 and ring v5 are STL only so far.

**License:** Apache 2.0, origin of the parts in `NOTICE`.

## The Momo project

Momo is a bipedal robot, about 49 cm tall, based on [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini) by Antoine Pirrone.
The legs come from the original. Added: two arms with grippers, a cube head with a 5″ touch display as face, camera,
microphones, speakers, two moving antennas and a backpack for an NVIDIA Jetson. Listening, understanding, speaking, vision and memory
run on the robot, without cloud.

### Software

| Repo | Contents |
|---|---|
| [Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard) | Brain software for the Jetson with the browser dashboard, bring-up, firmware, test suite, build guides and parts list |
| [Momo-Studio](https://github.com/Cap-capon/Momo-Studio) | Digital twin: Momo as a MuJoCo model, browser studio, walking-policy training |
| [Momo-Spine](https://github.com/Cap-capon/Momo-Spine) | Spinal cord on the Raspberry Pi: walking, balance, reflexes, link to the Jetson |
| [Momo-Hardware](https://github.com/Cap-capon/Momo-Hardware) | Print files: STL, Bambu Studio projects and STEP files |

The print files are also on MakerWorld ([link](https://makerworld.com/de/models/3805812)).

### Videos

<p align="center">
  <a href="https://youtu.be/IfxdehQvkIY"><img src="bilder/video_laufen_lernen.jpg" alt="Video: My robot learns to walk in Unreal Engine first" width="70%"></a>
</p>
<p align="center">
  <a href="https://youtu.be/sEM6cMlf3gU"><img src="bilder/video_training.jpg" alt="Video: My robot fell 176 times in one night, this is how he learns to walk" width="45%"></a>
  <a href="https://youtu.be/ZptQTxMdi90"><img src="bilder/video_trainingsraum.jpg" alt="Video: 3 centimeters are too high for my robot, now he has a training room" width="45%"></a>
</p>
<p align="center">
  <a href="https://youtube.com/shorts/BzE-x8MvPJA"><img src="bilder/short_fusion.jpg" alt="Short: From sketch to real robot" width="22%"></a>
  <a href="https://youtube.com/shorts/3jip40DY8Pk"><img src="bilder/short_hinfallen.jpg" alt="Short: Falling doesn't count in Unreal Engine" width="22%"></a>
  <a href="https://youtube.com/shorts/EisUNX_PUuY"><img src="bilder/short_arme.jpg" alt="Short: My robot thinks he has no arms" width="22%"></a>
</p>

All videos of the series: [playlist](https://www.youtube.com/playlist?list=PLMTWflSGlIiM) (German, with English subtitles).

Building and training: [BRAINCRAFT X](https://www.youtube.com/@BRAINCRAFT-X). Momo's own channel: [Momo-Robot](https://www.youtube.com/@Momo-Robot).

### Status

Momo is a work in progress, not a finished kit.

- Fully assembled: legs, body, neck, head with face, camera and microphones, antennas, two arms with grippers.
- Running: brain software with dashboard (listening, speaking, vision, memory), face, spine.
- Walking: Momo's own walking policy is trained in the digital twin (repo [Momo-Studio](https://github.com/Cap-capon/Momo-Studio)). The joints are calibrated and a first standing model is being tested on the robot. Walking is still disabled on the robot.
- Grasping: mechanics done, software to follow.
- Studio and training are under active development; the repositories are regenerated from the project.

### Why it is built this way, and where it is weak

The battery is the weakest part of Momo. The first plan had two packs in the belly with 97 Wh together. What fits now is a single
3S pack with three Molicel M65A cells, about 70 Wh, right behind the front. There is no room for anything better in there. A fourth
cell in series is out because the servos only take 12.6 V. The runtime is a calculation from October, between one and two hours
depending on how much he moves. It has not been measured yet, and neither has the voltage drop when all leg servos pull at once.
To swap the pack you unscrew the front. There is no battery door, because doors open when a robot falls over.

The e-stop cuts everything, including the Jetson. Cutting only the motors would be nicer, but the relay and the extra wiring did not
fit. Shut the Jetson down first if you can.

Momo weighs about 4.7 kg, the original 2.1 kg. The 12 V servos are stronger (30 instead of 19.5 kg·cm by the datasheet), which does
not make up for all of it. The original walking policy was trained for a much lighter robot, so Momo needs his own.

Head and neck with their cables come to 1.3 kg, and the first neck bracket broke. Version 5 is thicker and leaves more room for the
cables. The holders for the electronics are PETG-GF and not PETG-CF, because carbon fibre conducts.

The Jetson started as an Orin Nano with 8 GB. Speech, vision and a language model at the same time were too much for that, so it is
an Orin NX with 16 GB now. Walking runs on a separate Raspberry Pi, so a crash of the AI never reaches the legs.

### Architecture

- **Brain** (repo [Momo-Dashboard](https://github.com/Cap-capon/Momo-Dashboard), Jetson Orin NX 16 GB): speech recognition (whisper.cpp), language model (llama.cpp), voice, face and
  voice recognition, wake word “Momo”, memory as a small wiki, everyday functions (alarms, reminders, weather, music), games,
  gamepad control, dashboard on port 8080. Optionally Momo may ask your own large language model on the network (can be switched off).
- **Spinal cord** (Raspberry Pi Zero 2 W, UART to the Jetson): walking policy, IMU (BNO055), foot switches, battery current (INA226).
  Walking and reflexes never depend on the AI. Software in the repo [Momo-Spine](https://github.com/Cap-capon/Momo-Spine).
- **Face**: ELECROW CrowPanel Advance 5.0 with 49 basic expressions; firmware binary in `gesicht_firmware/` in the Momo-Dashboard repo.
- **Front sensors**: ESP32-S3 with VL53L5CX, 4 × VL53L1X and ultrasound (`esp32_front/` in the Momo-Dashboard repo).
- **Power**: 3S Li-ion pack (Molicel 21700) with BMS, 15 A main fuse, INA226 current sensor, e-stop as an XT60 bridge in the back
  (disconnects the whole robot from the battery), main switch, solder tree with gold connectors, separately fused branches.

### New compared to the original

- **Arms**: 5 servos per arm (3 × STS3215 12 V, 2 × STS3032 at 5 V from a step-down in the forearm), shoulder supported in a yoke,
  cables routed inside, gripper with ball-bearing finger and TPU pads.
- **Head**: cube head with a 5″ touch display as face, 105° USB camera, ReSpeaker Lite (2 mics), 2 × 40 mm speakers in separate
  chambers, 2 antennas on STS3032.
- **Body**: wider belly shell with main switch, battery in the front, backpack and back cover for the Jetson, electronics carriers.
- **Neck**: reinforced neck bracket for heads over 1 kg, cable channel to the head.
- **Safety**: e-stop in the back, current measurement, separate fuses per branch.

### Main hardware

20 × Feetech STS3215 12 V, 6 × Feetech STS3032, 2 × Waveshare Bus Servo Adapter (A), NVIDIA Jetson Orin NX 16 GB on the Orin Nano
Super Developer Kit carrier (Orin Nano 8 GB works, memory gets tight), Raspberry Pi Zero 2 W, BNO055, ELECROW CrowPanel Advance 5.0,
ReSpeaker Lite, 105° USB camera, 2 × 40 mm speakers, 3S Li-ion pack (Molicel INR21700-M65A) with 40 A BMS, fuses 15 A / 5 A / 3 A,
Mini560 5 V step-downs, bearings 6804ZZ, 6805ZZ, 6802ZZ, 623ZZ, 6701ZZ. Full list with quantities, shop links and prices:
[`anleitung/Momo_Teileliste_DE-EN.pdf`](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung) (also CSV). Printed in PETG-GF, PETG-CF, PETG and TPU on a Bambu Lab P1S.

### Documentation

Folder [`anleitung/`](https://github.com/Cap-capon/Momo-Dashboard/tree/main/anleitung): 
Assembly guide in English and German (38 steps with CAD images, screws, inserts, tools and connections per step, checks before the
first power-on). The full build and wiring book is German only; its wiring plan is that of the first Momo and meant as an example.

### Contribute

Found a bug, a part that does not fit or a step in the guide nobody understands? Open an issue in the matching repo. Pull requests are
welcome too, and some things can be tried without a robot. Where we could use help most: the battery, and walking on the real robot.
How it works is in [`CONTRIBUTING.md`](CONTRIBUTING.md).

### Privacy

Memory, faces, voice prints and logs stay on the robot (`/opt/momo/…`) and do not belong in this repository. Momo only remembers
things about people with their consent, and nothing at all in guest mode. A freshly set up Momo knows nobody, no place and no
builder; he learns everything himself. Settings → Erweitert (advanced) erases his whole memory (tick the box, press the button,
type LÖSCHEN or ERASE). The test suite uses made-up names.

### Safety

Only run the Li-ion pack with BMS and fuse, charge supervised in a LiPo bag. First tests on a current-limited bench supply with the
robot suspended. Never make walking or reflexes depend on the AI; nothing in this software may bypass the e-stop.

### Credits and license

Based on [Open Duck Mini v2](https://github.com/apirrone/Open_Duck_Mini) and
[Open_Duck_Playground](https://github.com/apirrone/Open_Duck_Playground) by Antoine Pirrone, Apache License 2.0.
Momo software, parts and documentation: Apache License 2.0 (`LICENSE`). Third-party files and their licenses: `NOTICE`. Designed by Steffen Huntscha (Koreva eG, Magdeburg, Germany), printed by elbe3D.
