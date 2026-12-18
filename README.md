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

V2.1
▶️ Nyomtatás indítása	Az SD kártyán lévő .3mf fájlból: plate, AMS és kalibrációs opciók	Választható fájllista a nyomtatóról
⏸️ Szünet és folytatás	A HA gomb entitásaival	Moonraker API-val
⏹️ Leállítás	Megerősítés után	Megerősítés után
📷 Kamera	HA camera proxy, kb. 2,5 másodpercenként frissül	A Mainsail webkamera pillanatképei
🧵 AMS	Szín, típus, maradék %, aktív tálca	–
📊 Statisztika	Saját SQLite napló	Moonraker előzmények

V2.2
💡 Világítás ki/be	Gomb a nyomtató kártyáján, kiírja, hogy BE vagy KI	Magától megtalálja a HA világítás-entitását	4 módon állítható be: output_pin, led, power, gcode
🔧 Üzemóra és karbantartás	Új Karbantartás fül; a fülön és a kártyán jelzés, ha valami esedékes	0-ról indul, a korábbi órák kézzel hozzáadhatók	A kezdőértéket a Moonraker előzményeiből veszi
📜 Műveleti napló	Új Napló fül, nyomtatóra szűrhető	✅	✅
🖼️ Bélyegkép	A kártyán, a fájlválasztóban és a nyomtatási előzményekben	Csak az éppen nyomtatott fájlé	Minden fájlé

A Mainsail a Moonraker API-t használja a Klipper nyomtatókkal történő kommunikációhoz

Fontos!!

A Bambu P1S-hez a Home Assistant Bambu Lab integrációja szükséges.

A program kódját ellenőriztem Python-szintaktikai szempontból, de a tényleges nyomtatókapcsolatokat a saját hálózatodon kell kipróbálni.
