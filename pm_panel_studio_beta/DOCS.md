# PM Panel Studio

Wandpanel-Oberfläche für Home Assistant (ausgelegt auf Tablets im Querformat, z. B. 1920 × 1280). Die App hält die Verbindung zu Home Assistant, berechnet
Karten und Zustände selbst und schickt dem Panel nur fertige Änderungen.

## Voraussetzungen

- Home Assistant ab 2026.9 mit App-Unterstützung (Home Assistant OS oder Supervised), Architektur `amd64` oder `aarch64`.
- Ein Lizenzschlüssel von PM Networks (siehe „Lizenz“). Ohne Schlüssel startet die App nur im Einrichtungsmodus.
- Für das Wandpanel: ein Tablet oder Bildschirm mit aktuellem Browser im Kiosk-Modus, ausgelegt auf Querformat
  (z. B. 1920 × 1280), im selben Netz wie Home Assistant.
- Alles Weitere ist optional und wird nur genutzt, wenn es in der Einrichtung zugeordnet ist, z. B. Bereiche und
  Personen in Home Assistant, eine Kamera, eine Klingel (jede Klingel oder PM Ring Intercom), Wetter, Alarmanlage,
  Haushaltsgeräte, openWakeWord und Piper für Weckwort und Ansagen, PM Klima für die Klimafunktionen, Fahrzeit-Sensoren
  (Waze oder Google Maps Travel Time), TeamTracker für Sportkarten und eine FRITZ!Box für das Telefon.

## Kauf und Support

- **Kauf:** im Shop unter [pm-networks.com/shop](https://pm-networks.com/shop). Gekauft wird im Kundenkonto
  ([pm-networks.com/konto](https://pm-networks.com/konto)); dort tragen Sie die Installations-ID aus dem Editor
  (Einstellungen → Lizenz) ein, denn der Schlüssel wird an diese Installation gebunden. Bezahlt wird über PayPal. Den
  Schlüssel und die Rechnung finden Sie danach im Konto.
- **Support:** per E-Mail an [info@pm-networks.com](mailto:info@pm-networks.com) oder über
  [pm-networks.com/kontakt](https://pm-networks.com/kontakt). Halten Sie bitte die Version der App und die
  Installations-ID bereit. Diagnosedaten schickt die App nicht von selbst.

## Verbindungen ins Internet

Die App arbeitet lokal mit Home Assistant. Ins Internet verbindet sie sich nur in diesen Fällen:

| Ziel | Wann | Was übertragen wird |
|------|------|---------------------|
| pm-networks.com | beim Start und stündlich (Sperrliste); beim Eintragen und stündlich für Kundenschlüssel (Bestätigung) | Sperrliste: nichts außer dem Abruf selbst. Bestätigung: Lizenzschlüssel und Installations-ID (siehe „Lizenz“) |
| opensky-network.org | nur mit 3D-Grundriss und eingeschalteten Flugzeugen (Editor → Grundriss), höchstens alle 4 Minuten | ein Umkreis um den Standort aus Home Assistant (Breiten- und Längengrade), ohne Konto |
| www.tagesschau.de | nur wenn unter Einrichtung eine Eilmeldung zugeordnet ist und sie auf einen Tagesschau-Artikel verweist | Abruf des verlinkten Artikels |
| a.espncdn.com | nur im Browser des Wandpanels, wenn ein Sport-Sensor zugeordnet ist | Abruf der Vereinslogos |

Die Flugzeuge schalten Sie im Editor unter „Grundriss“ ab; die übrigen Abrufe entfallen, solange die Zuordnung leer
ist.

## Farbthema

Wandpanel und Admin-Ansicht erscheinen ab Werk im Thema **PM Networks Twilight**. Im Editor unter „Anzeige und
Verhalten → Gestaltung“ oder im Einrichtungsassistenten (Schritt „Gestaltung und Sprache“) wählen Sie per Kachel mit Farbvorschau ein anderes
Thema: **Graphit** (neutrales Grau mit blauem Akzent), **Ozean** (Petrol), **Wald** (Grün) oder **Glut** (warmes Braun
mit Bernstein). Die Panels wechseln sofort, ohne neu zu laden. Signalfarben für Warnungen, Alarm und „in Ordnung“
bleiben in jedem Thema gleich. Editor und Assistent behalten die Farben von PM Networks.

### Dunkel, hell oder automatisch

Jedes Thema gibt es in einer dunklen und einer hellen Ansicht. Die Einstellung **Ansicht** steht an derselben Stelle:

- **Dunkel** (ab Werk): für den Dauerbetrieb an der Wand ausgelegt.
- **Hell**: heller Grund, weiße Karten, dunkle Schrift. Geeignet für helle Räume und den PC.
- **Automatisch**: tagsüber hell, nach Sonnenuntergang dunkel. Maßgeblich ist `sun.sun` in Home Assistant.

Editor und Assistent folgen der Ansicht; bei „Automatisch“ richten sie sich nach der Einstellung Ihres Geräts für hell
oder dunkel. Der 3D-Grundriss hat eine eigene Einstellung (Editor → Grundriss). Sie gilt, solange die Oberfläche dunkel
ist; ist die Oberfläche hell, ist es auch der Grundriss.

## Zugänge

| Zugang | Zweck |
|--------|-------|
| Seitenleiste „PM Dashboard“ (Ingress, nur Administratoren) | Admin-Ansicht am PC (siehe unten); Editor unter „Editor“ oder `…/editor`, Panel-Vorschau unter `…/panel` |
| `http://<Home-Assistant>:8098/?token=…` | Das Wandpanel selbst. Der Schlüssel steht im Editor. Nach dem ersten Aufruf merkt sich der Browser den Zugang (Cookie) |
| `https://<Name>:8494/?token=…` | Freiwillig, ab Werk aus: dasselbe Wandpanel, verschlüsselt (siehe nächster Abschnitt). Den Port tragen Sie selbst ein; in der Beta ist 8492 vorgesehen |

Der Zugangsschlüssel liegt in `/data/panel_token`. „Neuen Schlüssel erzeugen“ im Editor trennt alle Panels.

## Für Experten: Verschlüsselte Verbindung (HTTPS)

Für den normalen Betrieb ist nichts davon nötig; ab Werk ist HTTPS aus.

Über die Adresse mit `http://` sind Zugangsschlüssel, PIN, Alarmcode, Kamerabilder und Ton im Heimnetz mitlesbar.
Wer das vermeiden möchte, öffnet das Wandpanel zusätzlich über HTTPS. Das Mikrofon braucht dann auch keine Freigabe in
Chromium. Beide Wege laufen nebeneinander; das vorhandene Panel arbeitet weiter, bis Sie es umstellen. Einschalten:
Editor → „Panel verbinden“ → „Für Experten“ → „Wandpanel zusätzlich über HTTPS anbieten“.

### Port eintragen

Ab Werk belegt HTTPS keinen Port, damit es nicht mit anderen Apps kollidiert. Zum Einschalten gehört deshalb: In Home
Assistant unter Einstellungen → Apps → PM Panel Studio → Konfiguration → Netzwerk die deaktivierten Ports einblenden,
neben `8094/tcp` den Port 8494 (Beta: 8492) eintragen, speichern und die App neu starten. Startet sie danach nicht, ist der
Port schon belegt: einen anderen eintragen und in der HTTPS-Adresse ebenfalls ersetzen. Der Port 8094 selbst eignet sich
nicht, wenn Music Assistant läuft.

### Zertifikat von dieser App (Vorgabe)

Braucht weder eine Domain noch das Internet. Die App erzeugt ein Stammzertifikat nur für Ihre Installation:

1. **Name prüfen, HTTPS einschalten und speichern.** Vorgegeben ist `homeassistant.local`. Ruft Ihr Panel Home Assistant unter einem anderen Namen auf,
   tragen Sie diesen vorher ein. Ein späterer Wechsel verlangt ein neues Stammzertifikat.
2. **Stammzertifikat herunterladen** und einmal an jedem Panel importieren. Die Schritte für Linux, Windows, iPad und
   Android stehen daneben.
3. **HTTPS-Adresse kopieren** und einmal am Panel öffnen. Danach merkt sich der Browser den Zugang.
4. **Autostart anpassen**, damit das Panel künftig die HTTPS-Adresse öffnet (siehe „Kiosk am Wandpanel“).
5. **Neuen Schlüssel erzeugen** und die HTTPS-Adresse nochmals öffnen, wenn alle Panels umgestellt sind. Der bisherige
   Schlüssel ging unverschlüsselt durch das Netz.

Das Serverzertifikat gilt 397 Tage und erneuert sich selbst, das Stammzertifikat gilt zehn Jahre. Es ist auf den
eingetragenen Namen samt Unternamen und private IP-Adressen beschränkt und taugt nicht für fremde Websites. Sein
privater Schlüssel liegt in den Daten der App und damit auch in deren Sicherungen. Diese sollten verschlüsselt sein.

### Vorhandenes Zertifikat aus /ssl

Geeignet, wenn Sie eine eigene Domain haben, etwa mit der Let's-Encrypt- oder DuckDNS-App, und für Geräte, die kein
eigenes Stammzertifikat annehmen. Wählen Sie „Vorhandenes aus /ssl“ und tragen Sie Name und Dateien ein. Der Name muss
im Heimnetz auf Home Assistant zeigen; manche Router brauchen dafür eine Ausnahme im DNS-Rebind-Schutz. Neue Dateien
übernimmt die App innerhalb einer Minute ohne Neustart. Die Erneuerung selbst ist Sache der ausstellenden App.

### Wenn etwas nicht geht

- **Adresse nicht erreichbar:** In Home Assistant unter Einstellungen → Apps → PM Panel Studio → Konfiguration →
  Netzwerk prüfen, ob für `8094/tcp` ein Port eingetragen ist und in der Adresse derselbe steht.
- **App startet nicht, „port … is already in use“:** Eine andere App belegt den Port. Dort einen freien Port eintragen oder
  das Feld leeren.
- **Browser warnt:** Das Stammzertifikat ist nicht importiert, oder der Name in der Adresse steht nicht im Zertifikat.
- **Zertifikat läuft ab:** Home Assistant zeigt 21, 7 und 1 Tag vorher eine Meldung, bei Zertifikaten mit kurzer
  Laufzeit nur die späteren Stufen. Auch wenn HTTPS nicht startet, erscheint eine Meldung. Die Adresse mit `http://`
  funktioniert auch danach.
- **Zugang gilt je Adresse:** HTTP und HTTPS merken sich den Zugang getrennt.

## Admin-Ansicht am PC

Der Seitenleisten-Eintrag „PM Dashboard“ zeigt die Oberfläche des Wandpanels für Maus und großes Fenster, eingebettet
in Home Assistant (Seitenleiste, Benachrichtigungen und Einstellungen bleiben erreichbar).

- **Modulleiste links:** alle Module des Panels, darunter die Admin-Seiten Türdienst, System, Terminal und Editor.
- **Kopfzeile:** Uhr, Wetter, Anwesenheit, Statuspillen, Suche (Taste `/`) und Meldungsglocke.
- **Startseite:** Blöcke im Raster aus 12 Spalten. „Anpassen“ verschiebt Blöcke (Pfeile), zieht sie am Griff unten
  rechts frei auf jede Breite und Höhe, blendet sie aus und fügt weitere hinzu; der Inhalt passt sich der Blockgröße
  an. „Speichern“ legt die Anordnung in `admin_start` ab (`block:breite:höhe`). Blöcke:
  Aufmerksamkeit (nicht erreichbare Geräte, Meldungen, offene Fenster, schwache Batterien, Updates, neue
  Türnachricht), Hinweise (die Karten des Feeds als Liste), Türen, Klima, Räume, Schnellzugriff (inklusive PCs und
  Wake on LAN), Energie, Pakete, Medien, Termine, Einkauf, Angebote, Sicherheit.
- **Türdienst:** die letzten 60 Nachrichten mit Abschrift und Wiedergabe, die Einstellungen im Überblick (auch der
  Stand der Schalter für Ansage und Gesprächsaufnahme), Haustür öffnen.
- **System:** Systemzustand, Verbindungen der App, offene Meldungen, Sprünge zu Automationen, Geräten, Protokollen
  und weiteren Seiten von Home Assistant.
- **Dateien:** Dateimanager für die Ordner Home Assistant (Konfiguration), share, media, App-Konfigurationen, ssl und
  backup, alle beschreibbar. Hochladen (auch per Ziehen und Ablegen), Herunterladen (Ordner als ZIP), Textdateien
  bearbeiten (Strg+S), anlegen, umbenennen, löschen. Nur für Administratoren: jede Anfrage wird über Home Assistant
  geprüft; über den Panel-Port nicht erreichbar. Achtung: Änderungen an der Konfiguration wirken wie im Editor von
  Home Assistant, ein Fehler in `configuration.yaml` kann den Neustart verhindern.
- **Terminal:** die App „Advanced SSH & Web Terminal“ (oder „Terminal & SSH“) über Ingress eingebettet; sie muss
  installiert und gestartet sein.

- **Schnellsuche:** Strg+K oder „e“ durchsucht Seiten, Bereiche, Geräte, Automationen, Skripte und Entitäten; „c“
  (oder „>“ im Suchfeld) zeigt Befehle wie „Automationen neu laden“ oder „Home Assistant neu starten“.
- **Automationen:** nach Kategorien gruppiert, ein- und ausschalten, ausführen, Verlauf, bearbeiten im Editor von
  Home Assistant.
- **Entitäten und Geräte:** ausblenden, deaktivieren und wieder aktivieren; der Detaildialog jeder Entität hat
  dafür ebenfalls eine Zeile „Verwaltung“. Diese Funktionen nutzen die Verbindung des angemeldeten Benutzers und
  stehen in der Seitenleiste und in der eigenen App bereit.
- **Netzwerk** (auf Wunsch auch am Wandpanel, siehe „Netzwerk am Wandpanel“): Internet (Latenz, Ping, Download, Upload, Durchsatz, Speedtest starten), Clients und alle
  UniFi-Geräte mit Zustand, Auslastung, Temperatur und Updates. Dafür in den App-Optionen „UniFi: API-Schlüssel“
  eintragen (UniFi Network → Einstellungen → Control Plane → Integrationen → API-Schlüssel erstellen) oder Benutzer und
  Kennwort eines lokalen Kontos; die Adresse des Gateways (z. B. `https://192.168.1.1`) steht in den App-Optionen. Ohne Zugang zeigt die Seite die
  Daten der UniFi-Integrationen von Home Assistant („UniFi Network“ und „UniFi Insights“).
  - **Anzeigen für RX und TX:** Der Internetanschluss und jeder verbundene Port haben je eine Anzeige für RX (der Port
    empfängt) und TX (der Port sendet). Der Pfeil zeigt die Richtung aus Sicht des angeschlossenen Geräts: ↓ ist sein Download,
    ↑ sein Upload. Lädt ein PC etwas herunter, steigt deshalb ↓ TX an seinem Port. Am Internetanschluss und am Uplink eines
    Switches ist ↓ RX der Download.
  - **Warum die Ports dem Download folgen:** Das Gateway meldet den Internet-Durchsatz alle paar Sekunden. Die Raten der Ports
    meldet UniFi meist nur alle 30 Sekunden, und zwar als Mittelwert dieses Zeitraums. Beginnt ein Download, zeigt der Port daher
    erst nach bis zu etwa einer Minute denselben Wert. Über den Ports steht, wie alt die Werte sind. Kleine Abweichungen bleiben
    auch danach, weil Momentwert und Mittelwert verglichen werden und am Port auch Verkehr im Heimnetz zählt.
  - **Skala:** Jede Zehnerstufe (1, 10, 100 Mbit/s …) nimmt gleich viel Platz ein, damit auch kleine Raten sichtbar sind.
    Ein halb gefüllter Bogen bedeutet also nicht halbe Auslastung; maßgeblich ist die Zahl in der Mitte. Das Ende der Skala
    ist beim Internet der letzte Speedtest, bei Ports die Verbindungsgeschwindigkeit.
  - **Geräteliste anpassen:** Welche Geräte die Liste „Geräte“ zeigt, legen Sie im Editor unter „Einrichtung → Netzwerk“ fest, siehe
    „Geräteliste der Seite Netzwerk“.
  - **Ports ohne direkten Zugang:** Sie werden an Sensorpaaren „… RX“ und „… TX“ der Integrationen erkannt. Bei „UniFi
    Network“ sind diese Sensoren ab Werk deaktiviert und müssen in Home Assistant eingeschaltet werden.
- **Home Assistant:** Einstellungen, Karte, Energie und Music Assistant öffnen sich als Seiten im Dashboard, ohne
  die Seitenleiste von Home Assistant.

**Als eigene App:** `http://<Home-Assistant>:8123/local/pm-dashboard/index.html` (bzw. die externe Adresse) zeigt das Dashboard
im Vollbild ohne Oberfläche von Home Assistant. Die App legt diese Startseite beim Start im Ordner `www` ab. Die
Anmeldung läuft über das Konto von Home Assistant; wer im selben Browser schon angemeldet ist („Angemeldet bleiben“),
landet direkt im Dashboard. Über HTTPS (z. B. Home Assistant Cloud) lässt sich die Seite im Browser als App
installieren. Fehlte der Ordner `www`, ist ein Neustart von Home Assistant nötig, bevor `/local/` ihn ausliefert.

Am PC gibt es keinen Ruhezustand und keine Rückkehr zur Startseite nach Zeit. Klicks am PC wecken das Wandpanel
nicht. Klingelt es, erscheint unten rechts ein Hinweis mit Sprechen und Türöffner.

Das Wandpanel geht nach der Zeit unter Anzeige und Verhalten → „Ruhezustand nach“ in den Ruhezustand und dunkelt ab.
Eine Berührung weckt es immer. Zusätzlich können Bewegungsmelder es wecken (Einrichtung → Bewegungsmelder am Panel),
solange der Schalter „Bewegungsmelder wecken das Panel“ eingeschaltet ist. Ein Melder ist nicht nötig: Ohne ihn oder
mit ausgeschaltetem Schalter zählt allein die Zeit seit der letzten Berührung. Klingeln, Anrufe und wichtige Meldungen
wecken das Panel in jedem Fall.

## Baukasten: Startseite, Seiten, Räume und Popups frei gestalten

Die Startseite des Wandpanels, jede Modulseite (z. B. Klima, Haushalt), jede Raumseite und jedes Popup (Mehr-Infos einer Entität) lässt sich frei
zusammenstellen. Eine Seite besteht aus Spalten, jede Spalte aus Zeilen, jede Zeile aus Karten. Kommt in einer Zeile
eine Karte hinzu, werden die übrigen schmaler; fällt eine weg, werden sie breiter.

- **Am PC:** Seite öffnen, unten rechts „Bearbeiten“. Es öffnet sich die Vorschau des Wandpanels (1280 × 800), nicht
  die Admin-Ansicht. Popups: im Popup oben „Popup bearbeiten“. Nur für Administratoren von Home Assistant.
- **Am Wandpanel:** fünfmal innerhalb von drei Sekunden auf die Uhr der Startseite tippen und die PIN eingeben. Die PIN
  (4 bis 8 Ziffern) wird im Editor unter „Anzeige und Verhalten → Baukasten am Panel“ festgelegt; ohne PIN ist das
  Bearbeiten am Panel aus. Fünf falsche Eingaben sperren für fünf Minuten. Danach jede Seite über die Leiste öffnen und
  bearbeiten; beim Bearbeiten trägt jedes Symbol der Leiste seinen Namen. Popups öffnen sich wie gewohnt durch langes
  Drücken einer Kachel.
- **Räume bearbeiten:** Ein kurzer Tipp auf einen Raum in der Raumliste der Startseite öffnet dessen Raumseite, auch
  beim Bearbeiten (Ziehen verschiebt die Liste wie bisher). Alternativ in der Leiste „Räume“ öffnen und dort die
  Raumkarte antippen. Mit dem Pfeil oben links geht es zurück, „Fertig“ speichert alle geänderten Räume zusammen.
- **Bearbeiten:** „+“ am Ende einer Zeile fügt dort eine Karte hinzu, „+ Zeile“ unter einer Spalte eine neue Zeile,
  „Spalte“ in der Leiste eine weitere Spalte. Karten und Zeilen am Griff ziehen (auch in andere Zeilen und Spalten), am
  lila Rand rechts die Breite, am Rand unten die Höhe ziehen (Doppeltippen: Höhe nach Inhalt). Das Zahnrad stellt Titel,
  Entität und Werte ein, das Kreuz entfernt. Entfernte Teile der mitgelieferten Seite lassen sich über „+“ zurückholen.
- **Karten:** Zähler (Ring mit Plus, Minus, Zurücksetzen nach 2 s Halten), Timer (Restzeit, Start mit fester Dauer,
  Pause, Abbrechen), Kachel, Wert, Ringanzeige, Taste (Szene, Skript, Taste, Schalter; Schlösser und Alarm nur über ihr
  Popup), Thermostat, Rollladen, Kamera, Kameras (bis zu sechs Bilder in einem Raster, etwa vier auf der Seite Sicherheit), Text,
  Kohleanzünder.
- **„Fertig“** schwebt unten rechts über allem und verschiebt nichts. Es speichert alle geänderten Seiten, beendet das
  Bearbeiten und gilt sofort auf allen Panels. Am Wandpanel ist danach sofort wieder die PIN nötig; ohne Änderung
  verfällt die Freigabe nach 30 Minuten. „Verwerfen“ nimmt alle ungespeicherten Änderungen zurück, „Standard“ stellt
  die mitgelieferte Gestaltung der Seite wieder her.
- **Startseite:** Die Startseite hat ein festes Raster aus drei Spalten. Ist beim Bearbeiten keine Seite geöffnet,
  bearbeiten Sie die Startseite selbst: Teile (Uhr, Datum, Wetter, Personen, Karten, Glocke, Schnellzugriff, Räume …)
  zwischen und in den Spalten ziehen, mit dem Auge aus- und einblenden, an den lila Linien die Spaltenbreite ändern.
  „Fertig“, „Verwerfen“ und „Standard“ gelten wie auf jeder anderen Seite. Am PC öffnet Admin-Ansicht →
  „Startseite des Wandpanels“ → „Startseite bearbeiten“ die Vorschau. Mit 3D-Grundriss hat die Startseite eine feste
  Aufteilung.
- **Bestehende Seiten** bleiben unverändert, bis sie zum ersten Mal bearbeitet werden. Dann wandern ihre Boxen als
  Teile in den Baukasten; was eine Seite später neu mitbringt, erscheint am Ende. Optionale Sonderseiten wie „Shisha“
  werden dabei aus Zähler-Karten aufgebaut, deren Zähler aus der Einrichtung kommen.

## Inhalte: Geräte, Timer, Schwellen, Uhrzeiten und Texte

Der Reiter „Inhalte“ im Editor sammelt, was die Panels zeigen, ab welchen Werten und mit welchen Worten. Ab Werk steht jeder
Wert auf dem bisherigen Verhalten. Ein Schild an jeder Gruppe zeigt „Vorgabe“ oder „angepasst“; „Diese Gruppe auf die Vorgaben
zurücksetzen“ stellt sie wieder her. Änderungen gelten nach dem Speichern sofort, ohne Neustart.

| Gruppe | Einstellbar |
|--------|-------------|
| Haushaltsgeräte | Bis zu 12 weitere Geräte (Trockner, Backofen, Ladestation …), Name, Symbol, Farbe und Zustände von Waschmaschine und Geschirrspüler, bis zu 4 weitere Roboter |
| Timer im Karussell | Bis zu 8 eigene Timer mit Name, Symbol und Farbe |
| Reihenfolge und Mengen | Je Karte eine Stufe nach vorn oder hinten; Zahl der Zeilen, Musikkarten, Schnellzugriffe, Lautsprecher und Fernseher |
| Müllabfuhr | Abfuhrkalender, ausgeblendete Abfuhren, Uhrzeiten |
| Uhrzeiten und Begrüßung | Zeitfenster für Begrüßung, „Morgen“ und Stundenplan, Vorlauf der Termine, eigene Begrüßungen |
| Wetter und Klima | Regenschwellen, Skala des CO₂-Balkens, ein bis drei Boost-Dauern (5 bis 240 min) |
| Seite Klima: Knöpfe | Inhalt des Kastens „Modi“, Zusatzknöpfe (Ofen, Lüften, Szenen, Skripte …), Taste „Lüften“ je Thermostat |
| Rollläden und Tore | Was nur einzeln fährt, was wie ein Tor erst nach Halten fährt, was nicht erscheint |
| Batterien und Verbrauchsmaterial | Grenzen für „kritisch“ und „niedrig“, was als „zu tauschen“ und am Symbol „Wartung“ zählt, Ausnahmen, Lebensdauer von Filter, Bürsten und Wischtuch |
| Sicherheit und Türansagen | Überschrift der Kamera-Aufnahmen, Sätze des Türdienstes und des KI-Pförtners |
| Auswahl statt Erkennung | Fernseher, Aufgabenlisten, ausgeblendete Kalender, Licht-Automationen, Räume, die nie im Freien liegen |
| Ping-Ziele | Bis zu 6 Gegenstellen mit Name, Adresse und Port |

**Weitere Geräte:** Nötig ist nur eine Entität mit dem Zustand. Restzeit, Fortschritt, Programmphase und ein Knopf „Erledigt“
sind freiwillig. Das Panel erkennt übliche Zustände (`running`, `on`, `paused`, `finished` …) selbst. Meldet ein Gerät andere
Wörter, tragen Sie sie unter „Zustände zuordnen“ ein, klein geschrieben und mit Komma getrennt; eigene Wörter gehen vor.

**Reihenfolge:** Eine Stufe entspricht 20 Punkten Relevanz (siehe „Reihenfolge im Feed“), höchstens bis 89. Alarmanlage,
Haustür, amtliche Warnungen, Eilmeldungen und Panel-Meldungen lassen sich nicht verschieben.

**Batterien:** Als „zu tauschen“ gelten kritische Batterien (rot, ab Werk unter 20 %). Niedrige
(gelb, ab Werk unter 35 %) bleiben auf der Seite Wartung sichtbar. Die Zahl am Symbol „Wartung“ nennt die zu tauschenden
Batterien und die verfügbaren Updates zusammen. Zwei Haken ändern die Zählung: niedrige Batterien ebenfalls als „zu tauschen“ (ab Werk
aus) und Updates in der Zahl am Symbol (ab Werk an). Telefone, Tablets und Uhren der
Home-Assistant-App zählen nie mit, sie laden täglich.

**Türansagen:** Leere Felder behalten den mitgelieferten Text. `{g}` steht für „Guten Morgen“, „Guten Tag“ oder „Guten Abend“.
Formulieren Sie die Eröffnung bei sofortiger Annahme so, dass offen bleibt, ob jemand zu Hause ist. Der Hinweis auf eine
Aufzeichnung ist aus rechtlichen Gründen nicht änderbar.

## Lizenz

PM Panel Studio braucht einen Lizenzschlüssel von PM Networks. Ohne gültigen Schlüssel startet die App nur im
**Einrichtungsmodus**: keine Verbindung zu Home Assistant, kein Türdienst, kein Telefon. Wandpanel und Admin-Ansicht
zeigen „Freischaltung erforderlich“ mit der **Installations-ID**, der Editor nur den Reiter „Lizenz“.

| Schlüssel | Stable | Beta-Kanal und Testinstanz | Funktionen |
|-----------|--------|----------------------------|------------|
| keiner | Einrichtungsmodus | Einrichtungsmodus | keine |
| Kundenlizenz | nutzbar | gesperrt | die im Schlüssel enthaltenen Funktionen (je gekauftem Paket) |
| Closed Beta | nutzbar | gesperrt | alle (außer dem Beta-Kanal) |
| Probewoche | nutzbar, 7 Tage | gesperrt | alle (außer dem Beta-Kanal) |
| Developer | nutzbar | nutzbar | immer alle; ein Closed-Beta-Schlüssel ist nicht nötig |

So geht es: Den Schlüssel (`PMPS1.…`) aus dem Kauf bei PM Networks im Editor unter Einstellungen → Lizenz einfügen und
„Freischalten“ wählen. Kundenschlüssel brauchen dabei eine Internetverbindung (Bestätigung, siehe unten); Schlüssel,
die an eine Installation gebunden sind, stellt PM Networks gegen die Installations-ID aus dem Editor aus. Erst nach dem
Freischalten öffnet sich der Einrichtungsassistent. Die App startet sofort, ohne Neustart. Ein Schlüssel
in den App-Optionen (`lizenzschluessel`) gilt zusätzlich zu den im Editor eingetragenen.

- **Probewoche:** Kostenlos im Kundenkonto auf [pm-networks.com/shop](https://pm-networks.com/shop), einmal je Konto
  und Installation. Der Schlüssel ist an die Installations-ID gebunden und gilt sieben Tage mit allen Funktionen
  (außer dem Beta-Kanal). Der Editor zeigt „Probewoche, gültig bis …“ mit der Restlaufzeit. Anders als andere Schlüssel
  hat die Probewoche keine Kulanz und läuft auch im Betrieb ab (stündlich geprüft): Danach zeigen Wandpanel und
  Admin-Ansicht das Sperrbild, bis ein gekaufter Schlüssel eingetragen ist. Er wirkt sofort, ohne Neustart.
- **Mehrere Schlüssel:** Eine Installation nimmt beliebig viele Schlüssel auf, etwa je gekauftem Paket einen.
  Weitere Schlüssel unter „Weiteren Schlüssel hinzufügen“ eintragen; vorhandene bleiben gültig. Freigeschaltet ist
  alles, was die nutzbaren Schlüssel zusammen enthalten. Der Editor listet jeden Schlüssel mit Art, Funktionen,
  Laufzeit und Zustand; einzelne lassen sich entfernen (wirkt ab dem nächsten Start).
- Die Schlüssel sind signiert und werden auf der Installation geprüft. Beim Start und stündlich
  holt die App die signierte **Sperrliste** von pm-networks.com (ein reiner Abruf; Schlüssel, Installations-ID und
  Konfiguration werden nicht gesendet). Ein gesperrter Schlüssel (z. B. nach Erstattung) erscheint ab dem nächsten
  Start als „gesperrt“ und schaltet nichts mehr frei. Ohne Internet gilt die zuletzt geholte Liste.
- **Datenschutz beim Abruf der Sperrliste:** Wie bei jedem Aufruf einer Website erhält der Server dabei die
  IP-Adresse Ihrer Installation, den Zeitpunkt und die Kennung des Programms (HTTP-Client). Die Website läuft über
  Cloudflare; die Abrufe werden nicht ausgewertet und keinem Konto zugeordnet. Einzelheiten, Rechtsgrundlage und
  Speicherdauer stehen in der Datenschutzerklärung unter
  [pm-networks.com/datenschutz#sperrliste](https://pm-networks.com/datenschutz#sperrliste).
- **Bestätigung für gekaufte und ungebundene Schlüssel:** Kundenschlüssel (aus dem Shop) und Schlüssel ohne
  Bindung an eine Installation gelten nur mit einer Bestätigung von pm-networks.com. Die App holt sie beim Eintragen
  und danach stündlich; jede gilt 30 Tage. Zum Eintragen eines solchen Schlüssels ist daher eine
  Internetverbindung nötig, danach mindestens einmal in 30 Tagen. Fehlt die Bestätigung oder ist sie abgelaufen,
  schaltet der Schlüssel ab dem nächsten Start nichts mehr frei, bis wieder eine Verbindung bestand; im laufenden
  Betrieb wird nichts abgeschaltet. Der Editor zeigt je Schlüssel „Bestätigt bis …“ und warnt 7 Tage vorher.
  Dabei sendet die App den Lizenzschlüssel und die Installations-ID; pm-networks.com speichert nur Kennung, eine
  Prüfsumme der Installations-ID und die Zeitpunkte (Einzelheiten:
  [pm-networks.com/datenschutz#bestaetigung](https://pm-networks.com/datenschutz#bestaetigung)).
- Closed-Beta-Schlüssel gelten für eine Installation, Developer-Schlüssel auf jeder.
- Läuft ein Schlüssel ab, bleiben 7 Tage Kulanz; 14 Tage vorher zeigt der Editor einen Hinweis. Gesperrt wird nur beim
  Start der App, nie im laufenden Betrieb, damit Alarmanlage, Türöffner und Klingel nicht plötzlich ausfallen.
- Wer den Schlüssel entfernt, behält die Freischaltung bis zum nächsten Start der App.

## Einrichtung

**Beim ersten Start** erkennt die App passende Entitäten selbst und übernimmt die sicher erkannten (zum Beispiel
Personen, Bewegungsmelder am Panel, Wetter, Klingel, Türöffner, Waschmaschine, Spüler, Saugroboter). Das Panel
arbeitet damit sofort; die Einrichtung meldet, was übernommen wurde, und „Einrichtung speichern“ bestätigt es.
Jedes Feld zeigt weitere **Vorschläge**, „Leere Felder mit Vorschlägen füllen“ übernimmt alle. Wo ein Helfer nötig
ist, legt **„Helfer anlegen“** ihn direkt in Home Assistant an. Die Shisha-Seite erscheint erst mit dem Haken
„Shisha-Seite verwenden“ unter **Startseite und Leiste** → Module in der Leiste.

**Einrichtungsassistent:** Beim ersten Öffnen führt ein Assistent Schritt für Schritt durch Zuhause, Räume
(Startseite, im Freien), Haustür und Klingel mit der Kamera bei Ereignissen, Haushaltsgeräte, Hinweise und Fahrten (mit „Skripte anlegen“), Klima
(Heizperiode, Thermostat-Präfix), Gestaltung und Sprache (Farbthema, Anrede je Person, Weckwort) sowie die Verbindung zum Wandpanel
mit der PIN für den Baukasten am Panel. Jeder Schritt speichert für sich
und lässt sich überspringen; „×“ schließt ihn und setzt beim nächsten Öffnen fort. Nach „Fertig“ erscheint er nicht
mehr. Offene Punkte und weitere Zuordnungen tragen Sie unter Einrichtung nach; **„Einrichtung neu starten“** ruft den
Assistenten erneut auf. Bestehende Installationen gelten als eingerichtet.

Ab Werk ist nichts fest vorgegeben: Jede Installation wählt ihre Entitäten im Editor unter **Einrichtung**
(Seitenleiste „PM Dashboard“ → Einstellungen). Leere Felder schalten die jeweilige Funktion ab. Die Einrichtung ist in
Bereiche gegliedert; jeder zeigt, wie viel zugeordnet ist, und lässt sich auf- und zuklappen. Entitäten wählt eine
Suche nach Name oder Kennung, mehrere erscheinen als Chips. „Exportieren“ und „Importieren“ sichern die Zuordnungen
als JSON-Datei.

| Bereich | Inhalt |
|---------|--------|
| Zuhause | Personen, Bewegungsmelder am Panel, Wetter, Außentemperatur, weitere Außenwerte, Regenmenge, Alarmanlage, Kamera auf der Seite Sicherheit, Schalter „Alles stumm“ |
| Haustür und Klingel | Klingeldienst (keine Klingel, jede Klingel, Ring Intercom), Klingel-Auslöser, Kamera, Türöffner, Schloss, Lautsprecher an der Tür, weitere Klingelsignale |
| Kamera bei Ereignissen | Auslöser (z. B. Person an der Wohnungstür), Kamera und Türöffner im Overlay |
| Haushaltsgeräte | Waschmaschine, Geschirrspüler, Saugroboter: je Gerät genügt die Hauptentität; Restzeit, Programme, Karte und Verbrauchsmaterial sucht das Panel am selben Gerät |
| Karten im Karussell | Hinweis-Sensor, Pakete, Eilmeldung, Angebote und Suchbegriffe der Einkaufsliste, Timer für Duschmodus und Spa; „Skripte anlegen“ für Meldungen und Ansagen |
| Sport | Mannschaften (je ein TeamTracker-Sensor, z. B. Fußball oder American Football), optional der Helfer „Spieltag“ |
| Shisha | Kohleanzünder, Timer, Stumm-Schalter, Leistung, Zähler für Woche, Jahr und Kohle (optionale Sonderseite, ab Werk ausgeblendet) |
| Klima | Heizperiode (Freigabe-Helfer der Heizung), Präfix der Thermostate (leer = alle), Adresse von PM Klima Studio |

**Sport:** Für jede gewählte Mannschaft erscheint eine eigene Spielkarte: am Tag des Anpfiffs als Vorschau, während
des Spiels mit Spielstand und Spielfortschritt im Ring (zusätzlich oben als Live-Anzeige) und bis 12 Stunden nach
Spielende mit dem Ergebnis. Fußball zeigt Halbzeit und Spielminute, Verlängerung und Elfmeterschießen; American
Football Viertel und Spieluhr. Grundlage ist die Integration TeamTracker aus HACS, dort legen Sie je Mannschaft einen
Sensor an (Liga und Mannschaftskürzel, z. B. Bundesliga „BUND“). Ist der optionale Helfer „Spieltag“ an, erscheint die
Vorschau auch schon vor dem Tag des Anpfiffs.

Bereiche im Freien (Balkon, Garten, Terrasse) wählen Sie im Editor unter **Räume und Szenen → Im Freien**. Sie zählen
bei „Lüften“ und auf der Seite Klima nicht als Innenraum. Bereiche mit „Balkon“, „Garten“, „Terrasse“ oder „außen“ im
Namen erkennt das Panel auch ohne Auswahl.

PM Klima erkennt das Panel an der Integration, nicht am Namen der Entitäten. Umbenannte Thermostate, Schalter und
Sensoren von PM Klima erscheinen deshalb weiter an der richtigen Stelle; fremde Entitäten mit „pm_“ im Namen nicht.

**Thermostate:** Raumansicht, Seite Klima und Popup zeigen für jedes Thermostat einen Regler. Der Ring stellt die
Solltemperatur (ziehen oder Minus und Plus), die Füllung folgt ihr. Die gemessene Temperatur steht darunter und als Marke
am Ring. Ausgeschaltet zeigt der Regler „Aus“ statt einer Solltemperatur. Darunter stehen Betriebsart und Boost, bei PM
Klima dazu die Geltungsdauer einer Abweichung und das Lüften. Voreinstellungen des Geräts öffnet ein Tipp auf den Namen.

**Lüften:** Die Taste „Lüften 15 min“ von PM Klima steht nur an Thermostaten ohne Fensterkontakt; mit Kontakt pausiert die
Heizung beim Öffnen von selbst. Im Editor unter **Inhalte → Seite Klima: Knöpfe** blenden Sie sie je Raum ein oder aus.

**Zusatzknöpfe und Modi:** An derselben Stelle wählen Sie Knöpfe für die Seite Klima, zum Beispiel den Schalter „Ofen“ von PM Klima.
Diesen Schalter gibt es, sobald in PM Klima ein Raum die Rolle „Ofen steht in diesem Raum“ hat. Der Kasten „Modi“ zeigt ohne eigene
Auswahl die Heizperiode und die Schalter von PM Klima, soweit sie nicht unter den Zusatzknöpfen stehen.

**Boost:** 30, 60 oder 120 Minuten, danach gilt wieder die vorherige Einstellung. Die Temperatur bestimmt

1. PM Klima: die Höchsttemperatur des Raums,
2. sonst PM Klima Studio, wenn es verbunden ist und das Thermostat steuert,
3. sonst der Wert je Raum im Editor unter „Räume und Szenen → Boost der Thermostate“ (leer = 25 °C bzw. 77 °F), begrenzt auf den
   Höchstwert des Geräts.

**Gefühlte Temperatur:** Startseite (Wetter), Raumkacheln und die Raumansicht (Titelzeile des Thermostats) zeigen
„gefühlt“ neben der Temperatur. Die App rechnet nach Steadman (Formel des australischen Wetterdienstes BoM, wie die
iOS-App): `AT = T + 0,33·e − 0,70·v − 4,00`, `e` Dampfdruck in hPa aus der relativen Feuchte, `v` Wind in m/s. Außen
gelten die Außentemperatur, die Feuchte aus „Außenluftfeuchte“, einem Feuchtesensor unter „Weitere Außenwerte“ oder dem
Wetter und der Wind aus einem Windsensor dort oder dem Wetter (km/h, mph und Knoten werden umgerechnet); in Räumen
Temperatur und Luftfeuchte des Raums ohne Wind. Ohne Feuchtewert entfällt die Angabe, ebenso bei weniger als 1 °C
Abweichung außen und 0,5 °C innen. Sonnenstrahlung geht nicht ein; in praller Sonne fühlt es sich wärmer an als angezeigt.

Die Zuordnungen liegen in `/data/zuordnungen.json` und gehen den App-Optionen vor. Ältere Installationen, deren
Entitäten noch in den App-Optionen stehen, laufen unverändert weiter, bis die Einrichtung etwas anderes festlegt.

In den **App-Optionen** (Einstellungen → Apps → PM Panel Studio → Konfiguration) stehen nur noch Zugänge mit
Kennwort: Telefon und FRITZ!Box, UniFi, Proxmox und `klima_studio_schluessel` (mindestens 16 Zeichen; derselbe Wert
wie `panel_schluessel` in PM Klima Studio, ab 1.2.2).

### Grundriss: Wandlängen und Öffnungsrichtung

Im Editor unter „Grundriss“ zeigt der gewählte Raum an jeder Wand ihre Länge in Metern oder Zentimetern, auch laufend
beim Zeichnen und Ziehen. Der Schalter „Wandmaße“ blendet die Längen zusätzlich an allen Räumen der Etage ein.

Türen und Fenster haben rechts den Abschnitt „Öffnungsrichtung“: „Innen“ öffnet in den Raum, zu dem die Tür gehört,
„Außen“ aus ihm heraus. Das Scharnier sitzt links oder rechts, gesehen vom Raum aus mit Blick auf die Wand. Im
Zeichenfeld geht dasselbe mit dem Kreis am Flügel oder der Taste R (nächste Stellung) und M (links und rechts tauschen).

### Seite „Medien“

Links steht „Läuft gerade“ mit einer Karte je Wiedergabe, höchstens vier. Lautsprecher, die gemeinsam dasselbe spielen, teilen sich eine Karte: Das
erste Auswahlfeld bestimmt, für welchen Lautsprecher der Lautstärkeregler gilt, das zweite die Quelle dieses Geräts. Wiedergabe und Titelsprung gehen
an den Kopf der Gruppe, Ausschalten an alle Lautsprecher der Karte. Ein Tipp auf das Cover öffnet das Gerätefenster. Rechts stehen Lautsprecher,
Fernseher und Fernbedienungen; wie viele und welche Fernseher, legt der Editor unter „Inhalte“ fest.

### Rollläden, Vorhänge, Markisen und Tore

Das Panel bedient jede Entität der Domäne `cover`. Einzurichten ist nichts: Die Seite „Rollläden“ erscheint in der Leiste,
sobald Home Assistant einen Rollladen kennt, und die Raumansicht zeigt die Rollläden des Raums. Der Raum ist der Bereich in
Home Assistant; abweichend lässt er sich im Editor unter „Räume und Szenen“ → „Modi je Raum“ zuordnen.

- **Karte:** Das Fensterbild zeigt, wie weit der Rollladen geschlossen ist. Pfeil nach oben öffnet, nach unten schließt, das
  Quadrat hält an. Meldet der Antrieb eine Position, lässt sich der Behang im Bild mit dem Finger auf eine Zwischenstellung
  ziehen; eine gestrichelte Linie zeigt das Ziel, bis es erreicht ist. Raffstores haben zusätzlich einen Regler oder Tasten
  für die Lamellen. Es erscheinen nur Tasten, die der Antrieb kennt.
- **Prozentzahl:** Unter dem Namen steht die Öffnung, 100 % ist ganz offen. Sie erscheint nur, wenn der Antrieb eine Position meldet.
- **Antippen oder Halten:** Antippen fährt ganz auf oder zu. Halten Sie die Taste, fährt der Antrieb bis zum Loslassen. Kommt das
  Loslassen nicht an (Verbindung weg, Seite geschlossen), hält die App ihn nach spätestens etwa zwei Sekunden an. Antriebe ohne
  Stopp-Funktion fahren beim Halten in Schritten von 5 %, sofern sie eine Position annehmen; sonst wirkt Halten wie Antippen.
- **Gemeinsam fahren:** Im Raum genügt Antippen, für das ganze Haus halten Sie „Alle öffnen“ oder „Alle schließen“ gut eine
  Sekunde. „Stopp“ wirkt immer sofort. Nicht erreichbare Antriebe werden ausgelassen.
- **Markisen, Tore, Dachfenster und Klappen** fahren nie gemeinsam. Tore reagieren nur auf Halten: zwei Sekunden zum Öffnen,
  eine zum Schließen. Tippen auf die Kachel eines Tors öffnet sein Fenster, statt es zu fahren.
- **Erkennung:** Maßgeblich ist die Geräteklasse in Home Assistant (`shutter`, `blind`, `curtain`, `awning`, `garage` …). Fehlt
  sie, entscheidet der Name; „Garage“ oder „Tor“ gilt dann als Tor, „Markise“ als Markise.
- **Ausnahmen:** Editor → „Inhalte“ → „Rollläden und Tore“. Tragen Sie dort zum Beispiel die Terrassentür ein, damit „Alle
  schließen“ sie nicht zufährt, während jemand draußen ist. Das Panel prüft nicht, ob eine Tür offen steht.

### PM Klima Studio im Panel

Das Panel läuft ohne Anmeldung bei Home Assistant und kann Klima Studio daher nicht über Ingress öffnen. PM Panel
Studio reicht Klima Studio deshalb selbst durch:

1. Einen zufälligen Schlüssel mit mindestens 16 Zeichen wählen.
2. In PM Klima Studio unter Konfiguration als `panel_schluessel` eintragen und die App neu starten.
3. In PM Panel Studio als `klima_studio_schluessel` eintragen und die App neu starten.

Danach erscheint „Klima Studio“ in der Modulleiste und auf der Seite Klima. Ohne Schlüssel bleibt Klima Studio wie
bisher nur über die Seitenleiste erreichbar.

### Energie: Gesamtverbrauch und Energiefluss

Die Seite Energie zeigt den Verbrauch kaskadiert wie das Energie-Dashboard von Home Assistant. Grundlage sind
dessen Einstellungen (Einstellungen → Dashboards → Energie). Neue Zähler dort einzutragen genügt; ist die Seite
Energie offen, übernimmt sie Änderungen innerhalb einer Minute.

- **Gesamtverbrauch:** Tragen Sie Ihren Hauptzähler unter „Stromnetz“ als Netzbezug ein, möglichst mit seinem
  Leistungssensor. „Gesamt“ im Energiefluss, die Zahl unter „Verbrauch“ und der Verlauf richten sich dann nach diesem
  Zähler. Mit Solaranlage oder Batterie gilt: Netzbezug minus Einspeisung plus Solar plus Entladung minus Ladung.
  Zähler und Geräte melden nicht gleichzeitig, daher können die Geräte kurz mehr ergeben als „Gesamt“.
- **Leistung in Echtzeit:** Netz, Solar und Batterie brauchen jeweils einen Leistungssensor. Fehlt einer, ist der
  Gesamtwert nicht vollständig bekannt, und „Gesamt“ bleibt die Summe der Geräte.
- **Einzelne Geräte:** Die Kaskade entsteht über „Vorgelagertes Gerät“. Ist der Hauptzähler zusätzlich als Gerät
  eingetragen, zeigt das Panel ihn nicht doppelt.
- **Nicht erfasst:** Was der Hauptzähler misst, aber kein Gerät erklärt.
- **Ohne Hauptzähler** oder solange er nicht erreichbar ist, zählt die Summe der Geräte. Das steht jeweils dabei.
  Reicht seine Aufzeichnung nicht bis zum Anfang des gewählten Zeitraums zurück, gilt bis dahin die Summe der Geräte.

### Sicherheit: Melder im Haus und amtliche Warnungen

Die rote Zahl an „Sicherheit“ zählt ausgelöste Melder im Haus: Rauch, Wasser, Gas, Kohlenmonoxid und Melder der Geräteklasse
„Sicherheit“ (`safety`). Sie verschwindet, sobald kein Melder mehr ausgelöst ist; quittieren lässt sie sich nicht. Welcher Melder es
ist, steht auf der Seite im Kasten „Melder“.

Amtliche Warnungen der Integrationen NINA und MeteoAlarm zählen nicht dazu. Sie stehen auf der Seite im Bereich „Amtliche Warnungen“
und als Hinweis in der Statuszeile, solange sie gelten. Einzurichten ist dafür im Panel nichts.

### Amtliche Warnungen auf der Startseite

Das Panel zeigt amtliche Warnungen als Karten im Feed, je Gefahr eine. Quellen sind zwei Integrationen von Home Assistant. Beide sind
freiwillig, und jede genügt für sich:

- **Deutscher Wetterdienst (DWD)** (`dwd_weather_warnings`): Wetterwarnungen ab Stufe 1 und Vorabinformationen.
- **NINA** (`nina`): Hochwasser, Meldungen des Bevölkerungsschutzes und Wetterwarnungen des DWD ab Stufe 2. Den vollen Text liest das
  Panel über die Aktion `nina.get_details` (Home Assistant ab 2026.11). Ältere Versionen liefern ihn als Attribute; fehlt auch das,
  zeigt das Panel Überschrift, Gebiet und Einstufung aus den Einzelsensoren.

Das Panel erkennt beide an der Integration. Namen und Entitäts-IDs spielen keine Rolle, ein eigener Sensor ist nicht nötig.

**Keine Doppelungen:** Meldet NINA dieselbe Wettergefahr wie der DWD-Sensor, bleibt es bei einer Karte. Stuft NINA höher ein, oder
fehlt die Warnung beim DWD-Sensor, führt NINA. Meldet eine Leitstelle oder Gemeinde dasselbe Wetter, steht das als Zusatz in der
Wetterkarte; bei höherer Einstufung erhält sie eine eigene. Hochwasser steht immer für sich.

| Einstufung | Ring | Platz im Feed | Fenster |
|---|---|---|---|
| extrem | vier Viertel, violett | durchgehend vorn | einmal, auch nachts |
| schwer | drei Viertel, rot | durchgehend vorn | einmal, nachts erst bei Nutzung |
| mäßig | zwei Viertel, orange | zwei Stunden vorn, danach im normalen Umlauf | nein |
| gering oder ohne Angabe | ein Viertel, gelb | zwei Stunden weit vorn, danach weiter hinten | nein |
| Entwarnung | voll, grün | eine Stunde, sofern zur selben Gefahr nichts mehr gilt | nein |

Die Fristen gelten für Hochwasser und Bevölkerungsschutz. Wetterkarten behalten die Stufen des DWD und stehen wie bisher durchgehend
vorn. Antippen öffnet Text, Empfehlung, Absender und Gültigkeit. Das Fenster erscheint je Panel und Gefahr einmal und erst wieder, wenn
die Einstufung steigt.

**Nachbarkreise:** NINA meldet auch Warnungen, die nur für angrenzende Kreise gelten. Das Panel zeigt sie erst ab „schwer“; darunter
erscheinen sie weder im Feed noch in der Statuszeile oder auf der Seite „Sicherheit“. Gilt zur selben Gefahr eine Warnung für den eigenen
Kreis, nennt deren Karte die anderen mit ihrer Einstufung. Allein erscheinen sie mit dem Zusatz „Nachbarkreis“, ohne Vorrang und ohne
Fenster. Den eigenen Kreis entnimmt das Panel dem Namen, den NINA der eingetragenen Region gibt. Lässt sich ein Gebiet nicht sicher
zuordnen, gilt es als eigenes und wird immer gezeigt.

**Eigene Orte:** NINA liefert alle Warnungen, die irgendeinen Teil des eingetragenen Kreises betreffen, also auch eine Schneewarnung für
Höhenlagen am anderen Ende. Unter „Orte für amtliche Warnungen“ (Editor → Startseite und Leiste → Hinweise) wählen Sie bis zu zehn
Gemeinden oder Städte aus ganz Deutschland. Das Panel zeigt dann, was mindestens einen dieser Orte betrifft:

- **Wetterwarnungen** gelten für ganze Gemeinden. Maßgeblich ist die amtliche Fläche der Warnung, nicht die Ortsliste im Text: NINA kürzt
  sie nach 20 Einträgen.
- **Geteilte Warnungen:** Der DWD gibt dieselbe Lage oft in mehreren Teilen mit gleicher Überschrift heraus. Home Assistant behält davon
  nur den ersten. Gilt er nicht für Ihre Orte, sucht das Panel in der Übersicht des Landkreises nach dem Teil, der es tut, und zeigt diesen.
- **Warnungen für einen ganzen Landkreis**, etwa vor Hochwasser, erscheinen immer, wenn einer der Orte darin liegt.
- **Meldungen der Leitstellen** betreffen oft nur einen Ortsteil. Sie erscheinen bis zehn Kilometer um die Mitte der Gemeinde.
- **Im Zweifel sichtbar:** Ist die Fläche nicht abrufbar oder unvollständig, zeigt das Panel die Warnung und fragt nach fünf Minuten erneut.
- Was nur anderswo gilt, behandelt das Panel wie Warnungen für Nachbarkreise (siehe oben): unter „schwer“ gar nicht, ab „schwer“ mit dem
  Zusatz „außerhalb Ihrer Orte“, ohne Vorrang und ohne Fenster. Mit dem Schalter „… für die Umgebung zeigen“ entfällt auch das.

Ohne Auswahl bleibt es bei allen Warnungen des eigenen Kreises. Die Auswahl setzt NINA voraus. Den Sensoren des DWD fehlt die Fläche;
sie folgen der Auswahl nur, wenn NINA dieselbe Warnung meldet. Fläche und Gemeindeliste lädt die App vom Warnportal des Bundes
(`warnung.bund.de`). Übertragen werden dabei die Kennungen der Warnungen und der amtliche Schlüssel des Landkreises, wie es auch NINA tut,
nicht Ihre Orte.

Orte außerhalb der in NINA eingetragenen Regionen ergänzen keine Warnungen: Tragen Sie deren Region zuerst in NINA ein. NINA gibt je Region
nur eine begrenzte Zahl von Warnungen weiter (Vorgabe fünf). Sind alle Plätze belegt, erfährt das Panel von weiteren nichts. Erhöhen Sie
den Wert bei Bedarf in den Optionen der Integration.

**Ausfall:** Ist NINA nicht erreichbar, bleibt die letzte Warnung bis zu ihrem Ablauf stehen, ohne Ablaufzeit höchstens 24 Stunden. Das
Fenster weist darauf hin. Startet das Panel währenddessen neu, ist der letzte Stand nicht mehr bekannt.

**Einstellungen** (Editor → Startseite und Leiste → Hinweise): „Amtliche Warnungen der Einstufung ‚schwer‘ und ‚extrem‘ öffnen einmalig
ein Fenster“ und „Schwere und extreme Warnungen für die Umgebung zeigen“, beide ab Werk an. Ist der zweite Schalter aus, bleiben
Nachbarkreise und andere Orte ganz weg. Unter „Karten im Karussell“ lassen sich alle amtlichen Warnungen
abwählen.

**Zeichen:** Alle Warnungen, auch die des DWD, tragen eigene, animierte Symbole im Stil der Wettersymbole. Je höher die Einstufung, desto
schneller die Bewegung. Die Farben folgen dem Thema. Sind Animationen im Editor oder im Betriebssystem abgeschaltet, erscheint ein
Standbild. Trifft kein Symbol zu, steht dort ein Warndreieck. Es sind keine amtlichen Zeichen; maßgeblich ist der Text der Warnung.

Das Panel ersetzt keine Warn-App und keine Sirene. Es ist auf Home Assistant, das Netzwerk und die Quellen angewiesen; NINA fragt alle
fünf Minuten ab.

### Netzwerk am Wandpanel (UniFi)

Die Seite „Netzwerk“ gibt es auch am Wandpanel, für die Bedienung mit dem Finger aufgebaut wie die übrigen Seiten. Ab Werk ist
sie aus. Einschalten: Editor → **Startseite und Leiste → Module in der Leiste** → „Netzwerk (UniFi)“ anhaken, an die
gewünschte Stelle schieben und speichern.

- **Links, Internet:** Zustand der Verbindung, je eine Anzeige für Download und Upload, Ping, letzter Speedtest und, soweit
  vorhanden, Datenmengen und Ausfälle.
- **Mitte, Ports:** jeder verbundene Port mit einer Anzeige für ↓ Download und einer für ↑ Upload, darüber das Alter der Werte
  (Näheres unter „Netzwerk“ in der Ansicht am PC). Bei mehreren Geräten mit zusammen mehr
  als vier verbundenen Ports wählen Sie oben das Gerät; geöffnet wird zuerst das mit den meisten verbundenen Ports.
- **Rechts, Clients und Geräte:** Anzahl der Geräte im Netz, dazu Gateway, Switches und Access Points mit Zustand,
  Auslastung und Temperatur sowie die Geräte, die Sie selbst hinzugefügt haben. Geräte ohne Verbindung stehen oben.
- **Nur Anzeige:** Speedtest, Diagnose und die Adressen im Netz bleiben der Ansicht am PC vorbehalten.
- **Quelle:** dieselbe wie am PC, also das UniFi-Gateway mit API-Schlüssel (alle drei Sekunden neu) oder die
  UniFi-Integrationen von Home Assistant (dort meist alle 30 Sekunden neu). Abgefragt wird nur, solange die Seite offen ist.

### Geräteliste der Seite Netzwerk

Gateway, Switches und Access Points von UniFi erscheinen von selbst. Alles Weitere legen Sie im Editor unter
„Einrichtung → Netzwerk“ fest; gespeichert wird mit „Einrichtung speichern“, die Panels übernehmen es sofort.

- **Eigenes Gerät hinzufügen:** Name (leer = Name aus Home Assistant), Art (bestimmt das Symbol), Zustand und bis zu sechs
  Werte. Es genügt der Zustand oder ein Wert. Server und NAS, die CPU- und Arbeitsspeicherlast melden (z. B. Proxmox VE),
  schlägt der Editor vor.
- **Zustand:** „an“, „online“, „verbunden“ oder „zu Hause“ heißt online; „aus“, „offline“ oder „abwesend“ heißt offline. Meldet
  ein Erreichbarkeits-Sensor (Geräteklasse „Konnektivität“) selbst nichts, steht dort „unbekannt“, denn dann fehlt nur die Überwachung.
  Andere Entitäten ohne Meldung gelten als „nicht erreichbar“. Ohne Zustand gilt ein Gerät als online, solange es Werte meldet.
- **Werte:** Je Wert wählen Sie CPU, RAM, Temperatur, Speicher, Laufzeit oder eine eigene Bezeichnung. Last und Speicher werden
  ab 90 % hervorgehoben.
- **Erkannte Geräte:** Jedes lässt sich ausblenden, ebenso CPU, RAM und Temperatur. Ausgeblendete Geräte zählen nicht mit; ihre Ports
  bleiben sichtbar.
- **Wartung:** Soll ein Gerät, das oft ausgeschaltet ist, auf der Seite „Wartung“ nicht als ausgefallen zählen, tragen Sie eine seiner
  Entitäten im Editor unter „Wartung und Daten → Systemzustand → Nicht prüfen“ ein.

### Netzbezug und Einspeisung auf der Startseite

Unter **Startseite und Leiste → Strom am Netzanschluss** schalten Sie die aktuelle Leistung in der Statuszeile der
Startseite zu, Netzbezug und Einspeisung getrennt. Ein Tippen öffnet die Seite Energie.

- Grundlage ist der Netzbezug im Energie-Dashboard von Home Assistant; er braucht einen Leistungssensor. Ohne ihn erscheint
  nichts.
- Der Leistungssensor muss die Einspeisung als negativen Wert melden. Misst er nur den Bezug, bleibt die Einspeisung bei
  0 W.
- Bei mehreren Netzzählern werden Bezug und Einspeisung je Richtung addiert. Ist ein Zähler nicht erreichbar, steht „–“.

### Hauptmessung: Werte je Phase

Im Energie-Dashboard gibt es keine Ströme und Spannungen. Ordnen Sie die Sensoren deshalb im Editor unter
**Einrichtung → Hauptmessung** zu: für bis zu drei Phasen Leistung, Strom, Spannung, Leistungsfaktor, Scheinleistung,
Energie und Frequenz. Misst der Zähler die Frequenz nur einmal, tragen Sie sie unter „Netzfrequenz (gemeinsam)“ ein.
Alle Felder sind freiwillig. Erkennt die App einen Zähler mit benannten Phasen (Phase A/B/C, Phase 1/2/3 oder L1/L2/L3),
bietet sie die Zuordnung als Vorschlag an. Fehlen in einer eingerichteten Messung erkannte Werte, ergänzt „Werte ergänzen“
nur die leeren Felder.

- **Gesamtwerte:** Viele Zähler melden Leistung, Strom und Scheinleistung zusätzlich über alle Phasen. Tragen Sie diese
  Sensoren unter „Leistung gesamt“, „Strom gesamt“ und „Scheinleistung gesamt“ ein. Die Kopfzeile der Detailansicht zeigt
  dann genau diese Werte. Ohne sie gilt für die Leistung der Zähler im Energie-Dashboard; was dort fehlt, wird aus den
  Phasen gerechnet und als „Summe der Phasen“ bezeichnet. Ein Gesamtstrom wird nie gerechnet.

- Die Seite Energie zeigt dann rechts oben die Box „Hauptmessung“. Ein Tippen öffnet alle Werte je Phase und den
  Verlauf über 24 Stunden. Der Verlauf braucht Sensoren mit Statistik in Home Assistant.
- **Absicherung je Phase:** Tragen Sie den Nennstrom der Sicherung ein, zeigt der Balken den Strom im Verhältnis dazu und
  warnt ab 80 %. Ohne Angabe zeigt er den Anteil der Phase an der Leistung aller Phasen. Die Anzeige ersetzt keine Prüfung
  durch eine Elektrofachkraft.
- **Spannung:** Liegt sie länger als zehn Minuten unter 207 V oder über 253 V (230 V ± 10 %), erscheint ein Hinweis. Netze
  mit anderer Nennspannung bewertet das Panel nicht.

## Schutz am Panel

- Entriegeln, Öffnen und Türöffner lösen erst nach 2 Sekunden Halten aus; die Bedingung wird beim Drücken geprüft.
- Unscharf schalten nur nach 2 Sekunden Halten, mit Code, falls die Alarmanlage einen verlangt.
- Gesperrte Dienste am Panel: `hassio`, `recorder`, `backup`, `shell_command`, `rest_command`, `python_script`,
  `pyscript`, `logger`, `system_log`, `frontend`, `lovelace`, `cloud`, `ffmpeg`; bei `homeassistant` nur
  `turn_on`, `turn_off`, `toggle`, `update_entity`.
- Lesende Abfragen nur über eine feste Liste (To-dos, Verlauf, Logbuch, Kalender, Statistik).

## Kiosk am Wandpanel (Linux)

Chromium mit eigenem, dauerhaftem Profil starten (nicht inkognito, sonst geht der Zugang verloren):

```sh
chromium --kiosk --noerrdialogs --disable-session-crashed-bubble --disable-infobars \
  --autoplay-policy=no-user-gesture-required \
  --unsafely-treat-insecure-origin-as-secure="http://homeassistant.local:8098" \
  --use-fake-ui-for-media-stream \
  --check-for-update-interval=31536000 --overscroll-history-navigation=0 \
  --user-data-dir="$HOME/.config/pm-panel" "http://homeassistant.local:8098/"
```

Die beiden Zeilen `--unsafely-treat-insecure-origin-as-secure` und `--use-fake-ui-for-media-stream` braucht das
Gegensprechen an der Haustür: Browser geben das Mikrofon sonst nur über HTTPS frei, und das Panel hat niemanden, der
die Mikrofon-Abfrage bestätigt. Die Adresse muss genau der im Kiosk geöffneten entsprechen (Schema, Name, Port).
Verschlüsselt ist die Verbindung damit nicht. Wer HTTPS eingerichtet hat, öffnet hier `https://homeassistant.local:8494/`
und lässt die erste der beiden Zeilen weg.

`--autoplay-policy=no-user-gesture-required` erlaubt den Hinweiston bei Meldungen mit Priorität hoch auch ohne
vorherige Berührung, ebenso den Klingelton am Haustür-Overlay (siehe „Gegensprechen an der Haustür“). Ohne den
Parameter spielt das Panel Ton erst nach der ersten Berührung seit dem Start; nach einem Neuladen klingelt es also erst
wieder, wenn das Panel einmal berührt wurde.

Lautstärke: Die App steuert den Ton bis zum vollen Ausschlag aus, lauter geht es nur über das System. Die
Lautsprecher mancher Tablets sind leise; unter Linux mit PipeWire oder PulseAudio lässt sich die Systemlautstärke über
100 % anheben. Dazu im Autostart vor Chromium `pactl set-sink-volume @DEFAULT_SINK@ 150%` ausführen (Werte über 150 %
verzerren meist hörbar) und prüfen, dass der Ausgang nicht stumm ist (`pactl set-sink-mute @DEFAULT_SINK@ 0`).

Beim ersten Start einmal die Adresse mit `?token=…` aus dem Editor öffnen. Bildschirmschoner und Energiesparen des
Desktops abschalten; die App dunkelt selbst ab. Für den Autostart eine `.desktop`-Datei unter `~/.config/autostart/`
mit obiger Befehlszeile anlegen.

## Meldungen

Das Wandpanel zeigt alle Meldungen, die eine Automation über `script.panel_meldung` schickt, mit Symbol, Priorität
und Bestätigen/Später. Dieselben Aufrufe können weitere Anzeigen im Haus bedienen. Ein Browser-Mod-Popup mit gleicher Kennung liefert den
ausführlichen Text (etwa das Morgen-Briefing). Geschlossen wird mit `script.panel_meldung_schliessen` oder
`browser_mod.close_popup` derselben Kennung, sonst nach der Laufzeit. Im Editor abwählbar („Panel-Meldungen“).

**Skripte anlegen.** Die App hört die Aufrufe dieser Skripte mit; die Skripte selbst tun nichts. Fehlen sie, legt
Einrichtung → Karten im Karussell → **„Skripte anlegen“** `script.panel_meldung`, `script.panel_meldung_schliessen` und
`script.panel_ansage` mit passenden Feldern an. Vorhandene Skripte bleiben unverändert. Von Hand geht es so
(Einstellungen → Automationen und Szenen → Skripte → YAML):

```yaml
alias: Panel-Meldung
mode: parallel
fields:
  tag: { name: Kennung, selector: { text: {} } }
  titel: { name: Titel, selector: { text: {} } }
  text: { name: Text, selector: { text: {} } }
  icon: { name: Symbol, selector: { text: {} } }
  stufe: { name: Stufe, selector: { select: { options: [passiv, aktiv, zeitkritisch, kritisch] } } }
  laufzeit_min: { name: Laufzeit (Minuten), selector: { number: { min: 1, max: 1440 } } }
  bestaetigen_entity: { name: Bestätigen-Taste, selector: { entity: { domain: input_button } } }
sequence:
  - delay: { seconds: 0 }
```

Für `script.panel_meldung_schliessen` genügt das Feld `tag`, für `script.panel_ansage` die Felder `text`, `titel`,
`engine` und `stimme`.

Beispiel:

```yaml
action: script.panel_meldung
data:
  tag: waschmaschine
  titel: Waschmaschine
  text: Die Wäsche ist fertig.
  icon: washing-machine
  stufe: aktiv
```

### Stufen

`script.panel_meldung` nimmt im Feld `stufe` (oder wie bisher `prioritaet`) eine von vier Stufen. Nacht heißt: Sonne
unter dem Horizont (`sun.sun`).

| Stufe | Verhalten | Laufzeit |
|-------|-----------|----------|
| `passiv` | nur Glocke, keine Feed-Karte; weckt nie, kein Popup, kein Ton | 15 min |
| `aktiv` | weckt das Panel (nachts nicht); Popup nur, wenn das Panel schon wach war; kein Ton | 60 min |
| `zeitkritisch` | weckt, Popup mit gelbem Halo, einmal kurzer Ton; nachts nur Feed und Glocke | 120 min |
| `kritisch` | durchbricht Ruhe und Nacht, Popup mit rotem Halo; Ton bis zur Bestätigung (höchstens 3 × alle 20 s) | 240 min |

Alte Werte gelten weiter: `high` = kritisch, `normal` = aktiv, `low` = passiv; fehlt die Angabe, ist es aktiv. Der Ton
folgt der Einstellung „Ton bei hoher Priorität“ (`ton_hoch`) und dem Schalter „Alles stumm“ aus der Einrichtung (Sicherheitsmeldungen
ausgenommen). Der Klingelton der Haustür ist davon unabhängig (siehe „Gegensprechen an der Haustür“). Passive
Meldungen erscheinen jetzt auch als Karte im Feed (zuvor nur unter der Glocke).

Halo statt Rahmenglühen: Bei `kritisch` (rot) und `zeitkritisch` (gelb) laufen drei Wellen im Abstand von 0,8 s dreimal
aus dem Rand des Popups nach außen; das frühere Blinken des Bildschirmrands entfällt. Bei abgeschalteten Animationen
(Einstellung „Animationen“) und mit `prefers-reduced-motion` bleibt das Popup ruhig.

### Reihenfolge im Feed

Der Feed ist nach Relevanz (0–100) sortiert und rotiert wie zuvor; je höher die Relevanz, desto etwas länger die
Verweildauer (× 0,8 bis × 1,4). Beispiele: Eilmeldung und Wetterwarnung ab Stufe 2 100, übrige amtliche Warnungen je nach Einstufung und Alter (siehe oben), kritische Meldung 100, zeitkritische 90,
Timer kurz vor Ende (unter 2 min) 95, sonst 70, Termin 60 + 35 · (1 − Rest/3 h), Müll am Vorabend ab 18 Uhr und morgens
vor der Abholung 80 (sonst 30), Lüften und Offen 55, Wetterwechsel 45, übrige Hinweise 40, „Alles in Ordnung“ 10.
Pakete (höchster Wert der aktiven Sendungen): in Zustellung 75, Problem 70, heute erwartet oder abholbereit 60, sonst 40,
nur noch heute Zugestelltes 30. Uhrzeiten, Mengen und der Rang einzelner Karten sind unter „Inhalte“ einstellbar.

Termine: Die Karte „Morgen“ erscheint ab Werk von 20 bis 1 Uhr (nach Mitternacht als „Heute“ mit dem gerade begonnenen Tag, Relevanz 50).
Kalender aus der Einstellung „Stundenplan“ (Editor → Wartung und Daten) erzeugen weder „Als Nächstes“ noch „Morgen“; sie
zeigen täglich ab Werk von 5:30 bis 9 Uhr die Karte „Stundenplan“ mit den Einträgen des Tages (Relevanz 55, abschaltbar im Editor).

### Pakete

Die Karte „Pakete“ liest den Paket-Sensor aus der Einrichtung und erscheint, wenn der Zustand (aktive
Sendungen) größer als 0 ist oder das Attribut `zugestellt_heute` größer als 0. Der Ring zeigt die Stufe der ersten Sendung
von 4, die Zahl die aktiven Sendungen; die Liste nennt ab Werk bis zu fünf Sendungen mit Versender, Titel, Status und Termin. Ein
Tipp öffnet das Popup mit allen Sendungen (Stufenleiste, Termin, letztes Ereignis, Sendungsnummer). Die Hinweiszeilen
`paket` (nur bei gesetzter Option) und `spueler` des Hinweis-Sensors werden im Feed nicht gezeigt, weil es dafür eigene
Karten gibt. Im Editor
lässt sich die Karte unter „Pakete“ abwählen.

## Hinweise

Die App berechnet diese Hinweise selbst aus Home Assistant, ohne Vorlage und ohne Helfer:

| Hinweis | Quelle | Einstellbar |
|---------|--------|-------------|
| Offen | `binary_sensor` mit Geräteklasse Fenster, Tür, Öffnung, Garagentor (ohne Gruppen) | Ausnahmen (Einrichtung) |
| Lüften | Luftfeuchte und CO₂ je Raum (nur Sensoren mit Bereich, ohne Außensensoren) | Grenzwerte, Vorgabe 65 % und 1.200 ppm |
| Müll | Kalender von Waste Collection Schedule oder mit Müll/Abfall im Namen; heute, morgen ab 16 Uhr | Uhrzeit |
| Pollen | DWD-Pollenflug, Polleninformation oder `pollen` im Namen; morgens ab „mäßig“ | Stufe, Uhrzeit |
| Gerät fertig | Waschmaschine und Spüler der Einrichtung, bis zur Quittung, höchstens 12 h | Dauer |
| Fahrten | bis zu drei Fahrzeit-Sensoren (Einrichtung → Hinweise und Fahrten) | Zeitfenster, Arbeitstage |
| Eilmeldung | Eilmeldungs-Sensor der Einrichtung, bis 2 h nach Erscheinen | – |

**Eigene Hinweise** aus Automationen:

```yaml
action: event.fire
data:
  event_type: pm_panel_studio_hinweis
  event_data:
    titel: Besuch
    text: Oma kommt um 15 Uhr
    dauer_min: 120
```

Weitere Felder: `id` (zum gezielten Ersetzen), `wert`, `art` (Symbol, etwa `muell`, `offen`) und `loeschen: true`.

Ein eigener **Hinweis-Sensor** (Einrichtung → Karten im Karussell → Weitere Zuordnungen) ergänzt das: Er liefert im
Attribut `zeilen` je Zeile `schluessel|Titel|Wert|Hinweis`. Für Arten, die die App selbst kennt, gilt die App.
Meldet eine Automation denselben Vorgang als eigenen Hinweis und über diesen Sensor, erscheint nur der eigene Hinweis.
Als gleich gilt er, wenn Art und Text übereinstimmen und sich die Titel nur in der Länge unterscheiden.
Einzelne Kartentypen lassen sich unter „Startseite und Leiste“ ausblenden.

## Klingel und Türdienst

Der **Klingeldienst** (Einrichtung → Haustür und Klingel) legt fest, was beim Klingeln geschieht:

| Klingeldienst | Verhalten |
|---------------|-----------|
| Keine Klingel | Kein Haustür-Overlay, kein Klingelbuch, kein Türdienst |
| Jede Klingel | Jede Klingel aus Home Assistant: `binary_sensor` (Wechsel auf „an“), `event` (z. B. `event.tuerklingel`), `button` oder `input_button` (jeder neue Zeitstempel). Overlay „Haustür“ mit Kamera und Türöffner, Klingelbuch, Türdienst über einen Lautsprecher |
| Ring Intercom | Zusätzlich **Sprechen** am Panel und der Türdienst mit eigener Sprechleitung (Anrufbeantworter mit Abschrift, optional KI-Gespräch). Voraussetzung ist die Integration **PM Ring Intercom** |

Klingelt es, zeigt das Panel das Overlay „Haustür“: Schließen, Tür öffnen (2 Sekunden halten) und mit Ring Intercom
**Sprechen**. Test ohne Klingeln: im Editor „Haustür testen“ (spielt auch den Klingelton).

Gegensprechen mit Ring Intercom: Das Mikrofon des Panels geht an die Haustür, der Ton der Haustür kommt aus dem
Lautsprecher des Panels. Die App vermittelt nur den Verbindungsaufbau (WebRTC über Home Assistant). Ohne freigegebenes
Mikrofon meldet das Panel „Mikrofon gesperrt“; dann fehlen die Chromium-Parameter aus „Kiosk am Wandpanel“.
Kommt das Gespräch nicht zustande, steht der Grund im Overlay, bis es geschlossen oder erneut gesprochen wird.

### Türdienst

Der Türdienst ist ab Werk aus und wird im Editor unter „Türdienst“ eingeschaltet. Ist niemand aus den Personen zu
Hause, meldet er sich sofort, sonst nach der eingestellten Zeit ohne Öffnen. Mit dem KI-Gespräch kann er auf Wunsch auch
bei Anwesenheit sofort übernehmen, siehe „Pförtner nimmt sofort an“.

**Mit jeder Klingel:** Die App spricht die Warteansage (Gruß nach Tageszeit) über den **Lautsprecher an der Tür**
(`media_player`, Einrichtung) und nach der Frist eine Abwesenheitsansage. Dann geht eine Push „Klingeln an der Haustür“
mit dem Kamerabild der Haustür an die eingestellten notify-Dienste. Ohne Lautsprecher entfällt die Ansage, die Push
bleibt.

**Mit Ring Intercom:** Die App nimmt das Gespräch selbst an (WebRTC mit aiortc, Signalisierung über PM Ring Intercom).

0. **Vorlauf:** Ring schaltet die Sprechleitung an der Tür erst einige Sekunden nach dem Verbindungsaufbau durch.
   Bis dahin läuft Stille (`pforte_vorlauf_s`, Vorgabe 3 s). Das Protokoll nennt bei jedem Klingeln die gemessenen
   Zeiten („verbunden …, erster Ton …“), danach lässt sich der Wert anpassen.
1. **Warteansage:** Gruß nach Tageszeit und eine Warteformel, etwa „Einen schönen guten Morgen. Einen Moment bitte,
   ich melde Sie im Haus an.“, danach die Wartemelodie „Abendglocke“ in Schleife. Grüße: Morgen 5–10 Uhr, Mittag
   11–13, Nachmittag 14–17, Abend 18–21, Nacht 22–4 Uhr. Die Formeln wechseln, nie zweimal hintereinander gleich.
2. **Anrufbeantworter:** Ansage mit Hinweis auf den Signalton, Signalton, Aufnahme. Sie endet nach 3 Sekunden Stille,
   nach 8 Sekunden ohne Sprache oder spätestens nach der längsten Nachricht.
3. **Auswertung:** Die Aufnahme liegt als WAV im Ordner `pforte_ordner` unter `/media` (z. B. ein Netzlaufwerk mit
   Verwendung „Medien“; leer = lokal unter `/media/pm_panel_studio/haustuer`; die letzten 120 Aufnahmen bleiben,
   Nachrichten und Gesprächsaufnahmen zusammen, ältere entfallen nach den Löschfristen, siehe „Aufzeichnung und
   Datenschutz“). Je Tag ein
   Ordner, darin getrennt `wav` und `json` (Zeit, Länge, Abschrift). Ist die Freigabe nicht eingehängt, bleibt die
   Aufnahme lokal. Die Spracherkennung (Editor; leer = die erste in Home Assistant) schreibt sie ab. Die Abschrift
   geht per Push an die eingestellten notify-Dienste und erscheint als Meldung am Panel. Zusätzlich feuert das
   Ereignis `pm_panel_studio_haustuer` (`text`, `datei`, `dauer_s`, `nachricht`).

**Pförtner nimmt sofort an** (Editor → Türdienst → KI-Gespräch, ab Werk aus, nur mit eingeschaltetem KI-Gespräch): Der
Pförtner begrüßt den Besucher gleich nach dem Verbindungsaufbau und fragt nach dem Anliegen, ohne Warteansage und
Wartezeit. Das gilt unabhängig davon, ob jemand zu Hause ist; die Begrüßung lässt das offen.

- **Im Haus klingelt es unverändert:** Klingelton und Overlay am Panel sowie eigene Automationen auf die Klingel laufen
  gleichzeitig. Das Overlay zeigt das Gespräch mit, und „Sprechen“ übernimmt jederzeit.
- **Nach der Übernahme keine Push:** Übernimmt ein Bewohner oder wird die Haustür geöffnet, bevor der Pförtner sein
  Gespräch zusammengefasst hat, geht bei Anwesenheit keine Nachricht über das bisher Gesagte. Ist die Gesprächsaufnahme
  eingeschaltet, gehört es zur Aufnahme.
- **Der Besucher sagt nichts:** Ist jemand zu Hause, folgen Warteansage und Melodie, nach der Wartezeit der
  Anrufbeantworter. Ist niemand da, geht wie bisher eine Push „Klingeln an der Haustür“.
- **KI nicht erreichbar:** Es geht mit Warteansage, Melodie und Anrufbeantworter weiter wie ohne die Einstellung.
- **Hinweis auf die Aufzeichnung:** Er wird auch hier vor der ersten Frage gesprochen und lässt sich unter „Aufzeichnung
  und Datenschutz“ abschalten.
- **Gesprächsagent:** Er erhält vor der ersten Äußerung des Besuchers eine Zeile, die mit `[Haus]` beginnt: Er soll nicht
  behaupten, dass niemand da ist, und keine Auskunft über die Anwesenheit geben. Seine eigenen Anweisungen in Home
  Assistant sollten dem nicht widersprechen.

**Lautstärke und Test:** „Lautstärke an der Tür“ (0–100 %, Vorgabe 100 %) skaliert die Sprechleitung (100 % =
unverändert) bzw. setzt die Lautstärke des Lautsprechers an der Tür; dessen vorige Lautstärke stellt die App danach
wieder her. „An der Tür testen“ spielt eine Testansage und die Wartemelodie mit dem Wert des Reglers, auch
ungespeichert; „Hier anhören“ spielt dieselbe Probe im Browser des Editors. Die Stimme für Ansagen (Sprachausgabe,
Sprache, Stimme) steht im selben Reiter.

**Übernehmen:** „Sprechen“ am Panel beendet die Sitzung der App sofort, das Panel verbindet sich danach selbst (auch
während Ansage, Melodie oder Aufnahme; eine begonnene Nachricht wird trotzdem ausgewertet). Nimmt jemand den Anruf in
der Ring-App an, beendet Ring die Sitzung der App, und der Türdienst hört auf. Ob Ring dabei die Sitzung der App
tatsächlich beendet oder beide parallel zulässt, zeigt der erste Versuch im Protokoll („Ring hat die Sitzung beendet“).
Wird die Haustür geöffnet (Türöffner oder Schloss der Haustür aus der Einrichtung), endet der Türdienst sofort und ohne
Push, auch wenn niemand das Gespräch angenommen hat. Bei bereiter Klingelöffnung klingelt der Panel-Auslöser
nicht, der Türdienst bleibt dann aus.

**Wenn der Türdienst scheitert:** Kommt keine Verbindung zustande, geht eine Push „Türdienst ohne Verbindung“ mit Uhrzeit
und Grund an dieselben notify-Dienste, bei einem Fehler im laufenden Gespräch „Türdienst abgebrochen“. Beides erscheint auch
als Meldung am Panel und im Overlay, je Klingelserie (45 Sekunden) einmal. Einzelheiten nennt das Protokoll.

**Nachrichten anhören:** In der Meldung „Nachricht an der Haustür“ über „Anhören“, außerdem auf der Seite Sicherheit
unter „Zugang“ in der Liste „Nachrichten an der Haustür“ (die letzten 10). Ältere Aufnahmen bleiben im Medienbrowser.

Einstellungen im Editor unter „Türdienst“: an/aus, Lautstärke und Test, Stimme, Wartezeit, längste Nachricht, beide
Ansagetexte (leer = abwechselnde Formeln), Push-Empfänger (notify-Dienste) und Spracherkennung.

### Haustür öffnen: Knopf und Prüfungen

Editor → Türdienst → „Haustür öffnen“, nur mit Klingeldienst Ring Intercom. Die Haustür öffnet nach einem Gespräch auf zwei
Wegen: Ein Mensch drückt den Knopf in der Mitteilung, oder ein **scharf geschalteter** Weg (Kennwort oder Einmalcode) wurde an der
Klingel bestanden. Ab Werk ist alles aus. Pakete öffnen nie selbsttätig.

**Entsperren** (`pforte_push_entsperrt`, ab Werk an): Der Knopf „Haustür öffnen“ trägt die Angabe `authenticationRequired`.
Am gesperrten Telefon fragt er zuerst nach Face ID, Fingerabdruck oder Gerätecode (iPhone, Android ab Version 12).

**Prüfungen** (`tuer_regeln`, ab Werk aus): Ein festes Regelwerk wertet aus, was im KI-Gespräch gesagt wird, und meldet das
Ergebnis in Mitteilung, Klingelbuch und Ereignis. Die KI ist daran nicht beteiligt und erfährt es nicht.

| Weg | Stellungen | Bestanden, wenn |
| --- | --- | --- |
| Kennwort (`tuer_kennwort`) | `aus`, `probe`, `scharf` | Kennwort der Person stimmt, ihr Telefon ist zu Hause gemeldet, und die Wohnungstür war in den letzten 30 Minuten offen (`tuer_spur_min`) |
| Einmalcode und Kennwort (`tuer_code`) | `aus`, `probe`, `scharf` | Kennwort stimmt und der Code derselben Person ist noch nicht verbraucht; der Standort spielt keine Rolle |
| Pakete (`tuer_paket`) | `aus`, `tipp`, `probe` | `tipp`: nennt nur die Sendung in der Mitteilung. `probe`: vermerkt zusätzlich, ob die Tür aufgegangen wäre |

„Probe“ heißt: „Hätte geöffnet“ oder „Hätte nicht geöffnet, weil …“, mehr geschieht nicht. Ein verwendeter Code gilt auch im
Probelauf als verbraucht.

„Scharf“ heißt: Sind alle Bedingungen erfüllt, betätigt die App den zugeordneten Türöffner sofort und meldet es mit Weg und Person.
Das gilt zu jeder Uhrzeit. Bei jedem Zweifel bleibt die Tür zu: unbekannter Standort, nicht prüfbarer Agent, laufende Sperre, kein
zugeordneter Öffner, Übernahme am Panel während der Prüfung. Steht nur einer der beiden Wege auf „Scharf“, öffnet nur dieser. Ein
Update schaltet nie scharf; im Editor ist die Stellung eigens zu bestätigen. Ob die Tür tatsächlich aufging, kann die App nicht feststellen.

**Einrichten**

1. Dem Gesprächsagenten in Home Assistant den Gerätezugriff nehmen („Assist“ abwählen). Darf er Geräte steuern, führt er bei
   eingeschalteten Prüfungen kein Gespräch, und der Anrufbeantworter übernimmt.
2. Unter Einrichtung die Personen zuordnen, dazu den Kontakt der Wohnungstür (Rolle `tuer_spur`, `binary_sensor`, „an“ =
   offen) und für Pakete den Paket-Sensor.
3. Hauptschalter und gewünschte Wege einschalten, speichern. Empfohlen: zuerst „Probelauf“, erst danach „Scharf“.
4. Je Person ein Kennwort festlegen: drei bis sechs verschiedene Wörter ohne Zahlen, die nicht zusammengehören. Danach bei Bedarf
   die Codekarte erzeugen und drucken. Die Codes erscheinen nur einmal.

**An der Klingel:** „Kennwort“ sagen, dann das Kennwort. Ist der Einmalcode eingeschaltet, fragt die App danach immer nach dem
Code. Im Probelauf folgt stets derselbe Satz, gleich ob die Angaben stimmten; geprüft wird erst danach. Mit einem scharfen Weg
bittet die App um einen Moment und prüft. Danach ist die Tür offen, oder es folgt derselbe Satz wie im Probelauf, ohne Grund.

**Sperre:** Drei Fehlversuche sperren Kennwort und Code für 30 Minuten, sechs binnen 24 Stunden bis zur Freigabe im Editor. Ein
Fehlversuch zählt nur, wenn „Kennwort“, „Passwort“ oder „Code“ gefallen ist oder nur sechs Ziffern genannt wurden. „Nein danke“
auf die Rückfrage zählt nicht.

**Datenschutz:** Kennwort und Code gehen nicht an die KI und stehen nicht in Mitteilung, Anzeige, Aufnahme, Klingelbuch, Ereignis
oder Protokoll. `/data/tuerregeln.json` enthält nur Prüfwerte (PBKDF2) und ist Teil der Sicherungen von Home Assistant. Sobald „Kennwort“ oder ein Code gefallen ist, bleibt der Rest der Gesprächsaufnahme stumm; fallen sie im Gespräch mit einem
Bewohner oder auf dem Anrufbeantworter, wird die Aufnahme verworfen. Solange Kennwort oder Einmalcode eingeschaltet sind, zeigt der
Anrufbeantworter seine Abschrift erst nach der Nachricht statt laufend, und eine Äußerung im KI-Gespräch ohne Abschrift (Spracherkennung
ausgefallen) wird nicht aufbewahrt; der Besuch wird trotzdem gemeldet. Ohne das Stichwort davor oder danach gilt ein Kennwort als
gewöhnliches Gespräch. Fällt die Spracherkennung bei einer Gesprächsaufnahme mit Bewohnern oder einer Nachricht auf dem
Anrufbeantworter aus, bleibt die Aufnahme ungeprüft erhalten. Die Spracherkennung hört beides; empfohlen ist eine im eigenen Netz. Ändern dürfen Kennwörter, Codes und die Schalter dieses Abschnitts nur Administratoren, nicht das Wandpanel. Dasselbe gilt
für alles, woran die Prüfung hängt: Empfänger der Mitteilungen, Gesprächsagent, Spracherkennung, Türöffner, Personen und den Kontakt der
Wohnungstür.

Das Ereignis `pm_panel_studio_haustuer` enthält bei einer Prüfung zusätzlich `regel` mit `weg`, `auf` (Ergebnis der Prüfung),
`probe` und, wenn der Öffner betätigt wurde, `geoeffnet`. **Bitte daran keine Automation hängen, die die Haustür öffnet.**

### Schalter für Ansage und Gesprächsaufnahme

Zwei Schalter in Home Assistant steuern den Türdienst im Alltag, etwa aus einem Dashboard oder einer Automation. Beide
sind optional und stehen unter Einrichtung → Haustür und Klingel → Weitere Zuordnungen. Erlaubt sind `input_boolean`
und `switch`; „+ Helfer anlegen“ legt jeweils einen `input_boolean` an. Ein neu angelegter Helfer steht auf „aus“.

Sobald ein Schalter zugeordnet ist, erscheint er auf der Seite Sicherheit links im Block „Türdienst“ und lässt sich
dort mit einem Tippen umlegen. Wer die Gesprächsaufnahme dort einschaltet, bestätigt vorher einen kurzen rechtlichen
Hinweis mit dem Stand des gesprochenen Hinweises und der Löschfrist. Ausschalten geht ohne Rückfrage.

| Rolle | Schalter an | Schalter aus | Nicht zugeordnet |
| --- | --- | --- | --- |
| Türdienst-Ansage (`tuerdienst_ansage`) | Warteansage, Melodie und Anrufbeantworter wie eingestellt | keine Ansage an der Tür | allein die Einstellung „Türdienst“ im Editor |
| Gesprächsaufnahme (`haustuer_aufnahme`) | jedes Klingeln wird aufgezeichnet | keine Aufnahme | keine Aufnahme |

Die Türdienst-Ansage wirkt nur, wenn der Türdienst im Editor eingeschaltet ist. Ist der Schalter zugeordnet, aber in
Home Assistant nicht erreichbar, gilt er als aus.

**Gesprächsaufnahme** (nur mit Klingeldienst Ring Intercom): Ist der Schalter an, zeichnet PM Panel Studio jedes
Klingeln auf, auch wenn jemand das Gespräch annimmt.

- **Mit Ansage:** Die App hört von der Annahme an mit, auch während Warteansage und Melodie. Läuft der
  Anrufbeantworter oder das KI-Gespräch, ist das Gesagte Teil der Nachricht wie bisher.
- **Ohne Ansage:** Die App nimmt das Gespräch an, spricht nur den Hinweis auf die Aufzeichnung (siehe unten) und hört
  mit, bis jemand übernimmt, die Haustür geöffnet wird oder die Wartezeit plus die längste Nachricht vorüber ist. Es
  geht keine Push. Ist der Hinweis im Editor abgeschaltet, ist an der Tür nichts zu hören.
- **Am Panel angenommen:** Der Browser des Panels nimmt Besucher und eigenes Mikrofon gemeinsam auf und reicht die
  Aufnahme nach dem Auflegen an die App. Hatte die App das Gespräch vorher gehalten, kommen beide Teile in dieselbe
  Datei.
- **In der Ring-App angenommen:** Das Gespräch läuft dann über Ring selbst und lässt sich nicht aufzeichnen. Erhalten
  bleibt der Teil bis zur Annahme.
- **In PM HomeControl angenommen:** wird derzeit nicht aufgezeichnet; erhalten bleibt der Teil davor.

Gesprächsaufnahmen liegen neben den Nachrichten im selben Ordner (WAV, Begleitdatei mit Abschrift und dem Vermerk
`gespraech`), höchstens 15 Minuten je Gespräch. Sie erscheinen nicht als Nachricht und lösen keine Push aus. Auf der
Seite Sicherheit steht beim jeweiligen Klingeln „Gespräch aufgezeichnet“ mit Länge und „Anhören“ (am Wandpanel mit
PIN, siehe „Aufzeichnung und Datenschutz“).

### Aufzeichnung und Datenschutz

Einstellungen im Editor unter Türdienst → „Aufzeichnung und Datenschutz“ (nur mit Klingeldienst Ring Intercom).

**Rechtlicher Hinweis:** Das Aufzeichnen des nichtöffentlich gesprochenen Wortes ist in Deutschland ohne Wissen und
Einwilligung der Beteiligten strafbar (§ 201 StGB, Freiheitsstrafe bis zu drei Jahren oder Geldstrafe). Hinzu kommen
die Pflichten der DSGVO: Information über Verantwortlichen, Zweck und Speicherdauer, Aufbewahrung nur so lange wie
nötig, Auskunft und Löschung auf Anfrage. Die Gesprächsaufnahme ist deshalb ab Werk aus. Wer sie einschaltet, ist
selbst für eine wirksame Information und Einwilligung verantwortlich. Das gilt auch für Mitbewohner, deren Gespräche
am Panel mit aufgezeichnet werden. Die Angaben hier beziehen sich auf deutsches Recht; in Österreich, der Schweiz und
anderen Ländern gelten eigene Regeln. Sie sind keine Rechtsberatung. Im Zweifel ist rechtlicher Rat einzuholen.

PM Panel Studio unterstützt das mit folgenden Bausteinen:

- **Gesprochener Hinweis an der Tür** (ab Werk an): Vor jeder Aufzeichnung sagt der Türdienst an, dass das Gespräch
  aufgezeichnet wird, etwa „Bitte beachten Sie: Dieses Gespräch wird aufgezeichnet.“ (zehn Formulierungen im Wechsel).
  Das gilt für die Gesprächsaufnahme mit Warteansage (direkt nach der Warteansage), für die Annahme ohne Ansage und vor
  dem KI-Gespräch. Der Anrufbeantworter kündigt seine Aufnahme wie bisher mit Ansage und Signalton an. Je Klingeln
  fällt der Hinweis höchstens einmal. Wer den Haken abwählt, sieht eine ausdrückliche Warnung: Ohne gesprochenen
  Hinweis erfahren Besucher nur durch ein Schild von der Aufzeichnung, und eine Aufnahme ohne deren Wissen ist eine
  Straftat. Abgeschaltet wird erst, wenn Sie bestätigen, dass ein Warnschild hängt. Die Warnung bleibt sichtbar,
  solange der Hinweis aus ist.
- **Löschfristen:** Eine feste gesetzliche Frist gibt es nicht. Die DSGVO verlangt, Aufnahmen nur so lange zu
  speichern, wie es der Zweck erfordert. Die Datenschutzaufsicht nennt für Videoüberwachung in der Regel 72 Stunden;
  daran orientiert sich die Vorgabe.
  - „Gesprächsaufnahmen löschen nach“: 1 bis 90 Tage, Vorgabe 3 Tage.
  - „Nachrichten löschen nach“ (Anrufbeantworter und KI-Gespräch): 0 bis 365 Tage, Vorgabe 0 = ohne Frist. Dann bleiben
    wie bisher die neuesten 120 Aufnahmen.
  - Gelöscht werden die WAV-Datei, die Begleitdatei mit der Abschrift sowie Verweis und Abschrift im Klingelverlauf.
    Das Klingeln selbst bleibt mit Zeit und Ausgang stehen und trägt den Vermerk „Aufnahme nach Frist gelöscht“.
  - Die App prüft beim Start, stündlich und sofort, wenn Sie eine Frist im Editor verkürzen. Das Löschen lässt sich
    nicht rückgängig machen.
  - Gilt für die Ablage der App (Ordner der Nachrichten, lokal und auf dem Netzlaufwerk). Kopien, die Sie selbst
    anlegen, etwa in Sicherungen von Home Assistant, sind davon nicht erfasst.
- **Anhören am Wandpanel nur mit PIN** (ab Werk an): Gesprächsaufnahmen lassen sich am Wandpanel erst nach Eingabe der
  PIN anhören, die auch das Bearbeiten schützt (Editor → „Anzeige und Verhalten“, Abschnitt „Baukasten am Panel“).
  Die Freigabe gilt 5 Minuten. Ohne festgelegte PIN
  sind Gesprächsaufnahmen nur in der Verwaltung (Home Assistant, Administratoren) abspielbar. Nachrichten des
  Anrufbeantworters bleiben ohne PIN abspielbar. Falsche Eingaben zählen gemeinsam mit denen beim Bearbeiten; nach fünf
  Fehlversuchen ist die Eingabe 5 Minuten gesperrt.
- **Vorlage für das Türschild:** Im selben Abschnitt des Editors, mit Knopf „Text kopieren“ (die eingestellte Frist
  wird eingesetzt):

  ```text
  Hinweis: Gespräche an dieser Klingel werden aufgezeichnet.

  Verantwortlich: [Name, Anschrift]
  Zweck: Dokumentation von Besuchen und Zustellungen, Nachrichten an die Bewohner
  Speicherdauer: [3] Tage, danach automatische Löschung
  Kontakt für Auskunft und Löschung: [E-Mail oder Telefon]
  Weitere Informationen erhalten Sie auf Nachfrage bei den Bewohnern.
  ```

  Das Schild gehört gut sichtbar an Klingel und Tür, so dass es vor dem Klingeln lesbar ist.

**Wohin die Daten gehen:** Die Aufnahmen liegen unter `/media` und sind im Medienbrowser von Home Assistant für alle
Benutzer sichtbar. Die Abschrift übernimmt die Spracherkennung, das KI-Gespräch der Gesprächsagent, beide wie in Home
Assistant eingerichtet. Sind das Cloud-Dienste (etwa Home Assistant Cloud oder ein Sprachmodell eines Anbieters),
verlassen Aufnahme und Abschrift das Haus. Lokale Dienste (etwa Whisper und ein lokales Modell) halten sie im Haus.

### Klingelton

Zusammen mit dem Overlay „Haustür“ spielt das Panel ein zweitöniges „Ding-Dong“, das es selbst erzeugt (Web Audio,
keine Datei). Es unterscheidet sich vom dreistimmigen Hinweiston bei Meldungen.

- Der Ton erklingt einmal und nach etwa 4,5 Sekunden ein zweites Mal, solange das Overlay offen ist und kein Gespräch
  läuft. Klingelt es bei offenem Overlay erneut, klingelt auch das Panel erneut (mindestens 3 Sekunden Abstand). Der
  Server zählt dazu im Ereignis das Feld `klingel` hoch; Overlays für Person und Ereignis klingeln nicht.
- Er endet sofort, wenn das Overlay schließt oder ein Gespräch beginnt, damit das Mikrofon ihn nicht aufnimmt.
- Nach einem Neuladen oder einer neuen Verbindung (etwa nach einem Update der App) bleibt das Panel stumm, auch wenn das
  Overlay gerade offen ist.
- Der Ton ist immer voll: der Schalter „Alles stumm“, Haus-Modi und die Nachtabsenkung gelten für ihn nicht.
  Im Editor lassen sich „Lautstärke Klingelton“ (`klingel_lautstaerke`, 5–100 %, Standard 100) und der Schalter
  „Klingelton beim Haustür-Overlay“ (`ton_klingel`) einstellen; die Lautstärke des Hinweistons gilt hier nicht.

### Lautstärke und Verstärkung aller Töne

Alle Töne des Panels laufen zentral über `static/audio.js` (`PS.audio`): Pegel je Art mit Verstärkung, eine weiche
Sättigung (macht laute Töne dichter und damit hörbar lauter), ein Begrenzer kurz unter 0 dBFS gegen Übersteuern,
dann die Lautsprecher. Sprache (Gegensprechen, Telefon) wird vor der Verstärkung ausgeglichen. Lauter als der volle
Ausschlag geht digital nicht; reicht das nicht, die Lautstärke des Systems am Wandpanel prüfen (siehe Kiosk). Die Lautsprecher des Panels sind
sehr leise; ein Audio-Element käme nicht über 100 %. Änderungen im Editor wirken sofort, auch bei laufendem Ton.

- „Verstärkung aller Töne“ (`ton_verstaerkung`, 100–800 %, Standard 300) wird mit dem Pegel von Hinweiston
  (`ton_lautstaerke`) und Klingelton (`klingel_lautstaerke`) malgenommen.
- „Lautstärke Gegensprechen“ (`intercom_lautstaerke`) und „Lautstärke Telefon“ (`telefon_lautstaerke`), je 100–800 %,
  Standard 400, verstärken den Ton der Haustür bzw. des Telefons und enthalten die Verstärkung bereits.
- Ohne `--autoplay-policy=no-user-gesture-required` (siehe Kiosk) spielt Chromium nach einem Neuladen erst nach der
  ersten Berührung des Panels Ton ab.

## Telefon

Das Panel kann als eigenes Telefon an der FRITZ!Box arbeiten: Kontakte, Wähltastatur, Anrufliste, Anrufe annehmen und
führen. Die App meldet sich als IP-Telefon an der FRITZ!Box an (SIP im LAN, G.711) und reicht den Gesprächston über
die bestehende Panel-Verbindung (WebSocket) an das Panel weiter, das den Anruf führt. ha-sip bleibt davon unberührt und kann weiter für
Alarm- und Notrufanrufe dienen.

### Einrichtung

1. FRITZ!Box → Telefonie → Telefoniegeräte → Neues Gerät einrichten → Telefon (mit und ohne Anrufbeantworter) →
   LAN/WLAN (IP-Telefon), Name z. B. „Wandpanel“. Benutzername und Kennwort notieren, ausgehende Rufnummer und die
   Rufnummern wählen, auf die das Panel reagieren soll.
2. App-Optionen: `telefon_server` (Adresse der FRITZ!Box, z. B. `192.168.178.1`), `telefon_benutzer`,
   `telefon_passwort`. Leerer Server schaltet das Telefon ab.
3. Für Kontakte und Anrufliste (optional): FRITZ!Box → System → FRITZ!Box-Benutzer → Benutzer mit dem Recht
   „Sprachnachrichten, Faxnachrichten, FRITZ!App Fon und Anrufliste“; in `fritz_benutzer` und `fritz_passwort`
   eintragen. TR-064 muss aktiv sein (Heimnetz → Netzwerk → Netzwerkeinstellungen → „Zugriff für Anwendungen zulassen“).
4. Die App nutzt die UDP-Ports 5062 (SIP) und 40000–40003 (Ton) des Home-Assistant-Hosts; sie sind in der App
   freigegeben. Ihre Adresse im LAN ermittelt die App aus der Antwort der FRITZ!Box. Gelingt das nicht (Anrufe
   klingeln nicht oder bleiben stumm), `telefon_externe_adresse` auf die LAN-Adresse des Home-Assistant-Hosts setzen.
5. Favoriten pflegt der Editor unter „Telefon-Favoriten“ (je Zeile „Name = Nummer“). Das Modul „Telefon“ erscheint im
   Dock, sobald das Telefon eingerichtet ist; seine Position bestimmt die Modulreihenfolge im Editor.

### Bedienung

- Seite „Telefon“ mit Favoriten, Kontakten (FRITZ!Box-Telefonbuch, Suche; beim Öffnen der Kontakte holt die App das
  Telefonbuch neu, höchstens alle 30 Sekunden, sonst alle 5 Minuten), Tastatur und Verlauf (Anrufliste der
  FRITZ!Box, verpasste Anrufe rot, Tipp ruft zurück).
- Eingehender Anruf: Die Anrufkarte erscheint mit Name aus dem Telefonbuch, ruhigem Klingelton („Marimba und Harfe“, C–E–G–E alle 3,5 s) und den Knöpfen Ablehnen,
  Minimieren und Annehmen. Solange es klingelt, laufen drei grüne Wellen vom Kartenrand nach außen (Halo, dazu ein
  weiches Glühen); sie enden mit dem Annehmen, Ablehnen oder Auflegen und entfallen bei abgeschalteten Animationen.
  Ein Anruf weckt das Panel und hält es wach, solange er läuft.
- Verpasste Anrufe: Ein eingehender Anruf, der am Panel nicht angenommen wird und mit dem Auflegen des Anrufers endet,
  gilt als verpasst. Nicht verpasst sind am Panel abgelehnte Anrufe und Anrufe, die an einem anderen Telefon
  angenommen wurden (die FRITZ!Box sendet dann ein CANCEL mit `Reason: SIP;cause=200`, Grund „Woanders angenommen“).
  Die App fasst verpasste Anrufe je Nummer zusammen (Name, Anzahl, erster und letzter Anruf) und speichert sie in
  `/data/telefon_verpasst.json`; sie überleben einen Neustart, Einträge früherer Tage (Ortszeit von Home Assistant)
  fallen weg. Der Feed zeigt je Nummer eine Karte „Verpasster Anruf“ (Relevanz 80, nach 2 Stunden 50; der Ring läuft über
  2 Stunden seit dem letzten Anruf leer) mit den Knöpfen *Zurückrufen* und *Erledigt*. Der Rückruf entfernt den Eintrag
  sofort beim Wählen, *Erledigt* sendet `telefon_verpasst_erledigt`. Abschaltbar im Editor („Verpasster Anruf“,
  Schlüssel `verpasst`); die Karte erscheint nur bei aktivem Telefon.
- Gespräch: Dauer, Stumm, Tastatur (Tastentöne), Minimieren, Auflegen. *Minimieren* legt den Anruf als grüne Zeile in
  die Live-Kapsel, auch auf der Startseite; ein Tipp darauf holt die Karte zurück.
- Klingelt die Haustür während eines Anrufs, hat das Overlay „Haustür“ Vorrang und die Anrufkarte wird minimiert.
  *Sprechen* an der Haustür schaltet das Mikrofon des Telefons so lange stumm.
- Trennt sich das Panel, das den Anruf führt (Neuladen, Netz weg), wird der Anruf beendet.
- Lautstärke: „Lautstärke Telefon“ (`telefon_lautstaerke`) im Editor.

### Ereignis für Automationen

Jeder Wechsel eines Anrufs erzeugt in Home Assistant das Ereignis `pm_panel_studio_anruf` mit `richtung`
(`ein`/`aus`), `nummer`, `name`, `zustand` (`klingelt`, `waehlt`, `verbunden`, `beendet`), `grund` (z. B. „Verpasst“, „Abgelehnt“, „Woanders angenommen“) und bei `beendet`
nach einem Gespräch `dauer_s`. Damit lassen sich z. B. Musik leiser stellen oder verpasste Anrufe melden.

## Ansagen und Sprachassistent

**Ansagen.** Das Skript „Panel-Ansage sprechen“ (`script.panel_ansage`) spricht einen Text über die Wandpanels:

```yaml
action: script.panel_ansage
data:
  text: "Die Waschmaschine ist fertig."
  titel: Waschmaschine   # optional, für die Einblendung
  # engine: tts.piper     # optional, Vorgabe: Stimme für Ansagen im Editor
  # stimme: de_DE-thorsten-medium
```

Die App erkennt den Aufruf (wie bei `script.panel_meldung`), lässt Home Assistant den Ton erzeugen
(`/api/tts_get_url`) und schickt ihn an alle verbundenen Panels. Wichtig: als Aktion `script.panel_ansage` aufrufen,
nicht über `script.turn_on`. Stummregeln („Alles stumm“, Nacht) prüft der Aufrufer. Lautstärke im Editor unter
„Lautstärke Ansagen und Assistent“.
Ansagen und der Meldeton zu Panel-Meldungen laufen nur auf den Wandpanels (Panel-Port). Die Vorschau und der Editor
in Home Assistant am PC bleiben still; nur Sicherheitsmeldungen sind dort weiterhin hörbar.

**Sprachassistent.** Der Mikrofon-Knopf neben der Glocke startet Assist mit der im Editor gewählten Pipeline
(leer = bevorzugte Pipeline). Für den Mikrofonzugriff braucht der Kiosk dieselben Chromium-Parameter wie das
Gegensprechen (siehe „Kiosk am Wandpanel“).

**Anrede.** Die Begrüßung auf der Startseite nennt den Vornamen. Eine eigene Anrede je Person (z. B. „Herr Muster“
oder „Sir“) legen Sie im Assistenten oder im Editor unter „Anzeige und Verhalten → Gestaltung“ fest, je Zeile
`person.kennung = Anrede`.

**Weckwort.** Mit „Weckwort“ im Editor (Vorgabe an, „Okay Nabu“; Installationen von vor 2026.12.1.b4 behalten „Hey Jarvis“) schicken die Wandpanels ihr Mikrofon dauerhaft an
die App (16 kHz, etwa 32 kB/s im Heimnetz). Die App startet die Pipeline mit der Stufe `wake_word`; openWakeWord in
Home Assistant erkennt das Wort. Vorher verlässt kein Ton Home Assistant, auch bei der Cloud-Pipeline nicht. Danach
folgen ein kurzer Doppelton, Spracherkennung und Antwort wie beim Knopf.

- In der gewählten Pipeline müssen „Weckwort-Engine“ (`wake_word.openwakeword`) und dasselbe Weckwort wie im Editor
  eingestellt sein; meldet die Engine ein anderes Wort, verwirft die App den Lauf.
- Ruhezeit in vollen Stunden, z. B. 23 bis 6 Uhr (Vorgabe: gleiche Zahl = keine Ruhezeit). Während eines Anrufs ruht das
  Lauschen. Die Vorschau im Editor hört nie dauerhaft mit.
- Ein kleiner Punkt am Mikrofon-Knopf zeigt, dass das Panel lauscht.

**Lautstärke.** Die Grundlautstärke kommt von der Systemlautstärke des Panels. Die Verstärkungen im Editor
(25–400 %, 100 % = unverändert) gleichen nur leise Quellen aus; über etwa 200 % beginnt es zu klirren.
