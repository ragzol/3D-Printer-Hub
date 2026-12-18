# 3D-Printer-Hub
Multi 3d printer hub
Printer Hub: Dockeres 3D nyomtató dashboard

Elkészítettem egy magyar nyelvű, Dockerben futtatható webalkalmazást, amely egy felületen jeleníti meg:

Bambu Lab P1S nyomtatót a Home Assistant REST API-n keresztül.
Mainsail/Klipper nyomtatókat a Moonraker API-n keresztül.
Több nyomtatót egyszerre.

Funkciók_

Több nyomtató megjelenítése	✅
Online/offline állapot	✅
Nyomtatási folyamat százalékban	✅
Fúvóka-hőmérséklet	✅
Asztalhőmérséklet	✅
Aktuális nyomtatási feladat	✅
Bambu P1S réteginformáció	✅
Automatikus frissítés	10 másodperc
Mobilbarát, sötét felület	✅
Nyomtatóvezérlés	Még nincs

A Mainsail a Moonraker API-t használja a Klipper nyomtatókkal történő kommunikációhoz

Fontos!!

A Bambu P1S-hez a Home Assistant Bambu Lab integrációja szükséges.

A program kódját ellenőriztem Python-szintaktikai szempontból, de a tényleges nyomtatókapcsolatokat a saját hálózatodon kell kipróbálni.
