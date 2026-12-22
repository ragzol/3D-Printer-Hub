# 🖨️ Printer Hub – 3D nyomtató dashboard

**Verzió:** 2.3 · **Dátum:** 2026. december · **Futtatás:** Docker / Docker Compose

Dockerben futó webes vezérlőpult, amely egy felületen jeleníti meg és vezérli a hálózaton lévő 3D nyomtatókat:

- **Bambu Lab** nyomtatók (pl. P1S) a **Home Assistant** Bambu Lab integrációján (ha-bambulab) keresztül;
- **Klipper** nyomtatók a **Mainsail** mögötti **Moonraker API**-n keresztül (általában `:7125`).

A böngésző soha nem kapja meg a HA tokent vagy a Moonraker API kulcsot. Minden kérés a szerveren (Flask) keresztül megy.

---

## Funkciók

| Terület | Funkció | Bambu (HA) | Klipper (Moonraker) |
|---|---|:---:|:---:|
| **Monitorozás** | Állapot, haladás %, réteg, hátralévő idő | ✅ | ✅ |
| | Fúvóka-, asztal- (és kamra-) hőmérséklet, célértékkel | ✅ | ✅ |
| | AMS tálcák: szín, típus, maradék %, aktív tálca | ✅ | – |
| **Vezérlés** | Szünet / folytatás / leállítás (megerősítéssel) | ✅ | ✅ |
| | Nyomtatás indítása | SD kártyás `.3mf` + opciók | fájllista bélyegképekkel |
| | 💡 Világítás ki/be | `light.*_chamber_light` | `output_pin`, `led`/`neopixel`, `power`, saját G-code |
| **Képek** | 📷 Kamerakép (~2,5 mp frissítés) | ✅ | ✅ Mainsail webkamera |
| | 🖼️ Bélyegképek | aktuális feladat borítóképe | minden G-code fájlé |
| **Statisztika** | 🌡️ Hőmérséklet-grafikon (1 ó / 6 ó / 24 ó / 7 nap, min/átlag/max) | ✅ | ✅ |
| | 📋 Nyomtatási előzmények | saját napló | Moonraker history (filamenttel) |
| **Karbantartás** | 🔧 Üzemóra-számláló (csak nyomtatással töltött idő) | ✅ | ✅ |
| | Emlékeztetők óra- és/vagy napintervallummal, „Elvégezve” megjegyzéssel | ✅ | ✅ |
| **Napló** | 📜 Műveleti napló: ki, mikor, melyik IP-ről, mit csinált (sikeres és sikertelen is) | ✅ | ✅ |
| | Automatikus események: elindult, kész, hiba, offline/online | ✅ | ✅ |
| **Beállítások** | ⚙️ Minden beállítás a webes felületen, újraindítás nélkül | ✅ | ✅ |
| | Kapcsolattesztek, automatikus felismerés, export/import | ✅ | ✅ |
| **Nyelv** | 🌐 Magyar / angol, böngészőnként megjegyezve | ✅ | ✅ |

### Felület (fülek)
1. **Nyomtatók**: nyomtatónként egy kártya állapottal, AMS-sel, kamerával, bélyegképpel és vezérlőgombokkal. Ha karbantartás esedékes, a kártya jelzi.
2. **Statisztika**: hőmérséklet-grafikonok, alattuk a nyomtatási előzmények.
3. **Karbantartás**: üzemóra, a feladatok állapota (Rendben / Hamarosan / Esedékes) és az előzmények.
4. **Napló**: műveleti napló, nyomtatóra szűrhető.
5. **Beállítások**: általános beállítások, Home Assistant, karbantartási feladatok, Bambu és Klipper nyomtatók.

---

## Architektúra

```
Böngésző ──HTTP (Basic Auth)──> Printer Hub (Flask + Gunicorn, :8080)
                                  ├── REST + token ──────> Home Assistant :8123 ──> Bambu Lab nyomtató
                                  ├── REST (+API kulcs) ─> Moonraker :7125 (Klipper / Mainsail)
                                  └── SQLite ────────────> /data/printer-hub.db
                                                           /data/config.yaml (konfiguráció)
```

Egy háttérszál (rögzítő) mintavételezi a nyomtatókat, és ebből számolja a hőmérséklet-előzményeket, az üzemórát, a Bambu nyomtatásnaplót és az automatikus eseményeket.

### Fájlszerkezet
| Fájl | Szerep |
|---|---|
| `app.py` | Flask alkalmazás, API, jogosultságkezelés, beállítások mentése és alkalmazása |
| `core.py` | Konfiguráció-ellenőrzés, HA/Bambu és Moonraker integráció, rögzítő (SQLite) |
| `i18n.py` | A szerver üzeneteinek fordítása (hu/en) |
| `templates/index.html` | Oldalváz |
| `static/app.js` | Frontend logika (kártyák, grafikon, karbantartás, napló, beállítások) |
| `static/i18n.js` | A felület fordításai (hu/en) |
| `static/style.css` | Sötét, mobilbarát megjelenés |
| `Dockerfile`, `compose.yaml`, `requirements.txt` | Konténer: Python 3.12, Flask, requests, PyYAML, gunicorn |
| `.env.example`, `config/config.example.yaml` | Mintafájlok |

---

## Telepítés

```bash
cp .env.example .env        # APP_PASSWORD megadása (kötelező a vezérléshez és a mentéshez)
chmod 600 .env
docker compose up -d --build
```

Megnyitás: `http://DOCKER-HOST-IP:8080` → **Beállítások** fül → Home Assistant és nyomtatók felvétele.

### Előfeltételek
- Docker és Docker Compose v2.
- Bambu esetén: Home Assistant + Bambu Lab integráció (HACS: `greghesp/ha-bambulab`), valamint egy hosszú élettartamú hozzáférési token.
- Klipper esetén: a Moonraker elérhető a Docker hostról (API kulcs vagy `trusted_clients`).

### Konfiguráció helye
| Fájl | Szerep |
|---|---|
| `/data/config.yaml` | Az érvényes konfiguráció, ide ment a webes felület (jogosultság: 600). |
| `/data/config.yaml.bak` | Az előző mentés. |
| `./config/config.yaml` | Opcionális kezdő konfiguráció; csak akkor kerül át, ha még nincs `/data/config.yaml`. |
| `.env` | `APP_USER`, `APP_PASSWORD`; opcionálisan `HA_URL`, `HA_TOKEN` (ha itt meg vannak adva, a felületen nem szerkeszthetők). |

---

## Biztonság
- Basic Auth bejelentkezés. `APP_PASSWORD` nélkül a vezérlés és a mentés tiltva van, a felület csak olvasható.
- A POST kérésekhez kötelező egy külön fejléc (CSRF elleni védelem).
- A titkokat (token, API kulcs) a felület soha nem küldi vissza, és az export sem tartalmazza őket.
- A konténer nem rootként fut (UID 10001), csak olvasható fájlrendszerrel és `no-new-privileges` beállítással.
- Csak belső hálózaton üzemeltesd. Távoli eléréshez HTTPS reverse proxy vagy VPN kell.

---

## Megoldott hibák a fejlesztés során
| Hiba | Ok | Megoldás |
|---|---|---|
| `PermissionError: Permission denied: '/app/app.py'` | A gazdagépen a fájlok csak a tulajdonosuk számára olvashatók, a konténer pedig nem rootként fut | Dockerfile: `chmod -R a+rX /app` |
| `SSLCertVerificationError: IP address mismatch` | A HA tanúsítványa domainnévre szól, a beállításban viszont IP-cím szerepelt | A domainnevet kell megadni, és szükség esetén `extra_hosts` bejegyzés kell a `compose.yaml`-ba; végszükségben `verify_ssl: false` |

---

## Verziótörténet
| Verzió | Változás |
|---|---|
| **1.0** | Csak olvasható dashboard: Bambu (HA) + Klipper (Moonraker) |
| **2.0** | Vezérlés (indítás, szünet, folytatás, leállítás), kamera, AMS, statisztika, Basic Auth |
| **2.1** | Fúvóka- és asztalhőmérséklet-grafikon; a statisztika új neve „Nyomtatási előzmények”; jogosultsági és SSL-javítások |
| **2.2** | Világítás ki/be, üzemóra és karbantartás-emlékeztető, műveleti napló, fájl-bélyegképek |
| **2.3** | Webes beállítások (kapcsolattesztek, automatikus felismerés, export/import), magyar/angol nyelv |

---

## Ismert korlátok
- Bambu esetén nyomtatás csak az SD kártyán már meglévő fájlból indítható (feltöltés nincs). A `bambu_lab.print_project_file` szolgáltatás neve és mezői az integráció verziójától függhetnek.
- A Bambu nyomtatási előzmények és az üzemóra csak a konténer első indításától gyűlnek; filamentfogyasztás nincs bennük.
- A hőmérséklet-grafikon csak az online időszakokra tartalmaz adatot.
- A felhasználók szintje egyetlen (admin); szerepkörök (néző / kezelő) nincsenek.
- Egy Gunicorn worker fut: a program kis létszámú, belső használatra készült.
- A rendszer teszt Home Assistanttal és teszt Moonrakerrel, valamint böngészőben lett ellenőrizve. Valódi nyomtatókon az első használatot érdemes felügyelni.

## Lehetséges továbbfejlesztések
Értesítések (Teams, e-mail, HA push), Zabbix-integráció, fájlfeltöltés a böngészőből, előmelegítő gombok, költség- és energiaszámítás, Spoolman-integráció, PWA, nyomtatási sor.
