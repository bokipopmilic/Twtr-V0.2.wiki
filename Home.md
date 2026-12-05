# TVTR 2D Neon Mind-Map (`Twtr-V0.2`)

Lagana lokalna **2D `<canvas>`** aplikacija za interaktivno istraživanje bukmarka, tema, događaja i web izvora kroz četiri galaksije i četiri kolor-teme: **Tech**, **Zavere**, **Srbija** i **Random**.

---

## Screenshotovi

### 1. Galaksija Srbija — tematski fokus i bočni inspektor
![TVTR Srbija tema — fokus na centralni hub i inspektor](images/screen-1-srbija.jpg)

Tamno-teget tema sa plavim i pulsirajućim crvenim akcentima (`Izbori & Politika` centralni oktagon hub, povezane objave u bočnom inspektoru i HUD kontrole za pretragu i filtere veza).

### 2. Galaksija Zavere & Nauka — radijalni klaster i tematske niti
![TVTR Zavere tema — radijalni klaster i lista izvora](images/screen-2-zavere.jpg)

Tamno-ljubičasta tema sa ljubičastim i pulsirajućim *teal* akcentima, gde se oko centralnog huba granaju zakrivljene tematske niti, povezani izvori i detaljni pregled u inspektoru.

### 3. Tech Neon tema — duboki zoom i pulsirajući oktagon hub
![TVTR Tech tema — duboki zoom i pulsirajući oktagon hub](images/screen-3-cluster.jpg)

Fluorescentno tirkizna i pulsirajuća *lime-green* paleta pri dubokom zumu sa dvostrukim okvirom oktagona, obodnim mikro-tačkama, radijalnim prelivom i čitljivim 2D labelama.

---

## Prečice i pokretanje

| Galaksija | `.bat` pokretač | Kolor-tema / akcenti | URL režim |
| :--- | :--- | :--- | :--- |
| **Tech** | `tvtr tech.bat` | Fluorescentno tirkizna + pulsirajuća *lime-green* | `?galaxy=tech&theme=tech` |
| **Zavere** | `tvtr zavere.bat` | Tamno-ljubičasta + pulsirajuća *teal* | `?galaxy=zavere&theme=zavere` |
| **Srbija** | `tvtr srbija.bat` | Tamno-teget + plava + bela + pulsirajuća crvena | `?galaxy=srbija&theme=srbija` |
| **Random** | `tvtr random.bat` | Teget + plava + pulsirajuća neon narandžasta | `?galaxy=random&theme=random` |

- **Lokalni server (`http://localhost:8080`):** Pokreće se pomoću `.\pokreni_3d_mapu.ps1` (koristi ugrađeni anonimizovani demo dataset ako je `raw/` prazan; dodaj `-Rebuild` za ponovno generisanje nad sopstvenim podacima) ili direktno preko bilo kog `.bat` pokretača.
- **Desktop prečice sa `.ico` ikonicama:** Pokreni `.\scripts\create_desktop_shortcuts.ps1` u PowerShell-u da jednim klikom napraviš sve 4 prečice na Desktop-u (`TVTR Tech`, `TVTR Srbija`, `TVTR Zavere`, `TVTR Random`) povezane sa ikonicama iz `visualizer/icons/`.

---

## Kontrole i navigacija

- **Pan-First navigacija:** Levi klik i prevlačenje bilo gde po platnu (uključujući i preko čvorova) pomera celu mapu.
- **Duboki zoom (`0.15×` – `18×`):** Točkić miša (zum ka poziciji kursora) ili plutajuća dugmad `+`, `−` i `◎` (uklapanje cele mreže), uz progresivno pojačavanje detalja i labela.
- **2s hover klik i *Faded Preview*:** Prelazak mišem otvara lebdeću *glassmorphism* karticu sa pregledom teksta, medija i tagova; zadržavanje kursora `2` sekunde puni kružni indikator oko čvora za levi klik i fokus u bočnom inspektoru.
- **Desni klik na čvor:** Otvara kontekstni meni za premeštanje čvora između galaksija (**Prebaci u galaksiju:** `1. Srbija`, `2. Zavere`, `3. Tech`, `4. Random`) ili trajno uklanjanje iz baze (**Remove source**).
- **Pretraga, filteri i animacija:** Real-time pretraga po tekstu, autoru, temi ili domenu, uključivanje/isključivanje tipova veza (`topic`, `same-event`, `similarity`), dugme **Pulsiranje** i klizač brzine animacije (`0%–200%`), kao i `Esc` za reset prikaza.
