# TVTR Galaxy Visualizer (`Twtr-V0.2`)

Interaktivna 2D canvas mind-map aplikacija za pregled linkova i izvora kroz četiri galaksije: **Tech**, **Srbija**, **Zavere** i **Random**.

---

## Screenshotovi

### 1. Pokretači i ikone galaksija
![TVTR prečice i ikone](URL_SLIKE_1)

Četiri prečice (`TVTR Tech`, `TVTR Srbija`, `TVTR Zavere`, `TVTR Random`) sa prilagođenim `.ico` ikonama i `.bat` pokretačima za brzi start željene galaksije.

### 2. 2D Galaktička mapa i filter panel
![TVTR 2D mapa i panel](URL_SLIKE_2)

Aktivni prikaz galaksije sa čvorovima različitih oblika, tematskim hubovima, domenima, vezama i levim panelom za pretragu, filtere i statistiku.

### 3. Detaljan prikaz čvora i mreže (opciono)
![TVTR detaljan prikaz](URL_SLIKE_3)

Dublji zum nad mrežom sa jasnijim tekstom labela, svetlosnim pulsiranjem i pregledu odabranog izvora.

---

## Prečice i pokretanje

| Galaksija | `.bat` skripta | Tema / akcenti | Režim / URL |
| :--- | :--- | :--- | :--- |
| **Tech** | `tvtr tech.bat` | Tehnološki / neon akcenti | `?galaxy=tech&theme=tech` |
| **Srbija** | `tvtr srbija.bat` | Lokalni / tematski akcenti | `?galaxy=srbija&theme=srbija` |
| **Zavere** | `tvtr zavere.bat` | Tamna / kontrastni akcenti | `?galaxy=zavere&theme=zavere` |
| **Random** | `tvtr random.bat` | Teget / plava / neon narandžasta | `?galaxy=random&theme=random` |

- **Lokalni server:** Pokreće se preko `pokreni_3d_mapu.ps1` ili direktno odgovarajućim `.bat` fajlom na `http://localhost:8080`.
- **Desktop prečice:** Mogu se kreirati ili povezati sa `.ico` ikonama iz `visualizer/icons/` pomoću `scripts/create_desktop_shortcuts.ps1`.

---

## Kontrole i navigacija

- **Duboki zoom:** Točkić miša ili `+` / `-` dugmad (`0.15x` do `18x`) sa dinamičkim detaljima i čitljivim labelama pri većem približavanju.
- **Pan-First navigacija:** Prevlačenje levog dugmeta miša bilo gde po platnu (uključujući i preko čvorova) pomera celu mapu.
- **2s hover klik:** Zadrži kursor iznad čvora `2` sekunde da se napuni indikator pre levog klika za fokus i inspekciju izvora.
- **Desni klik na čvor:** Otvara kontekstni meni za prebacivanje čvora u drugu galaksiju (`1. Srbija`, `2. Zavere`, `3. Tech`, `4. Random`) ili opciju **Remove source** za brisanje izvora iz baze.
- **Filteri, pretraga i animacija:** Leva traka omogućava filtriranje po galaksijama i temama, pretragu teksta/autora/domena, uključivanje/isključivanje tipova veza i podešavanje brzine animacije (`Pulsiranje` i klizač).