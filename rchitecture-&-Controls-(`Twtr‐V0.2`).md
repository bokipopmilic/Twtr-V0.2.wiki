# Architecture & Controls (`Twtr-V0.2`)

Tehnički pregled strukture projekta, lokalnog servera, galaksija i kontrola u **2D Galaxy Visualizer** aplikaciji.

---

## Arhitektura sistema

- **Pokretači i server (`pokreni_3d_mapu.ps1`, `tvtr *.bat`, `scripts/serve_visualizer.py`):** Pokreću lokalni HTTP server na `http://localhost:8080` sa `Cache-Control: no-store` zaglavljem i rutama `/health`, `/api/move-node` i `/api/delete-node`.
- **Priprema i demo podaci (`scripts/build_demo_sample.py`, `scripts/build_graph.py`, `scripts/build_web_galaxy.py`):** Generišu JSON i fallback JS grafove (`graph.json`, `graph_tech.json`, `graph_srbija.json`, `graph_zavere.json`, `graph_random.json`) sa čvorovima, temama, domenima i vezama.
- **2D Canvas klijent (`visualizer/index.html`, `visualizer/styles.css`, `visualizer/app.js`):** Renderuje mrežu na HTML5 Canvas-u sa različitim oblicima čvorova, zoom-reaktivnim svetlom, organskim hover efektima, filterima i bočnim inspektorom.
- **Prečice i ikone (`scripts/create_desktop_shortcuts.ps1`, `visualizer/icons/`):** Kreiraju Desktop prečice (`TVTR Tech`, `TVTR Srbija`, `TVTR Zavere`, `TVTR Random`) povezane sa odgovarajućim `.ico` fajlovima.

---

## Četiri galaksije i režimi

| Galaksija | `.bat` pokretač | Graf fajl | Tema / URL parametar |
| :--- | :--- | :--- | :--- |
| **Tech** | `tvtr tech.bat` | `graph_tech.json` | `?galaxy=tech&theme=tech` |
| **Srbija** | `tvtr srbija.bat` | `graph_srbija.json` | `?galaxy=srbija&theme=srbija` |
| **Zavere** | `tvtr zavere.bat` | `graph_zavere.json` | `?galaxy=zavere&theme=zavere` |
| **Random** | `tvtr random.bat` | `graph_random.json` | `?galaxy=random&theme=random` |

---

## Kontrole i interakcija

- **Duboki zoom:** Točkić miša ili dugmad `+` / `-` (`0.15x` do `18x`) povećavaju nivo detalja i čitljivost labela.
- **Pan-First navigacija:** Prevlačenje levog dugmeta miša bilo gde po mapi (uključujući i preko čvorova) pomera prikaz.
- **2s hover klik:** Zadržavanje kursora `2` sekunde iznad čvora puni vizuelni prsten odbrojavanja pre levog klika za fokus i pregled detalja.
- **Desni klik na čvor:** Otvara meni za premeštanje čvora u drugu galaksiju (`1. Srbija`, `2. Zavere`, `3. Tech`, `4. Random`) ili opciju **Remove source** za uklanjanje izvora.
- **Filteri, pretraga i animacija:** Leva traka omogućava izbor galaksije i teme, pretragu po tekstu/autoru/domenu, uključivanje tipova veza i podešavanje brzine (`Pulsiranje` i klizač animacije).