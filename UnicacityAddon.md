# Inhalt

1. [Inhalt](#inhalt)
2. [Einstellungen und Config](#einstellungen-und-config)
   - [Nametags](#nametags)
      - [Fraktionsinfo](#fraktionsinfo)
      - [Fraktion](#fraktion)
      - [Bündnis](#bündnis)
      - [Streetwar](#streetwar)
      - [Hausverbot](#hausverbot)
   - [Sonstiges](#sonstiges)
      - [ATM Info](#atm-info)
3. [Module](#module)
   - [Bomben-Timer](#bomben-timer)
   - [Auto-Info](#auto-info)

# Einstellungen und Config
## Nametags
Übder die [Unicacity Webseite](https://unicacity.de/) werden, wenn das Spiel gestartet wird, alle Spieler einer Fraktion und weitere Informationen geladen. Auf diese Informationen wird während des Spiels zugegriffen und eine Modifikation der Nametags ist möglich. Das bedeutet, in folgenden Fällen funktioniert die Modifikation der Nametags nicht:
- die [Unicacity Webseite](https://unicacity.de/) ist nicht erreichbar, wenn das Spiel gestartet wird
- ein Spieler wurde in eine Fraktion invited, nachdem das Spiel gestartet wurde

### Fraktionsinfo
**Standard**: Aktiviert<br>
**Beschreibung**: Wenn diese Option aktiviert ist, wird hinter Fraktionsmembern ein Symbol angezeigt, das die Fraktion angibt.<br>
**Erweiterte Einstellungen**: -<br>
| Fraktion       | Symbol |
|----------------|--------|
| CALDERON       | ☀      |
| FBI            | ✯      |
| HITMAN         | ➹      |
| KERZAKOV       | ☭      |
| KIRCHE         | †      |
| LACOSANOSTRA   | ⚜      |
| NEWS           | ✉      |
| OBRIEN         | ☘      |
| POLIZEI        | ✯      |
| RETTUNGSDIENST | ✚      |
| TERRORISTEN    | ❇      |
| TRIADEN        | 是      |
| WESTSIDEBALLAS | ☠      |

### Fraktion
**Standard**: Deaktiviert<br>
**Beschreibung**: Wenn diese Option aktiviert ist, werden Fraktionsmember und deren Leichen farblich hervorgehoben.<br>
**Erweiterte Einstellungen**: Farbe der Hervorhebung<br>

### Bündnis
**Standard**: Deaktiviert<br>
**Beschreibung**: Wenn diese Option aktiviert ist, werden Bündnis-Fraktionsmember und deren Leichen farblich hervorgehoben.<br>
**Erweiterte Einstellungen**: Farbe der Hervorhebung und Bündnis-Fraktion(en)<br>

### Streetwar
**Standard**: Deaktiviert<br>
**Beschreibung**: Wenn diese Option aktiviert ist, werden Streetwar-Fraktionsmember und deren Leichen farblich hervorgehoben. Das ist hilfreich für die Streetwar-Fraktionen und für den Staat, der nicht eingreifen oder reviven darf.<br>
**Erweiterte Einstellungen**: Farbe der Hervorhebung und Streetwar-Fraktion(en)<br>

### Hausverbot
**Standard**: Aktiviert<br>
**Beschreibung**: Wenn diese Option aktiviert ist, wird vor Spielern "[HV]" angezeigt, wenn deren Name auf [fuzzlemann.de](https://fuzzlemann.de/commons/houseBans) als Hausverbot aufgeführt ist.<br>
**Erweiterte Einstellungen**: -<br>

## Sonstiges
### ATM Info
**Standard**: Aktiviert<br>
**Beschreibung**: Bei Rechtsklick eines ATMs wird automatisch `/atminfo` ausgeführt und der verfügbare Betrag des ATMs wird angezeigt.<br>
**Erweiterte Einstellungen**: -<br>

# Module
Module sind bei Labymod die kleinen Anzeigen, die zum Beispiel die FPS, Koordinaten oder das Datum anzeigen. Das Addon erstellt eine eigene Modul-Kategorie mit weiteren Modulen.<br>
![image](https://user-images.githubusercontent.com/97811064/173527848-76bb0bc7-32a1-4859-92ba-ab03051c8cf6.png)

## Bomben-Timer
Wenn das Modul aktiviert ist, erscheint ein Timer, wenn eine Bombe gelegt wird. Ab Minute 13 wird dieser rot, da ab dann die Bombe explodieren könnte. Die Farbe, das Aussehen und der Ort sind beliebig anpassbar.<br>
![Bombe_00_14](https://user-images.githubusercontent.com/97811064/173867301-d6aca5c5-30ce-455d-bf1d-92d192f4eaad.png)
![Bombe_13_03](https://user-images.githubusercontent.com/97811064/173867333-5015fb99-16ab-49ee-8f6a-be12b3211f9c.png)

## Auto-Info
Wenn das Modul aktiviert ist **und** ein Wert vorliegt, erscheint ein Textfeld das anzeigt, ob das Auto auf- oder abgeschlossen ist. Die Farbe, das Aussehen und der Ort sind beliebig anpassbar.<br>
![Auto_offen](https://user-images.githubusercontent.com/97811064/173868628-fc572188-b849-4112-abcd-67dd1a733d72.png)
![Auto_zu](https://user-images.githubusercontent.com/97811064/173868652-4520502f-d7ec-4a6b-abc9-078174dc9efa.png)