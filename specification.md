# TrainTicket - Funkčná špecifikácia

## Navbar - rovnaký na všetkých oknách. Obsahuje (z ľava do prava):
* Logo - kliknutím naň sa presunie na domovskú obrazovku - HomeView.
* My Tickets - kliknutím naň sa užívateľ presunie na stránku so zoznamom zakúpených lístkov - MyTicketsView.

## Obrazovky:

### 1. HomeView (Nákup lístka)
Užívateľ začína v tomto okne, kde sa nachádza formulár na zakúpenie lístka. Formulár obsahuje:

* **Stanica odkiaľ** - dropdown menu s výberom stanice (napr. Bratislava, Košice, Žilina, Poprad, Trenčín)
* **Stanica kam** - dropdown menu s výberom cieľovej stanice
* **Typ vlaku** - dropdown menu s výberom typu vlaku:
  * Regionálny vlak (R)
  * Rýchlik (RR)
  * InterCity (IC)
  * EuroCity (EC)
* **Tlačidlo "Kúpiť lístok"** - po kliknutí sa formulár odošle na backend

#### Stanice a ich GPS koordináty:
| Stanica | GPS Latitude | GPS Longitude |
|---------|--------------|---------------|
| Bratislava | 48.1579 | 17.1068 |
| Košice | 48.7164 | 21.2611 |
| Žilina | 49.2231 | 18.7397 |
| Poprad | 49.0614 | 20.2981 |
| Trenčín | 48.8946 | 18.0444 |
| Banská Bystrica | 48.7394 | 19.1465 |
| Prešov | 49.0011 | 21.2393 |
| Nitra | 48.3081 | 18.0878 |

#### Backend validácia:
Backend skontroluje, či:
1. Medzi vybratými stanicami existuje spojenie
2. Vybraný typ vlaku jazdí na tejto trati
3. Stanica odkiaľ nie je rovnaká ako stanica kam

Backend automaticky vypočíta:
* **Vzdialenosť (km)** - vypočítaná na základe GPS koordinátov staníc pomocou Haversine formula alebo inej geolokačnej metódy
* **Cena** - vypočítaná na základe vzdialenosti a typu vlaku (napr. R: 0.10€/km, RR: 0.12€/km, IC: 0.15€/km, EC: 0.18€/km)

Ak validácia prebehne úspešne:
* Lístok sa uloží do tabuľky `tickets` s nasledujúcimi údajmi:
  * ID lístka (automaticky generované)
  * Stanica odkiaľ (názov + GPS koordináty)
  * Stanica kam (názov + GPS koordináty)
  * Typ vlaku
  * Vzdialenosť (km)
  * Dátum a čas zakúpenia
  * Cena
* Užívateľ je presmerovaný na MyTicketsView s potvrdením o úspešnom nákupe

Ak validácia zlyhá:
* Zobrazí sa chybová hláška (napr. "Na tejto trati nejazdia vlaky typu IC" alebo "Medzi týmito stanicami neexistuje spojenie")

### 2. MyTicketsView (Moje lístky)
Na tejto podstránke sa nachádza zoznam všetkých zakúpených lístkov užívateľa. Lístky sú zoradené chronologicky od najnovších po najstaršie.

Každý lístok zobrazuje:
* Číslo lístka
* Stanica odkiaľ → Stanica kam
* Typ vlaku
* Vzdialenosť (km)
* Dátum a čas zakúpenia
* Cena

Nad tabuľkou sa nachádza filter, pomocou ktorého môže užívateľ filtrovať lístky podľa:
* Typ vlaku (R, RR, IC, EC)
* Dátum zakúpenia (od - do)
* Cieľová stanica
