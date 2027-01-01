# Änderungen

## 2027.1.3.b1 – 2027-01-01

Korrektur zu den Orten für amtliche Warnungen aus Stable 2027.1.2: Gibt es eine Warnung in mehreren Teilen, findet das Panel jetzt den Teil, der für
Ihre Orte gilt.

### Behoben

- **Fehlende Warnung bei gleicher Überschrift:** Der Deutsche Wetterdienst gibt dieselbe Lage oft in mehreren Teilen heraus, etwa für Höhenlagen und
  für das übrige Gebiet. Home Assistant behält von Warnungen mit gleicher Überschrift und gleichem Ablauf nur die erste. Galt diese nicht für die
  gewählten Orte, blendete das Panel sie aus, und der eigene Teil fehlte ganz. Jetzt liest das Panel in der Übersicht des Landkreises nach und zeigt
  den zutreffenden Teil mit seinem Text. Ist die Übersicht nicht abrufbar, bleibt die Warnung sichtbar.

### Hinweise zum Update

- **Keine Schritte nötig.** Gewählte Orte bleiben erhalten. Ohne gewählte Orte ändert sich nichts.
- **Verbindung zum Warnportal:** Zusätzlich zur Kennung der Warnung überträgt die App den amtlichen Schlüssel des Landkreises an `warnung.bund.de`,
  wie es auch die Integration NINA tut. Die gewählten Orte überträgt sie weiterhin nicht.

## 2027.1.2 – 2027-01-01

Amtliche Warnungen lassen sich auf einzelne Gemeinden und Städte eingrenzen. Bisher erschien jede Warnung, die irgendeinen Teil des Landkreises
betraf, auch wenn der eigene Ort gar nicht dabei war.

### Neu

- **Orte für amtliche Warnungen:** Im Editor unter „Startseite und Leiste“, Abschnitt „Hinweise“, suchen und wählen Sie bis zu zehn Gemeinden
  oder Städte. Das Panel zeigt dann nur Warnungen, die mindestens einen davon betreffen. Das gilt für die Karten der Startseite, das
  Warnfenster, die Statuszeile und die Seite „Sicherheit“.
- **Zuordnung nach der amtlichen Fläche:** Ob ein Ort betroffen ist, liest das Panel aus der Karte, die das Warnportal des Bundes zu jeder Warnung
  veröffentlicht. Die Ortsliste im Text taugt dafür nicht, weil sie nach 20 Einträgen endet.
- **Im Zweifel sichtbar:** Warnungen für den ganzen Landkreis, etwa vor Hochwasser, bleiben stehen. Dasselbe gilt, wenn sich das Gebiet einer
  Warnung nicht sicher bestimmen lässt. Meldungen der Leitstellen erscheinen bis zehn Kilometer um die Mitte der Gemeinde, denn sie betreffen oft
  nur einen Ortsteil.

### Geändert

- **Schalter für die Umgebung:** „Schwere und extreme Warnungen für Nachbarkreise zeigen“ heißt jetzt „… für die Umgebung zeigen (Nachbarkreise,
  andere Orte)“. Sind Orte gewählt, gilt er auch für schwere und extreme Warnungen an anderen Stellen im Kreis. Sie tragen den Zusatz „außerhalb
  Ihrer Orte“, stehen nicht vorn und öffnen kein Fenster. Ihre bisherige Einstellung bleibt erhalten.

### Hinweise zum Update

- **Orte auswählen:** Ohne Auswahl ändert sich nichts, das Panel zeigt weiterhin alle Warnungen des eigenen Kreises.
- **Zahl der Warnungen in NINA prüfen:** Die Integration gibt je Region nur eine begrenzte Zahl weiter, ab Werk fünf. Sind alle Plätze mit
  Warnungen für andere Orte belegt, fehlt womöglich die eigene. Ein höherer Wert in den Optionen von NINA behebt das.
- **Verbindung zum Warnportal:** Sind Orte gewählt, ruft die App `warnung.bund.de` auf. Sie überträgt nur die Kennung der Warnung, nicht Ihre
  Auswahl.

### Bekannte Einschränkungen

- Die Auswahl setzt die Integration „NINA“ voraus. Wer nur die Sensoren des Deutschen Wetterdienstes nutzt, grenzt das Gebiet wie bisher über die
  dort eingetragene Region ein.
- Orte außerhalb der in NINA eingetragenen Regionen bringen keine zusätzlichen Warnungen.

## 2027.1.1 – 2027-01-01

Die Seite „Medien“ ist neu angeordnet, Rollläden zeigen ihre Öffnung in Prozent und fahren auf Wunsch nur so lange, wie Sie die Taste halten.
Kennwort und Einmalcode können die Haustür jetzt wirklich öffnen, wenn Sie das ausdrücklich einschalten. Ab Werk ist das aus, und kein Update
schaltet es ein. Diese Version fasst die Betas 2026.12.13.b1 bis 2027.1.1.b3 zusammen.

### Neu

**Seite „Medien“**

- **Eine Karte je Wiedergabe:** Lautsprecher, die gemeinsam dasselbe spielen (Gruppe, Multiroom), teilen sich jetzt eine Karte. Bisher füllte
  jeder dieser Lautsprecher eine eigene Karte mit demselben Titel. Spielen zwei Räume dasselbe Lied getrennt voneinander, bleiben es zwei Karten.
- **Lautstärke je Lautsprecher:** Bei einer Gruppe wählen Sie auf der Karte, für welchen Lautsprecher der Regler gilt. Wiedergabe, Titelsprung und
  Ausschalten gelten für die ganze Gruppe.
- **Quelle als Auswahlfeld:** Hat ein Gerät mehrere Quellen, stehen sie in einer Liste auf der Karte statt als lange Reihe von Knöpfen.

**Rollläden**

- **Fahren durch Halten:** Halten Sie „Öffnen“ oder „Schließen“ eines Rollladens, fährt er bis zum Loslassen und bleibt dort stehen. Kurzes
  Antippen fährt wie bisher ganz auf oder ganz zu. Das gilt ebenso für Raffstores, Vorhänge, Markisen und Dachfenster, auf der Seite
  „Rollläden“, in der Raumansicht, im Fenster eines Rollladens und auf der Baukasten-Karte.
- **Gesicherter Stopp:** Die App überwacht das Halten. Kommt das Loslassen nicht an, etwa weil die Verbindung abbricht, die Seite geschlossen
  wird oder das Panel hängt, hält sie den Rollladen spätestens nach etwa zwei Sekunden selbst an. Nimmt Home Assistant den Stopp nicht an,
  wiederholt sie ihn mehrmals und meldet einen Fehlschlag am Panel.

**Haustür**

- **Stellung „Scharf“ für Kennwort und Einmalcode:** Im Editor unter „Türdienst“, Abschnitt „Haustür öffnen“, stehen je Weg jetzt „Aus“,
  „Probelauf“ und „Scharf“ zur Wahl. Mit „Scharf“ betätigt die App den Türöffner, sobald alle Bedingungen erfüllt sind, zu jeder Uhrzeit. Jeder
  Weg lässt sich einzeln schalten, und der Editor verlangt für „Scharf“ eine zweite Bestätigung.
- **Bedingungen Kennwort:** Das Kennwort stimmt, das Telefon dieser Person ist zu Hause gemeldet, und die Wohnungstür war in den letzten 30 Minuten
  offen (einstellbar).
- **Bedingungen Einmalcode:** Der Code ist unverbraucht und wird zusammen mit dem Kennwort derselben Person genannt. Der Standort spielt keine Rolle.
- **Meldung nach dem Öffnen:** Eine Mitteilung nennt sofort Weg und Person, das Klingelbuch zeigt „Geöffnet nach Prüfung“.

### Geändert

- **Anordnung der Seite „Medien“:** Links steht „Läuft gerade“ mit bis zu vier gleich gestalteten Karten, rechts stehen Lautsprecher, Fernseher und
  Fernbedienungen. Bisher gab es links einen großen Player und rechts bis zu zwei weitere, für die man scrollen musste. Die Karten teilen sich den
  Platz, sodass die Seite ohne Scrollen auf das Wandpanel und in ein normales PC-Fenster passt. Laufen mehr als vier, nennt die Überschrift die
  Gesamtzahl, und alle Geräte stehen weiterhin rechts.
- **Medienkarten behalten ihren Platz:** Beim Anhalten oder Fortsetzen springen sie nicht um. Neues kommt nach gut einer Sekunde hinten dazu. Sind
  schon vier Karten belegt, weicht eine angehaltene Wiedergabe der laufenden. Die Gerätekacheln haben mehr Platz für den Namen.
- **Prozentzahl auf jeder Rollladenkarte:** Die Öffnung steht groß unter dem Namen, auch bei ganz offen (100 %) und geschlossen (0 %), und läuft
  während der Fahrt mit, soweit der Antrieb seine Position meldet. Bisher stand dort bei den Endlagen nur „Offen“ oder „Geschlossen“.
- **Türen und Fenster zählen nur noch echte Kontakte:** Der Melder „Fenster offen“, den PM Klima je Raum führt, steht nicht mehr zusätzlich als
  geschlossenes Fenster in den Listen und in der Zahl „Alle … Türen und Fenster zu“. Diese Zahl kann dadurch kleiner sein als bisher.
- **Ohne Kontakte keine Entwarnung mehr:** Kennt Home Assistant keinen Tür- oder Fensterkontakt, meldet die Seite „Sicherheit“ nicht länger
  „alles zu“, sondern „Keine Tür- und Fensterkontakte“.
- **Garagentore auf der Raumkarte:** Ein offenes Garagentor zählt auf der Raumkarte des Wandpanels jetzt mit, wie bisher schon am PC.
- **Kennwort nur noch mit der Wohnungstür:** Bisher genügte im Probelauf auch, dass das Telefon gerade eingetroffen war. Das entfällt. Der
  Probelauf entscheidet damit nach denselben Bedingungen wie „Scharf“.
- **Mehr Felder nur für Administratoren:** Empfänger der Mitteilungen, Gesprächsagent und Spracherkennung des Türdienstes sowie in der
  Einrichtung Türöffner, Personen und der Kontakt der Wohnungstür ändern nur noch Administratoren von Home Assistant. Sie bestimmen, wer die Tür
  öffnen kann und wer davon erfährt. Alle übrigen Einstellungen bleiben wie bisher.
- **Editor sendet die Türwege nur, wenn Sie sie ändern:** Ein lange geöffnetes zweites Fenster stellt damit keinen Weg unbemerkt um. Außerdem sagt
  der Editor jetzt, wenn für Mitteilungen des Türdienstes niemand eingetragen ist.

### Behoben

- **Dasselbe Fenster doppelt unter „Aufmerksamkeit“:** Hat ein Raum einen Fensterkontakt und regelt PM Klima dort die Heizung, standen beide
  Melder als zwei offene Fenster nebeneinander. Jetzt erscheint nur der Kontakt selbst. Dasselbe gilt für Gruppen, die Kontakte zusammenfassen.
  Bereinigt sind auch die Zahl „offen“ in der Statuszeile, die Karte „Alles in Ordnung“, die Raumkarten, die Raumansicht und die Seite „Sicherheit“.
- **„offen offen“:** Endet der Name eines Melders bereits auf „offen“, hängt die Anzeige das Wort nicht noch einmal an.
- **Symbole saßen links von der Mitte:** In runden Schaltflächen, die nur ein Symbol zeigen, stand das Symbol einige Pixel zu weit links. Betroffen
  waren die Zähler auf den Seiten Shisha und Haushalt und im Baukasten, der Baustein Timer sowie in der Ansicht am PC die Seiten Dateien,
  Automationen, Entitäten und Server. Größe, Farbe und Funktion bleiben gleich.
- **Leere Coverfläche:** Nennt ein Player als Cover eine Internetadresse des Musikdienstes, zeigt das Panel jetzt das Bild, das Home Assistant
  dafür bereithält. Bisher blieb die Fläche leer. Das gilt auch für Raumansicht, Gerätefenster und PC-Startseite.
- **Lange Kennungen hinter Quellen:** Gekoppelte Geräte erscheinen mit kurzer statt mit 36-stelliger Kennung, zum Beispiel „Telefon (f965)“.
- **Ergebnis im Klingelbuch:** Das Ergebnis der Prüfung von Kennwort oder Code bleibt im Eintrag stehen, auch wenn Sie das Gespräch gleichzeitig am
  Panel übernehmen.
- **Zeitumstellung:** Die Frist der Wohnungstür zählt verstrichene Minuten und hängt nicht mehr an der Uhrzeit.

### Hinweise zum Update

- **Keine Schritte nötig.** In Home Assistant und PM Klima ist nichts zu ändern.
- **Haustür:** Wer „Aus“ oder „Probelauf“ gewählt hat, behält es. Vor „Scharf“ empfiehlt es sich, den Probelauf einige Male an der eigenen
  Klingel zu nutzen und die Meldungen zu lesen. Nötig sind ein zugeordneter Türöffner, ein Gesprächsagent ohne Gerätezugriff und für das
  Kennwort der Kontakt der Wohnungstür. Pakete öffnen weiterhin nie selbsttätig.
- **Eigene Anordnung der Seite „Medien“:** Sie bleibt erhalten. Einzeln platzierte Player-Karten gibt es dort nicht mehr, den Platz der ersten
  übernimmt der Kasten „Läuft gerade“. Er lässt sich wie jeder andere verschieben.
- **Tore bleiben unverändert:** Sie fahren weiterhin erst nach zwei Sekunden Halten zum Öffnen und einer zum Schließen, dann aber ganz. Auch „Alle“
  und die Tasten eines Raums fahren Rollläden unverändert ganz auf oder zu.
- **Verschiedene Fenster bleiben getrennt:** Ein zusammenfassender Melder entfällt nur, wenn alle offenen Kontakte, die er selbst nennt, bereits
  angezeigt werden. Ein einzelner Kontakt wird nie entfernt. Ist ein Kontakt in Home Assistant ausgeblendet, bleibt der zusammenfassende Melder
  sichtbar, damit ein offenes Fenster nicht unbemerkt bleibt.

### Bekannte Einschränkungen

- **Haustür:** Wer das Kennwort an der Klingel mithört, kennt es. Allein öffnet es nur, solange auch die übrigen Bedingungen erfüllt sind. Ob die
  Tür nach dem Betätigen tatsächlich aufging, kann die App nicht feststellen. Die Einschränkungen zu Spracherkennung, Aufnahmen und Neustart aus
  2026.12.14 gelten weiter.
- **Rollläden:** Kennt ein Antrieb keinen Stopp, wohl aber eine Position, fährt er beim Halten in Schritten von 5 %. Kennt er beides nicht, wirkt
  Halten wie Antippen. Antriebe ohne Positionsmeldung zeigen keine Prozentzahl. Fällt Home Assistant oder die App selbst während des Haltens aus,
  kann niemand den Stopp senden; der Rollladen fährt dann bis zum Anschlag.
- **Fenster:** Erkennt PM Klima ein Lüften ohne Fensterkontakt oder wird „Lüften“ von Hand gestartet, erscheint weiterhin „Fenster offen“ für diesen
  Raum. Zusammenfassungen anderer Integrationen, die ihre Kontakte nicht nennen, stehen weiterhin zusätzlich da. Sie lassen sich in Home
  Assistant ausblenden.
- **Medien:** Ob Lautsprecher zusammengehören, erkennt das Panel an Titel, Gruppe und Abspielposition. Meldet ein Player nichts davon, bekommt er
  eine eigene Karte. Auf sehr niedrigen Panels (unter 620 Pixel Höhe) scrollen die Spalten weiterhin.

## 2026.12.14 – 2026-12-31

Mehr Sicherheit und neue Prüfungen beim Öffnen der Haustür. **Diese Version öffnet die Haustür nie von selbst.** Kennwort und Einmalcode laufen
ausschließlich im Probelauf: Die App prüft und meldet, was sie getan hätte. Alle neuen Prüfungen sind ab Werk ausgeschaltet. Eine Änderung wirkt
dagegen sofort bei allen, siehe „Hinweise zum Update“: Der Knopf „Haustür öffnen“ in der Mitteilung verlangt jetzt ein entsperrtes Telefon.

Die Nummer 2026.12.13 ist übersprungen; sie gehört zu einer Beta mit anderem Inhalt.

### Neu

Alles Folgende steht im Editor unter „Türdienst“, Abschnitt „Haustür öffnen“. Es setzt den Klingeldienst Ring Intercom, das KI-Gespräch und einen
Gesprächsagenten ohne Gerätezugriff voraus. Der Hauptschalter und jeder Weg lassen sich einzeln ein- und ausschalten.

- **Pakete in der Mitteilung:** Meldet sich ein Paketdienst an der Klingel, gleicht die App ihn mit den heutigen Sendungen ab. In der Mitteilung
  steht dann zum Beispiel „Heute ist eine Sendung von DHL in Zustellung.“ oder ein Hinweis, dass keine passende gemeldet ist. Den Knopf
  „Haustür öffnen“ drücken weiterhin Sie. Nötig ist der Paket-Sensor aus der Einrichtung.
- **Probelauf für Pakete:** Auf Wunsch vermerkt die App zusätzlich, ob sie bei dieser Zustellung geöffnet hätte und woran es sonst lag. Dafür
  müssen Paketdienst und die letzten vier Zeichen der Sendungsnummer stimmen, die Sendung heute in Zustellung sein und die Uhrzeit passen
  (8 bis 20 Uhr, innerhalb des Zustellfensters mit einer Stunde Spielraum). Der Editor zählt mit.
- **Kennwort im Probelauf:** Jede zugeordnete Person kann ein Kennwort aus mindestens drei Wörtern erhalten. Wer an der Klingel „Kennwort“ und
  danach das Kennwort sagt, löst die Prüfung aus. Sie gilt als bestanden, wenn das Telefon dieser Person zu Hause gemeldet ist und die
  Wohnungstür in den letzten 30 Minuten offen war (einstellbar) oder das Telefon gerade eingetroffen ist. Gedacht für ein Telefon, das in der
  Wohnung liegen blieb.
- **Einmalcode im Probelauf:** Je Person erzeugt der Editor eine Karte mit zehn sechsstelligen Codes zum Ausdrucken. Ein Code gilt einmal und nur
  zusammen mit dem Kennwort, dafür auch bei leerem Akku. Eine neue Karte macht die alte ungültig.
- **Vertraulich:** Kennwort und Code erreichen weder die KI noch Mitteilung, Anzeige am Panel, Aufnahme, Klingelbuch oder Protokoll. Gespeichert
  sind nur Prüfwerte. An der Tür klingt die Antwort immer gleich, ob die Angabe stimmte oder nicht.
- **Sperre:** Nach drei Fehlversuchen sind Kennwort und Code 30 Minuten gesperrt, nach sechs binnen 24 Stunden bis zur Freigabe im Editor.
- **Klingelbuch:** Der Verlauf auf der Seite „Sicherheit“ zeigt das Ergebnis der Prüfung und, solange die Prüfungen eingeschaltet sind, ob der
  Öffner über die Mitteilung betätigt wurde. Ob die Tür tatsächlich aufging, kann die App nicht feststellen.

### Geändert

- **Knopf „Haustür öffnen“ nur am entsperrten Telefon:** Bisher ließ sich der Knopf in der Mitteilung auch am gesperrten Telefon benutzen. Wer es
  in die Hand bekam, konnte in den Sekunden nach dem Klingeln die Haustür öffnen. Jetzt fragt das Telefon zuerst nach Face ID, Fingerabdruck
  oder Gerätecode. Danach öffnet derselbe Druck wie bisher.
- **Gesprächsagent wird vorher geprüft:** Sind Prüfungen eingeschaltet und darf der Agent Geräte steuern, führt er kein Gespräch; der
  Anrufbeantworter übernimmt, und eine Mitteilung nennt den Grund. Ohne eingeschaltete Prüfungen bleibt es beim bisherigen Verhalten.
- **Schalter nur für Administratoren:** Die Schalter im Abschnitt „Haustür öffnen“ ändern nur Benutzer mit Administratorrechten in Home
  Assistant. Alle übrigen Einstellungen bleiben zugänglich wie bisher.

### Hinweise zum Update

- **Am Knopf in der Mitteilung ist nichts einzurichten.** Die Abfrage übernimmt das Telefon selbst: iPhone, und Android ab Version 12. Ältere
  Android-Geräte kennen sie nicht, dort ändert sich nichts. Möchten Sie das frühere Verhalten, schalten Sie im Editor unter „Türdienst“,
  Abschnitt „Haustür öffnen“, den Haken „Knopf ‚Haustür öffnen‘ in der Mitteilung erst nach dem Entsperren des Telefons“ aus.
- Öffnen am Wandpanel, über die Klingel-App, mit Schlüssel oder über eigene Automationen bleibt unverändert.
- Für das Kennwort gibt es unter Einrichtung → Haustür und Klingel → Weitere Zuordnungen die neue Rolle „Kontakt der Wohnungstür“. Ohne sie gilt
  das Kennwort nur in den ersten zehn Minuten nach dem Heimkommen.
- Ohne eingeschaltete Prüfungen verlaufen Klingeln, Gespräch, Mitteilungen und Aufnahmen wie in 2026.12.12, abgesehen vom Entsperren.

### Bekannte Einschränkungen

- Die neuen Prüfungen und das Entsperren sind mit nachgebauter Klingel getestet, noch nicht an einer echten Tür und nicht mit einer Smartwatch.
- Die Spracherkennung hört Kennwort und Code. Ist sie ein Cloud-Dienst, verlassen beide das Haus.
- Ein Kennwort ohne das Wort „Kennwort“ davor erkennt die App nicht; es gilt dann als gewöhnliches Gespräch und steht in Mitteilung und Aufnahme.
- Fallen auf dem Anrufbeantworter oder im Gespräch mit einem Bewohner „Kennwort“, „Passwort“ oder ein Code, während Kennwort oder Einmalcode
  eingeschaltet sind, verwirft die App die Aufnahme. Beim Anrufbeantworter steht das in der Mitteilung.
- Mit eingeschaltetem Kennwort oder Einmalcode zeigt der Anrufbeantworter seine Abschrift erst nach der Nachricht, nicht mehr laufend. Fällt im
  KI-Gespräch die Spracherkennung aus, meldet die App den Besuch mit Knopf, behält aber keine Aufnahme. Fällt sie beim Anrufbeantworter oder
  bei einem Gespräch mit einem Bewohner aus, bleibt die Aufnahme ungeprüft erhalten.
- Nach einem Neustart der App ist vergessen, wann die Wohnungstür offen war. Bis zum nächsten Öffnen gilt das Kennwort dann nicht.

## 2026.12.12 – 2026-12-31

Zusammenfassung der Betas 2026.12.12.b1 bis b5. Rollläden, Raffstores, Vorhänge, Markisen und Tore lassen sich vollständig am Wandpanel bedienen.
Die Seite „Klima“ ist aufgeräumt und im Editor anpassbar, die Seite „Wartung“ meldet nur noch wirklich leere Batterien und übergeht keine Updates
mehr. Im Bearbeiten-Modus am Panel öffnen sich wieder alle Seiten und Räume.

### Neu

**Rollläden, Vorhänge, Markisen und Tore**

- **Seite „Rollläden“:** Sie zeigt alle Rollläden nach Räumen geordnet und links, wie viele im ganzen Haus geschlossen sind. Die Seite erscheint
  von selbst in der Leiste, sobald Home Assistant einen Rollladen kennt. Ohne Rollläden ändert sich nichts.
- **Bedienung im Raum:** Die Raumansicht hat einen eigenen Kasten mit allen Rollläden des Raums. Ab zwei Stück fahren sie dort auch gemeinsam.
- **Fensterbild statt Kachel:** Jede Karte zeigt, wie weit der Rollladen geschlossen ist, und hat Tasten für Öffnen, Stopp und Schließen.
  Meldet der Antrieb eine Position, ziehen Sie den Behang mit dem Finger auf die gewünschte Höhe. Eine gestrichelte Linie zeigt das Ziel, bis
  es erreicht ist. Vorhänge schließen im Bild von den Seiten, Markisen fahren nach unten aus.
- **Lamellen:** Raffstores mit verstellbaren Lamellen haben einen Regler dafür, einfachere Antriebe zwei Tasten.
- **Alle zusammen:** „Alle öffnen“ und „Alle schließen“ für das ganze Haus lösen erst nach gut einer Sekunde Halten aus, damit ein Versehen
  nicht das ganze Haus verdunkelt. „Stopp“ wirkt sofort. Nicht erreichbare Rollläden werden ausgelassen.
- **Karte „Rollladen“ im Baukasten:** Ein einzelner Rollladen lässt sich auf jede selbst gestaltete Seite legen.
- **Ausnahmen im Editor:** Unter „Inhalte“, Abschnitt „Rollläden und Tore“, legen Sie fest, was nur einzeln fährt (etwa die Terrassentür), was
  wie ein Tor behandelt wird und was nicht erscheinen soll.

**Seite „Klima“**

- **Zusatzknöpfe:** Im Editor unter „Inhalte“, Abschnitt „Seite Klima: Knöpfe“, wählen Sie bis zu zwölf eigene Knöpfe, zum Beispiel den
  Schalter „Ofen“ von PM Klima, „Lüften“ für einen Raum, eine Szene oder ein Skript. Sie stehen in einem eigenen Kasten. Ohne Auswahl
  erscheint er nicht.
- **Lüften je Raum einstellen:** An derselben Stelle blenden Sie die Taste „Lüften 15 min“ für jedes Thermostat von PM Klima ein oder aus.
- **Modi selbst wählen:** Der neue Kasten „Modi“ fasst Heizperiode und die Schalter von PM Klima zusammen. Wer nur bestimmte sehen möchte,
  wählt sie aus.

**Seite „Wartung“**

- **Zählung selbst festlegen:** Im Editor unter „Inhalte“, Abschnitt „Batterien und Verbrauchsmaterial“, gibt es zwei neue Haken. Der eine zählt
  auch niedrige Batterien als „zu tauschen“ (ab Werk aus). Der andere bestimmt, ob verfügbare Updates in der Zahl am Symbol „Wartung“ stecken
  (ab Werk an, wie bisher).

### Geändert

- **Tore nur durch Halten:** Garagen- und Hoftore fuhren bisher schon beim Antippen ihrer Kachel. Jetzt öffnet das Antippen ein Fenster, und das
  Tor fährt erst nach Halten: zwei Sekunden zum Öffnen, eine zum Schließen. Markisen, Tore und Dachfenster fahren nie mit „Alle“.
- **Rollläden nicht mehr unter „Geräte“:** In der Raumansicht stehen sie nur noch im eigenen Kasten. Das Fenster eines Rollladens zeigt dieselbe
  Karte in groß statt der bisherigen drei Tasten mit Schiebereglern.
- **Kein „Lüften“ bei Fensterkontakt:** In Räumen mit Fensterkontakt pausiert PM Klima die Heizung beim Öffnen von selbst. Die Taste am
  Thermostat entfällt dort ab Werk, auch in der Raumansicht und im Popup. In Räumen ohne Kontakt bleibt sie. Läuft das Lüften bereits, ist
  „Lüften beenden“ überall sichtbar.
- **Lüften nur noch am Thermostat:** Die zusätzliche Liste „… lüften“ in der linken Spalte der Seite „Klima“ war doppelt und ist entfallen.
- **Lesbare Namen auf der Seite „Klima“:** Schalter stehen untereinander statt in zwei schmalen Spalten, lange Namen brechen um. Vorsätze wie
  „PM Klima“ und das Wort „Heizung“ im Namen des Thermostats entfallen, wo sie nichts sagen: „Küche“ statt „Küche Heizung“. Die Empfehlung von
  PM Klima steht jetzt direkt unter den Temperaturen.
- **Batterien „zu tauschen“ erst ab Rot:** Bisher zählten niedrige Batterien (gelb, ab Werk unter 35 %) bereits mit. Jetzt zählen nur kritische
  (rot, ab Werk unter 20 %). Niedrige bleiben mit Name und Ladestand sichtbar; in der Einzelansicht („Protokoll, Batterien und Automationen“,
  Reiter „Batterien“) stehen sie in einer eigenen Gruppe „Niedrig“. Ist keine Batterie kritisch, steht dort zum Beispiel „1 niedrig“.
- **„gerade eben“ statt „seit 0 min“:** In der ersten Minute stand auf Karten wie „Fertig“, „Offen“ oder eigenen Hinweisen „seit 0 min“. Das
  wirkte wie ein abgelaufener Timer. Jetzt steht dort „gerade eben“, ab der ersten Minute wie bisher „seit 1 min“.

### Behoben

- **Räume und Seiten im Bearbeiten-Modus öffnen:** Wer die Startseite am Wandpanel nach Eingabe der PIN bearbeitete, konnte über die Leiste
  unten weder „Räume“ noch eine andere Seite aufrufen. Damit ließen sich diese Seiten nur am PC bearbeiten. Jetzt reagiert die Leiste auch beim
  Bearbeiten. Übrige Inhalte der Startseite bleiben dabei stumm, damit beim Verschieben nichts versehentlich geschaltet wird.
- **Hinweise verdecken keine Schaltflächen mehr:** Kurze Hinweise am unteren Rand, etwa „Bearbeiten aktiv“, fingen Tipper auf die Leiste
  darunter ab, solange sie sichtbar waren. Tipper gehen nun durch den Hinweis hindurch.
- **Doppelte Karten bei eigenen Hinweisen:** Sendet eine Automation einen Hinweis direkt an PM Panel Studio und füllt zugleich den zusätzlichen
  Hinweis-Sensor (etwa für kleinere Wandpanels), erschien derselbe Vorgang zweimal. Jetzt bleibt nur die ausführliche Karte. Als derselbe
  Vorgang gilt ein Hinweis nur, wenn der Text übereinstimmt und sich die Titel lediglich in der Länge unterscheiden.
- **Updates wurden übergangen:** Home Assistant führt die meisten Updates, etwa von Apps und Geräten, als Einstellung des Geräts. Das Panel
  blendete sie deshalb aus und schrieb „alles aktuell“, obwohl ein Update bereitstand. Jetzt erscheinen sie auf der Seite „Wartung“, in der
  Admin-Übersicht und in der Zahl am Symbol. In Home Assistant ausgeblendete oder übersprungene Updates bleiben außen vor.
- **Zahl am Symbol „Wartung“:** Sie sagt jetzt dasselbe wie die Seite. Telefone, Tablets und Uhren mit leerem Akku zählen nicht mehr mit, Geräte,
  die nur „Batterie schwach“ melden, zählen mit, und ein Gerät mit mehreren Batteriewerten zählt nur einmal. Die Zahl folgt jeder Änderung
  eines Ladestands sofort.
- **Seite „Klima“ auf niedrigen Panels:** Auf Bildschirmen mit höchstens 700 Pixeln Höhe endete der Kasten „Heizung“ mitten auf der Seite. Er
  reicht nun bis zum unteren Rand.

### Hinweise zum Update

- **Keine Schritte nötig.** Einstellungen, Anordnungen und Automationen bleiben erhalten.
- **Terrassentür bedenken:** Das Panel prüft nicht, ob eine Tür offen steht. Tragen Sie den Rollladen dort unter „Nur einzeln fahren“ ein, damit
  „Alle schließen“ niemanden aussperrt.
- **Rollläden zuordnen und ausblenden:** Der Raum folgt dem Bereich in Home Assistant. Wer die Seite nicht möchte, schaltet sie im Editor in der
  Modulliste ab. Auf selbst gestalteten Raumseiten steht der neue Kasten am Ende und lässt sich im Baukasten verschieben.
- **Lüften in Räumen mit Fensterkontakt:** Wer die Taste dort weiter nutzen möchte, stellt den Raum im Editor auf „einblenden“.
- **Schalter „Ofen“:** PM Klima legt ihn erst an, wenn dort ein Raum die Rolle „Ofen steht in diesem Raum“ hat. Danach lässt er sich als
  Zusatzknopf wählen; ohne Auswahl steht er unter „Modi“.
- **Es können mehr Updates erscheinen als bisher.** Sie standen auch vorher bereit, das Panel zeigte sie nur nicht. Wer sie nicht am Symbol
  „Wartung“ sehen möchte, entfernt den Haken unter „Inhalte“.

### Bekannte Einschränkungen

- **Öffnung in Prozent:** Die Karte eines Rollladens nennt den Prozentwert nur in Zwischenstellungen und während der Fahrt. Ganz offen oder ganz
  geschlossen steht dort nur das Wort. Eine durchgehende Prozentanzeige ist für die nächste Version vorgesehen.
- **Fahren durch Halten:** Die Pfeiltasten eines Rollladens starten die Fahrt mit einem Tipp, angehalten wird mit „Stopp“. Fahren, solange die
  Taste gehalten wird, ist ebenfalls für die nächste Version vorgesehen.
- Antriebe ohne Positionsmeldung kennen nur offen und geschlossen; Zwischenstellungen zeigt und stellt das Panel bei ihnen nicht.
- Fehlt einem Tor die Geräteklasse in Home Assistant und enthält sein Name weder „Garage“ noch „Tor“, hält das Panel es für einen Rollladen.
  Tragen Sie es dann unter „Als Tor behandeln“ ein.
- Ist in PM Klima die Lüftungserkennung an, lässt sich ein Fensterkontakt nur erkennen, wenn sein Sensor demselben Bereich zugeordnet ist. Sonst
  bleibt die Taste „Lüften“ sichtbar und lässt sich im Editor ausblenden.

## 2026.12.11 – 2026-12-31

Zusammenfassung der Beta 2026.12.11.b1. Alle Felder für Codes und PINs haben jetzt dieselbe Gestalt im Design von PM Networks: eine Codetafel am Wandpanel und ein passendes Feld zum
Festlegen der PIN im Editor. Dazu stimmen die Verweise auf die Stelle, an der die PIN festgelegt wird.

### Geändert

- **Eine Codetafel für alles:** Alarmanlage scharf und unscharf schalten, Code bei Eingangsverzögerung und Alarm, PIN zum Bearbeiten am Panel
  und PIN für Gesprächsaufnahmen öffnen dieselbe Tafel. Bisher sah das PIN-Fenster anders aus als die Tafel der Alarmanlage. Neu sind runde,
  weich erhabene Tasten, ein Symbol in einer eingelassenen Kerbe und ein Bogen, der darum kreist. Bei richtiger Eingabe schließt sich der
  Bogen zum Kreis und ein Haken erscheint, bei falscher schütteln sich die Punkte und der Grund steht darunter.
- **Farbthema und Ansicht:** Die Tafel folgt allen fünf Farbthemen, hell und dunkel. Bei abgeschalteten Animationen steht sie still.
- **Passt auf jedes Panel:** Die Tafel richtet ihre Größe nach der Höhe des Bildschirms. Auf sehr niedrigen Panels stehen die Tasten rechts
  neben den Punkten, damit sie groß genug bleiben.
- **Bestätigen-Taste auch bei der Alarmanlage:** Codes mit weniger als sechs Ziffern lassen sich am Panel jetzt mit dem Haken bestätigen. Nach
  der sechsten Ziffer prüft die Tafel wie bisher von selbst.
- **Zifferntasten der Tastatur bei der PIN:** Ist am Panel eine Tastatur angeschlossen, nimmt auch die PIN-Eingabe Ziffern, Enter und Escape an.
- **PIN festlegen:** Im Editor und im Einrichtungsassistenten zeigt das Feld acht Punkte. Vier sind Pflicht, die vier gestrichelten freiwillig.

### Behoben

- **Verweis auf die PIN:** Beim Schalter für Gesprächsaufnahmen, in der Meldung „Keine PIN festgelegt“ am Panel und in der Anleitung stand ein
  Reiter „Bedienung“, den es nicht gibt. Richtig ist „Anzeige und Verhalten“, Abschnitt „Baukasten am Panel“.

### Hinweise zum Update

- **Keine Schritte nötig.** Eine festgelegte PIN und der Code der Alarmanlage bleiben gültig. Die Sperre nach fünf falschen PIN-Eingaben ist
  unverändert.

### Bekannte Einschränkungen

- **Bearbeiten am Wandpanel:** Von der Startseite aus lassen sich im Bearbeiten-Modus Räume und andere Seiten nicht über die untere Leiste
  öffnen. Das war schon in früheren Versionen so und wird in einer der nächsten Versionen behoben. Bis dahin bearbeiten Administratoren diese
  Seiten am PC über „Bearbeiten“ auf der jeweiligen Seite.
- Codes der Alarmanlage mit mehr als sechs Ziffern lassen sich am Panel weiterhin nicht eingeben.
- Das Tastenfeld zum Wählen einer Telefonnummer und für Tastentöne im Gespräch ist kein Codefeld und bleibt, wie es ist.

## 2026.12.10 – 2026-12-31

Zusammenfassung der Betas 2026.12.10.b1 und b2. Was bisher fest vorgegeben war, stellen Sie jetzt selbst ein: Der Editor hat einen neuen Reiter
„Inhalte“ für Geräte, Timer, Schwellen, Uhrzeiten, Mengen und Texte, und die Geräteliste der Seite „Netzwerk“ ist frei pflegbar. Jeder Wert
beginnt mit der bisherigen Vorgabe: Nach dem Update sieht das Panel aus wie zuvor.

### Neu

**Reiter „Inhalte“ im Editor**

- **Weitere Haushaltsgeräte:** Trockner, Backofen, Ladestation oder andere Geräte lassen sich frei anlegen, bis zu zwölf. Nötig ist nur eine
  Entität mit dem Zustand; Restzeit, Fortschritt, Programmphase und ein Knopf „Erledigt“ sind freiwillig. Solange ein Gerät läuft, hat es eine
  Karte im Karussell, danach erscheint „Fertig“. Auf der Seite Haushaltsgeräte steht es dauerhaft. Dazu kommen bis zu vier weitere Roboter.
- **Waschmaschine und Geschirrspüler anpassen:** Name, Symbol und Farbe sind wählbar. Meldet Ihr Gerät ungewöhnliche Zustände, ordnen Sie sie
  „läuft“, „pausiert“, „fertig“ oder „Fehler“ zu.
- **Eigene Timer:** Bis zu acht Timer aus Home Assistant bekommen eine Karte mit ablaufendem Ring, eigenem Namen, Symbol und Farbe.
- **Reihenfolge der Karten:** Jede Karte rückt auf Wunsch eine Stufe nach vorn oder hinten. Alarmanlage, Haustür, amtliche Warnungen,
  Eilmeldungen und Panel-Meldungen bleiben immer vorn.
- **Karten „Ofen“ und „Sport“ abwählbar:** Beide stehen jetzt wie alle anderen in der Kartenauswahl.
- **Müllabfuhr:** Abfuhrkalender, Abholzeit, ausgeblendete Abfuhren und die Uhrzeiten, zu denen die Karte erscheint und nach vorn rückt.
- **Begrüßung und Uhrzeiten:** Zeitfenster für Begrüßung, Vorschau „Morgen“ und Stundenplan sowie der Vorlauf für Termine. Eigene Begrüßungen
  ergänzen oder ersetzen die mitgelieferten.
- **Wetter und Klima:** Ab welcher Regenwahrscheinlichkeit ein Wetterwechsel gilt, wie früh er angekündigt wird, wo der CO₂-Balken endet und
  welche Boost-Dauern zur Wahl stehen.
- **Batterien und Verbrauchsmaterial:** Grenzen für „kritisch“ und „niedrig“, Geräte ohne Prüfung und die Lebensdauer von Filter, Bürsten,
  Sensoren und Wischtuch.
- **Türansagen:** Begrüßung, Eröffnung, Rückfrage und Verabschiedung des Türdienstes und des KI-Pförtners lassen sich durch eigene Sätze
  ersetzen. Der Hinweis auf eine Aufzeichnung bleibt unverändert.
- **Auswahl statt Erkennung am Namen:** Fernseher, Aufgabenlisten, Licht-Automationen, ausgeblendete Kalender und Räume, die nur dem Namen
  nach im Freien liegen.
- **Mengen:** Wie viele Zeilen, Musikkarten, Schnellzugriffe, Lautsprecher und Fernseher höchstens erscheinen.
- **Ping-Ziele:** Die drei Gegenstellen der Seite „Netzwerk“ sind austauschbar, bis zu sechs sind möglich.

**Geräteliste der Seite „Netzwerk“**

- **Eigene Geräte auf der Seite „Netzwerk“:** Unter Editor → „Einrichtung“ → „Netzwerk“ legen Sie Geräte mit Name, Art, Zustand und bis zu
  sechs Werten an. Als Zustand genügt eine Entität aus Home Assistant, etwa ein Erreichbarkeits-Sensor oder der Status eines Servers. Die
  Geräte erscheinen am Wandpanel und am PC in der Liste „Geräte“ und zählen bei „online“ und „offline“ mit. Ein neues Gerät braucht damit
  kein Update der App mehr.
- **Werte mit Bedeutung:** Je Wert wählen Sie CPU, RAM, Temperatur, Speicher, Laufzeit oder eine eigene Bezeichnung. CPU, RAM, Temperatur und
  Laufzeit stehen am PC in ihrer Spalte, alles Übrige unter dem Namen. Ab 90 % Belegung meldet ein Speicher „fast voll“.
- **Vorschläge für Server und NAS:** Meldet ein Gerät in Home Assistant CPU- und Arbeitsspeicherlast (zum Beispiel über Proxmox VE), bietet der
  Editor es mit einem Klick an. Von selbst übernommen wird nichts.
- **Erkannte Geräte ausblenden:** Gateway, Switches und Access Points lassen sich einzeln ausblenden, ebenso ihre Werte für CPU, RAM und
  Temperatur. Ausgeblendete Geräte zählen nicht mit; ihre Ports bleiben sichtbar.

### Geändert

- **Überschrift der Kamera-Aufnahmen:** Der Titel auf der Seite „Sicherheit“ ist einstellbar. Ist das Feld leer, steht dort der Name der
  gewählten Kamera.
- **Seite „Haushaltsgeräte“ mit vielen Geräten:** Ab drei Geräten scrollt die Spalte am Wandpanel, statt die unterste Karte zu stauchen.
- **Seite „Netzwerk“ am PC:** Die Tabelle „UniFi-Geräte“ heißt jetzt „Geräte“, weil sie auch eigene Geräte zeigen kann.

### Behoben

- **Seite „Netzwerk“ im Baukasten:** Nach einer Anpassung der Seite im Baukasten blieben ihre Karten am Wandpanel leer. Sie zeigen jetzt auch in
  einem eigenen Aufbau ihre Werte und aktualisieren sich.

### Hinweise zum Update

- **Keine Schritte nötig.** Alle Einstellungen stehen auf den bisherigen Werten. Änderungen im Editor gelten nach dem Speichern sofort.
- Jede Gruppe im Reiter „Inhalte“ lässt sich einzeln auf die Vorgaben zurücksetzen.
- Die Einstellungen für erkannte Netzwerkgeräte hängen am Namen. Nach dem Umbenennen eines Geräts bitte neu setzen.

### Bekannte Einschränkungen

- Haltezeiten für Türen und Schlösser sowie der Hinweis auf eine Aufzeichnung sind aus Sicherheits- und Rechtsgründen nicht einstellbar.
- Die Geräteliste der Seite „Netzwerk“ zeigt Geräte nur an, sie schaltet nichts.

## 2026.12.9 – 2026-12-30

Zusammenfassung der Betas 2026.12.9.b1 bis b10. Amtliche Warnungen vor Unwetter, Hochwasser und anderen Gefahren erscheinen als Karten mit
animierten Symbolen, getrennt von den Meldern im Haus. Der KI-Pförtner kann Besucher auf Wunsch sofort empfangen. Scheitert ein Gespräch an
der Haustür, nennen Panel und Push den Grund. Dazu zeigt der Grundriss-Editor Wandlängen und Öffnungsrichtungen, und die rechte Spalte der
Startseite ist einheitlich aufgebaut.

### Neu

**Amtliche Warnungen**

- **Karten für NINA-Warnungen:** Ist in Home Assistant die Integration „NINA“ eingerichtet, zeigt die Startseite Hochwasserwarnungen,
  Meldungen von Leitstellen und Gemeinden sowie Wetterwarnungen. Die Karte nennt Einstufung, Gebiet und Gültigkeit. Je Gefahr gibt es eine
  Karte, auch wenn mehrere Quellen oder Regionen dasselbe melden.
- **Voller Text auf Antippen:** Das Fenster zeigt Beschreibung, Empfehlung, Absender, Stand und Ablauf. Bei „schwer“ und „extrem“ steht die
  Empfehlung zuerst. Auch Wetterwarnungen des Deutschen Wetterdienstes (DWD) lassen sich jetzt antippen.
- **Einmaliges Fenster bei „schwer“ und „extrem“:** Das Wandpanel öffnet die Warnung einmal von selbst und erst wieder, wenn die Einstufung
  steigt. „Schwer“ weckt nachts nicht, „extrem“ schon. Das gilt auch für Unwetterwarnungen des DWD ab Stufe 3. Abschaltbar im Editor unter
  „Startseite und Leiste“ → „Hinweise“.
- **Nachbarkreise nur bei ernster Lage:** NINA meldet auch Warnungen für angrenzende Kreise. Gelten sie nur dort, erscheinen sie erst ab
  „schwer“, mit entsprechendem Zusatz und ohne Vorrang. Ebenfalls abschaltbar.
- **Entwarnung:** Hebt eine Behörde ihre Warnung auf, steht das eine Stunde lang grün auf der Startseite, sofern zur selben Gefahr nichts
  mehr gilt.
- **Animierte Symbole für jede Gefahr:** Unwetter, Hochwasser, Trinkwasser, Stromausfall, gestörter Notruf, Feuer und Rauch, Gefahrstoff,
  Krankheitserreger, Erdrutsch, Evakuierung und Entwarnung haben eigene Symbole im Stil der Wettersymbole. Je höher die Einstufung, desto
  schneller die Bewegung. Sie folgen dem gewählten Farbthema; sind Animationen abgeschaltet, erscheint ein Standbild.
- **Eigener Bereich auf der Seite „Sicherheit“:** Läuft eine Warnung, steht sie dort oben in der Mitte, die schwerste zuerst. Die Statuszeile
  der Startseite weist ebenfalls darauf hin und führt auf Antippen dorthin.

**Haustür** (mit Ring Intercom)

- **Pförtner nimmt sofort an (auf Wunsch, ab Werk aus):** Bisher hörte der Besucher bei Anwesenheit zuerst Warteansage und Melodie. Mit der
  neuen Einstellung begrüßt ihn der KI-Pförtner gleich und fragt nach dem Anliegen, während es im Haus wie gewohnt klingelt. „Sprechen“
  übernimmt jederzeit. Der Pförtner lässt offen, ob jemand zu Hause ist. Antwortet der Besucher oder die KI nicht, geht es mit Warteansage
  und Melodie weiter. Zu finden im Editor unter Türdienst → KI-Gespräch.
- **Push, wenn der Türdienst scheitert:** Kann der Türdienst (Warteansage, Anrufbeantworter, KI-Pförtner) nach dem Klingeln nicht annehmen,
  kommt eine Push mit Uhrzeit und Grund an die unter „Türdienst“ eingetragenen Empfänger. So erfahren Sie auch unterwegs, dass jemand
  geklingelt und keine Ansage gehört hat. Dieselbe Meldung steht am Panel.
- **Grund im Haustür-Fenster:** Kommt „Sprechen“ nicht zustande, steht der Grund im Fenster, zum Beispiel „Ring hat nicht rechtzeitig
  geantwortet“ oder „Mikrofon nicht freigegeben“. Er bleibt stehen, bis Sie das Fenster schließen oder erneut sprechen.

**Grundriss-Editor**

- **Wandlängen:** Am gewählten Raum steht an jeder Wand ihre Länge in Metern oder Zentimetern. Beim Zeichnen und beim Ziehen von Ecken und
  Wänden laufen die Werte mit. Der Schalter „Wandmaße“ in der Werkzeugleiste zeigt sie an allen Räumen der Etage.
- **Öffnungsrichtung für Türen und Fenster:** Wählbar sind „Innen“ oder „Außen“ und das Scharnier „Links“ oder „Rechts“, vom Raum aus mit
  Blick auf die Wand. Im Zeichenfeld geht es auch durch Ziehen des Kreises am Flügel oder mit den Tasten R und M. Bei Schiebetüren wählen
  Sie die Seite der Wand und die Schieberichtung. Panel und 3D-Ansicht öffnen die Tür entsprechend.

**Netzwerk**

- **Alter der Portwerte:** Über den Ports steht, wie alt die Werte sind und über welchen Zeitraum sie gemittelt sind. So ist erkennbar, warum
  ein Port kurzzeitig weniger zeigt als der Internetanschluss.

### Geändert

- **Rote Zahl an „Sicherheit“ nur für Melder im Haus:** Sie zählt ausgelöste Melder für Rauch, Wasser, Gas, Kohlenmonoxid und Sicherheit.
  Warnungen von NINA und MeteoAlarm zählen nicht mehr mit; sie konnten die Zahl bisher tagelang stehen lassen, obwohl im Haus alles in
  Ordnung war. Der Kasten „Melder“ nennt jetzt zuerst, welcher Melder ausgelöst hat.
- **Mäßige Warnungen treten zurück:** Bis „mäßig“ steht eine Warnung zwei Stunden vorn und läuft dann im normalen Umlauf mit. „Schwer“ und
  „extrem“ bleiben durchgehend vorn. Endet eine Warnung nicht zur vollen Stunde, steht die genaue Uhrzeit auf der Karte.
- **Schnellzugriff auf der Startseite:** Alle Kacheln sind gleich aufgebaut und gleich hoch. Bei der Schloss-Kachel steht das Siegel jetzt
  oben, darunter Name und Zustand.
- **Raumliste in Spalten:** Temperatur, Luftfeuchte und Licht stehen je in einer eigenen Spalte, die gefühlte Temperatur klein unter der
  gemessenen. Fehlt ein Wert, steht dort ein Strich; Räume ohne Lampen zeigen in der Spalte „Licht“ ebenfalls einen Strich.
- **Pfeile an den Netzwerkports aus Sicht des Geräts:** ↓ steht für den Download des angeschlossenen Geräts, ↑ für seinen Upload. Der
  Download steht immer links. Die Bezeichnungen RX und TX bleiben erhalten.
- **Fenster und Schiebetüren im Zeichenfeld:** Fenster zeigen ihren Schwenkbereich, Schiebetüren einen Pfeil.

### Behoben

- **Heizung schaltete sich nach „Aus“ wieder ein:** Wer am Thermostat Minus oder Plus drückte und gleich danach „Aus“ wählte, schickte die
  neue Temperatur noch hinterher; PM Klima schaltete dadurch wieder auf Handbetrieb. Die noch nicht gesendete Temperatur verfällt jetzt.
- **Gespräch an der Haustür schloss sich ohne Hinweis:** Bei einem Fehler verschwand das Gespräch wortlos. Jetzt steht der Grund da, auch
  wenn Ring das Gespräch beendet.
- **Doppelte Nachricht nach dem Gespräch mit dem Pförtner:** Übernahm jemand am Panel oder wurde die Tür geöffnet, während der Besucher noch
  wartete, kam dieselbe Nachricht mit einer zweiten Aufnahme erneut. Sie kommt jetzt nur einmal.
- **Übernahme im ersten Moment:** Wer auf „Sprechen“ tippte, während die App noch auf die Antwort der KI wartete, bekam die Leitung unter
  Umständen nicht. Der Türdienst endet jetzt sofort.
- **Rote Zahl kam und ging verspätet:** Sie folgt einem Melder jetzt innerhalb etwa einer Sekunde. Auch die geöffnete Seite „Sicherheit“
  zieht Melder und Warnungen von selbst nach.
- **Portwerte bis zu 20 Sekunden später als nötig:** Mit direktem Zugang zum Gateway holt die Seite „Netzwerk“ neue Werte jetzt etwa alle
  5 Sekunden, solange sie offen ist.
- **Abgeschnittene Texte in der rechten Spalte:** Lange Namen und Zustände brechen in den Kacheln um. In der Raumliste bricht kein Wert mehr
  mittendrin um.
- **Türen in verwinkelten Räumen:** In L-förmigen Räumen konnte eine Tür nach außen statt in den Raum aufgehen, und Rollo oder Fußmatte lagen
  auf der falschen Seite der Wand. Die Seite richtet sich jetzt nach dem Umriss des Raums.

### Hinweise zum Update

- **Keine Schritte nötig.** Einstellungen, Grundrisse und eigene Anordnungen bleiben erhalten. Karten für NINA erscheinen von selbst, wenn die
  Integration eingerichtet ist; ohne sie bleibt es bei den Warnungen des DWD.
- **„Warnung“ im Karussell abgewählt:** Das gilt jetzt für alle amtlichen Warnungen, auch für das Fenster.
- **Türen in L-förmigen Räumen:** Bitte im Grundriss einmal nachsehen. Alle anderen Türen und Fenster öffnen wie bisher.
- **Seite „Sicherheit“ selbst angeordnet:** Der Bereich „Amtliche Warnungen“ reiht sich hinten ein und lässt sich im Baukasten verschieben.
- **Pförtner sofort annehmen lassen:** Steht in den Anweisungen Ihres Gesprächsagenten, dass niemand zu Hause ist, empfiehlt es sich, den Satz
  zu streichen. Vor dem Gespräch sagt der Pförtner weiterhin an, dass aufgezeichnet wird.

### Bekannte Einschränkungen

- **Das Panel ersetzt keine Warn-App.** Startet es neu, während NINA nicht erreichbar ist, fehlen Warnungen bis zur nächsten Abfrage. Die
  Symbole sind eigene Zeichnungen; maßgeblich ist der Text der Warnung.
- Den vollen Text einer NINA-Warnung liefert Home Assistant ab 2026.11. In älteren Versionen kann er fehlen; Überschrift, Gebiet und
  Einstufung erscheinen trotzdem.
- Den eigenen Kreis erkennt das Panel am Namen der Region in NINA. Ist ein Gebiet nicht eindeutig, gilt es als eigenes und wird gezeigt.
- Bis zur Begrüßung durch den Pförtner vergehen nach dem Klingeln einige Sekunden, weil Ring die Sprechleitung verzögert durchschaltet.
- Nimmt jemand in der Ring-App an, bevor der Türdienst verbunden ist, kann die Push „Türdienst ohne Verbindung“ kommen, obwohl jemand mit dem
  Besucher spricht.
- UniFi meldet die Raten der Ports meist nur alle 30 Sekunden als Mittelwert. Bis Port und Internetanschluss übereinstimmen, vergeht deshalb
  bis zu etwa eine Minute. Ohne direkten Zugang zum Gateway erkennt das Panel einen Uplink nur am Namen des Ports.
- Wandlängen werden angezeigt, aber nicht als Zahl eingegeben. Ecken und Wände rasten beim Ziehen auf 10 cm ein.

## 2026.12.8 – 2026-12-28

Korrekturen zu 2026.12.7: Ausgeschaltete Thermostate zeigen keine Solltemperatur mehr, und die Füllung des Reglers
folgt der Solltemperatur. Dazu aktualisiert die Netzwerkseite am Wandpanel in der Karte „Geräte“ nur noch die Zahlen.

### Geändert

- **Füllung zeigt die Solltemperatur:** Die Flüssigkeit in der Mitte steigt und fällt jetzt mit dem eingestellten Wert und trägt seine
  Farbe von Blau nach Rot. Bisher zeigte sie die gemessene Temperatur. Diese steht weiter als „Ist“ unter dem Sollwert und als kleine
  Marke am Ring.

### Behoben

- **Solltemperatur trotz „Aus“:** Bei einem ausgeschalteten Thermostat von PM Klima stand weiter eine Solltemperatur, zum Beispiel 25°.
  Das war der zuletzt von Hand eingestellte Wert, den PM Klima sich für den Handbetrieb merkt. Es war nur die Anzeige betroffen, geheizt
  wurde nicht. Jetzt steht dort „Aus“, der Regler ist leer. Das gilt für alle Thermostate, auch ohne PM Klima.
- **Thermostate auf der Startseite am PC:** Ausgeschaltet steht in der Zeile ein Strich statt der Temperatur, Minus und Plus sind
  gesperrt. Zum Einschalten öffnet ein Klick auf den Namen alle Einstellungen.
- **Seite „Netzwerk“ am Wandpanel, Karte „Geräte“:** Änderte sich ein Wert für CPU, RAM oder Temperatur, baute sich die ganze Liste neu
  auf und blendete sich wieder ein. Jetzt wechselt nur die betroffene Zahl. Neu aufgebaut wird die Liste nur, wenn ein Gerät dazukommt,
  wegfällt oder sich die Reihenfolge ändert.
- **Abgeschnittene Temperatur in derselben Karte:** Neben CPU und RAM fehlte auf schmalen Karten das Ende der Temperatur. Die Werte
  brechen jetzt bei Bedarf in eine zweite Zeile um und sind immer vollständig lesbar.


### Hinweise zum Update

- **Keine Schritte nötig.** Einstellungen und Heizpläne bleiben unverändert.
- **Von „Aus“ auf „Hand“:** PM Klima heizt dann wie bisher auf den zuletzt von Hand eingestellten Wert. „Plan“ folgt dem Heizplan.

## 2026.12.7 – 2026-12-28

Zusammenfassung der Betas 2026.12.7.b1 bis b4. Jedes Thermostat lässt sich jetzt vollständig dort bedienen, wo es steht: im Raum, auf
der Seite Klima und im Popup. Die Netzwerkübersicht gibt es auf Wunsch auch am Wandpanel. Dazu folgt die ganze App dem Brand Guide 1.1,
mit größerer Schrift, größeren Klickflächen und besseren Kontrasten.

### Neu

- **Regler von Blau nach Rot:** Die Solltemperatur wird am Ring gezogen oder mit Minus und Plus gestellt. Blau steht für kühl (bis
  10 °C), Rot für warm (ab 25 °C). Die Füllung in der Mitte zeigt wie bei einem Thermometer die gemessene Temperatur und bewegt sich
  beim Verstellen wie eine Flüssigkeit. Gesendet wird erst beim Loslassen, bei den Tasten kurz nach dem letzten Druck. Der Wechsel ins
  PM Klima Studio ist nur noch für Heizpläne und Auswertungen nötig.
- **Boost mit 30, 60 oder 120 Minuten in einer Zeile:** Nach der Wahl verwandelt sich die Taste in „Boost beenden“ mit Restzeit und
  ablaufendem Balken. Danach gilt wieder, was vorher eingestellt war, auch bei vorzeitigem Beenden. Boost gibt es jetzt auch für
  Thermostate ohne PM Klima.
- **Boost-Temperatur je Raum:** Bei PM Klima heizt der Boost auf die Höchsttemperatur des Raums. Regelt PM Klima Studio das Thermostat,
  gilt dessen Boost. Für alle anderen Thermostate lässt sich der Wert im Editor unter „Räume und Szenen → Boost der Thermostate“ je Raum
  festlegen; ohne Eintrag sind es 25 °C (77 °F), höchstens der Höchstwert des Geräts.
- **Betriebsart im Raum:** Bei PM Klima Plan, Hand und Aus, sonst die Betriebsarten des Geräts.
- **Geltungsdauer bei PM Klima:** Eine Abweichung vom Heizplan gilt bis zum nächsten Planwechsel, 1 Stunde, 3 Stunden oder dauerhaft.
  Unter dem Regler steht, was gerade gilt und bis wann.
- **Lüften im Raum:** Bei PM Klima mit Lüftungserkennung pausiert die Heizung auf Tastendruck 15 Minuten und lässt sich vorzeitig wieder
  starten.
- **Seite „Netzwerk“ am Wandpanel (auf Wunsch, ab Werk aus):** Links steht der Internetanschluss mit je einer Anzeige für Download und
  Upload, Ping und letztem Speedtest. In der Mitte hat jeder verbundene Port eine Anzeige für RX (der Port empfängt) und eine für TX (der
  Port sendet). Rechts stehen die Clients sowie Gateway, Switches und Access Points mit Zustand, Auslastung und Temperatur. Bei vielen
  Ports schalten große Knöpfe zwischen den Geräten um. Die Seite setzt ein UniFi-Netzwerk voraus.

### Geändert

- **Neue Temperatur gilt bis zum Planwechsel:** Bei PM Klima galt eine am Panel gestellte Temperatur bisher immer zwei Stunden. Jetzt gilt
  sie bis zum nächsten Planwechsel und lässt sich mit einem Tipp auf eine andere Dauer ändern.
- **Größere Thermostatkarte:** Der Regler braucht mehr Höhe als die bisherige Karte. Bei mehreren Thermostaten scrollt die Seite Klima
  innerhalb der Box „Heizung“. Voreinstellungen wie Komfort oder Eco stehen nach einem Tipp auf den Namen im Popup.
- **Thermostate in der Ansicht am PC:** Die Zeilen auf der Startseite zeigen auch Boost, Lüften und offenes Fenster.
- **Schrift und Klickflächen:** Am Wandpanel fällt Schrift nicht mehr unter 13 Pixel, in kleinen Ringen nicht unter 11. Seitenreiter,
  Filter und Schaltflächen sind mindestens 44 Pixel hoch und mit dem Finger sicher zu treffen. Auf Panels mit 1280 × 800 Pixeln und
  kleiner ist der Unterschied am deutlichsten.
- **Einstellungen, Editor und Einrichtungsassistent:** Einzelne Einstellungen haben einen Schalter, Listen ein größeres Kästchen. Felder
  und Auswahllisten sind einheitlich, Gruppen klarer getrennt. „Gespeichert“, „Ungespeicherte Änderungen“ und Fehler tragen ein Symbol
  und sind damit auch ohne Farbe unterscheidbar. Die Kopfzeile folgt der hellen Ansicht.
- **Türfenster mit einer Hauptaktion:** „Tür öffnen“ trägt den Farbverlauf, „Sprechen“ einen Rahmen in der Akzentfarbe. Vorher sahen
  beide gleich aus.
- **Farben mit fester Bedeutung:** Blau, Grün, Gelb und Rot stehen für Zustände. Die Hausmodi auf der Startseite tragen deshalb die
  Akzentfarbe, RX und TX auf der Netzwerkseite eigene Farben für Datenreihen.
- **Niedrige Panels (zum Beispiel 1024 × 600):** Statt Karten zusammenzudrücken, scrollt dort die jeweilige Spalte.
- **Energiefluss und Verlauf:** Die Beschriftung der Grafiken ist größer, die Werte sind kontrastreicher.
- **Einheitliche Rundungen und Sperrseite:** Karten, Kacheln, Felder und die Sperrseite entsprechen dem Brand Guide.
- **Reihenfolge der Leiste am PC:** Ist „Netzwerk“ in die Leiste aufgenommen, steht die Seite auch am PC an der gewählten Stelle. Dort
  öffnet sich weiterhin die ausführliche Ansicht mit Speedtest und Diagnose.

### Behoben

- **Falsche Dauer im Handbetrieb:** Stand PM Klima auf Hand, meldete das Panel „für 2 Stunden“, obwohl die Temperatur dauerhaft galt.
- **Beschriftung der Betriebsarten:** Bei Thermostaten ohne PM Klima standen auf den Tasten Temperaturen statt „Heizen“ oder „Kühlen“.
- **Startseite:** Lange Zeilen der Raumliste liefen am rechten Rand aus dem Bild. Sie brechen jetzt um.
- **Türfenster:** Über den Schaltflächen stand ein leerer dunkler Balken, solange kein Gespräch lief.
- **Musik:** Die Wiedergabetaste war eckig statt rund.
- **Admin-Ansicht:** „Bearbeiten“ und „Anordnen“ verdeckten die Live-Anzeige unten rechts.
- **Helle Ansicht:** Der Hinweistext über der Panel-Vorschau im Baukasten, warnende Schaltflächen, Raumhinweise und der aktive Eintrag der
  Seitenleiste waren schlecht lesbar.
- **Einrichtungsassistent:** Die Schrittnamen liefen unter die Schaltfläche zum Schließen, und einige Abstände stimmten nicht.
- **Schmale Bildschirme:** „Türdienst“ und „Grundriss“ ließen sich in den Einstellungen am Smartphone seitlich verschieben.

### Hinweise zum Update

- **Keine Schritte nötig.** Einstellungen, eigene Seiten und Zuordnungen bleiben erhalten, an den belegten Ports ändert sich nichts. Der
  neue Regler erscheint für jedes Thermostat, das in Home Assistant einem Raum zugeordnet ist.
- **Boost ohne PM Klima:** Prüfen Sie im Editor die Boost-Temperatur der Räume, falls 25 °C zu viel sind.
- **Eigene Bedienung geht vor:** Wer während eines Boosts am Thermostat oder in Home Assistant etwas anderes einstellt, beendet ihn; diese
  Einstellung bleibt. Ein laufender Boost endet auch nach einem Neustart der App zur richtigen Zeit.
- **Seite „Netzwerk“ einschalten:** Im Editor unter „Startseite und Leiste → Module in der Leiste“ den Haken bei „Netzwerk (UniFi)“ setzen
  und speichern. Die Werte kommen mit „UniFi: API-Schlüssel“ in den App-Optionen alle drei Sekunden vom Gateway, sonst aus den
  UniFi-Integrationen von Home Assistant.
- **Weniger Bewegung:** Mit „Animationen“ aus oder reduzierter Bewegung im System springt der Regler ohne Animation.
- Bleibt an einem Panel oder am PC die alte Darstellung stehen, laden Sie die Seite einmal neu.

### Bekannte Einschränkungen

- **Eigene Seiten aus dem Baukasten** wurden mit der neuen Gestaltung vor der Veröffentlichung nicht eigens geprüft. Durch die größeren
  Schaltflächen können sie etwas höher werden. Ein Blick auf Ihre eigenen Seiten nach dem Update ist empfehlenswert.
- Klimageräte mit getrennter Heiz- und Kühltemperatur zeigen den Bereich an, einstellbar ist er am Regler nicht.
- Bei Thermostaten unter PM Klima Studio bestimmt dieses die Rückkehr nach dem Boost: im Planbetrieb auf den Heizplan.
- Die Seite „Netzwerk“ zeigt am Wandpanel nur an. Speedtest, Diagnose und die Adressen im Netz bleiben der Ansicht am PC vorbehalten.
- Ports ohne direkten Zugang zum Gateway erscheinen nur, wenn die Integration in Home Assistant Sensoren für ihre Raten liefert.

## 2026.12.6 – 2026-12-27

Fehlerbehebung für 2026.12.5: Die App startete nicht, wenn auf demselben Home-Assistant-Rechner bereits eine andere App den
Port 8094 belegt, zum Beispiel Music Assistant.

### Geändert

- **HTTPS für Experten:** Wer den verschlüsselten Zugang nutzt, trägt den Port in Home Assistant selbst ein. Vorgesehen ist
  8494. Der Editor und die Anleitung beschreiben den Schritt.

### Behoben

- **App startete nach dem Update nicht:** 2026.12.5 belegte den Port 8094 für den freiwilligen HTTPS-Zugang auch dann, wenn
  HTTPS ausgeschaltet war. War er schon vergeben, verweigerte Home Assistant den Start mit der Meldung „port 8094 is already
  in use“. Ab Werk belegt HTTPS jetzt keinen Port mehr. Der normale Zugang zum Wandpanel über Port 8098 ist unverändert.

### Hinweise zum Update

- **Ohne HTTPS:** Es sind keine Schritte nötig. Startet die App nach dem Update nicht von selbst, starten Sie sie einmal unter
  Einstellungen → Apps → PM Panel Studio.
- **Port in 2026.12.5 selbst geändert oder geleert:** Ihre Eintragung bleibt erhalten. Steht dort ausdrücklich 8094 und nutzen
  Sie HTTPS nicht, leeren Sie das Feld.
- **HTTPS schon in Gebrauch, ohne eigene Port-Eintragung:** Der verschlüsselte Zugang ist nach dem Update nicht erreichbar, bis
  Sie unter Einstellungen → Apps → PM Panel Studio → Konfiguration → Netzwerk neben `8094/tcp` wieder einen Port eintragen
  und die App neu starten. Mit 8094 bleibt die bisherige Adresse gültig. Zertifikat und Einstellungen bleiben erhalten.

## 2026.12.5 – 2026-12-27

Zusammenfassung der Betas 2026.12.5.b1 bis b11. Die Hauptmessung zeigt jetzt die Gesamtwerte des Zählers und die Frequenz
jeder Phase, die Startseite auf Wunsch Netzbezug und Einspeisung. Die Seite „Netzwerk“
am PC zeigt live, was über den Internetanschluss und jeden Port läuft, und breite Bildschirme werden besser ausgenutzt.
Behoben sind Kameraaufnahmen, die seit Home Assistant 2026.12 nicht mehr abspielbar waren, und das PIN-Fenster am
Wandpanel. Wer möchte, kann das Wandpanel verschlüsselt über HTTPS öffnen; im normalen Betrieb ist dafür nichts zu tun.

### Neu

- **Gesamtwerte des Zählers:** Unter „Einrichtung → Hauptmessung“ gibt es die Felder „Leistung gesamt“, „Strom gesamt“ und
  „Scheinleistung gesamt“. Meldet der Zähler diese Werte, erkennt die App die passenden Sensoren und schlägt sie vor. Der
  Gesamtstrom steht dann in der Kopfzeile der Detailansicht; das Panel rechnet ihn nie selbst aus.
- **Frequenz je Phase:** Jede Phase hat ein eigenes Feld „Frequenz“. Die Box „Hauptmessung“ auf der Seite Energie zeigt sie
  als eigene Spalte, die Details zeigen sie bei jeder Phase und im Verlauf über 24 Stunden.
- **Fehlende Werte ergänzen:** Ist die Hauptmessung schon eingerichtet und erkennt die App weitere passende Sensoren, bietet
  sie an, die leeren Felder zu füllen. Bereits gewählte Sensoren bleiben unverändert.
- **Netzbezug und Einspeisung auf der Startseite:** Beide Werte lassen sich in der Statuszeile des Wandpanels einblenden und
  laufen live mit. Eine laufende Einspeisung ist grün hervorgehoben, ein Tippen öffnet die Seite Energie. Je einen Haken
  gibt es im Editor unter „Startseite und Leiste → Strom am Netzanschluss“. Ab Werk sind beide aus.
- **Seite „Netzwerk“ am PC:** Sie zeigt, was gerade über den Internetanschluss und über jeden einzelnen Port läuft, mit je
  einer Rundanzeige für Empfang (RX) und Senden (TX).
  - **Anzeigen am Internetanschluss:** Download und Upload stehen als zwei große Rundanzeigen oben auf der Seite, daneben der
    Ping. Das Ende der Skala ist der letzte Speedtest; so ist zu sehen, wie viel der Leitung gerade genutzt wird.
  - **Neuer Bereich „Ports“:** Jeder verbundene Port von Gateway und Switches hat eine Kachel mit Name,
    Verbindungsgeschwindigkeit, bei Bedarf PoE-Leistung und je einer Anzeige für RX und TX. Freie Ports stehen nur als kurze
    Aufzählung in der Kopfzeile des Geräts, damit die Seite übersichtlich bleibt.
  - **Skala in Zehnerstufen:** Heimnetze liegen meist unter 2 Mbit/s, die Leitungen schaffen 1000 und mehr. Auf einer
    gewöhnlichen Skala stünden die Anzeigen fast immer bei null. Deshalb nimmt jede Zehnerstufe gleich viel Platz ein; die
    genaue Rate steht in der Mitte.
  - **Datenmengen:** Download und Upload der letzten 24 Stunden und 30 Tage, sofern eine Integration in Home Assistant sie
    liefert.
  - **Auch ohne API-Schlüssel:** Ist das UniFi-Gateway nicht in den App-Optionen eingetragen, kommen Raten, Speedtest, Ports
    und Clients aus den Integrationen „UniFi Network“ und „UniFi Insights“ in Home Assistant. Bisher blieb der Bereich
    „Internet“ dann leer.
- **HTTPS für Experten (freiwillig, ab Werk aus):** Im Editor unter „Panel verbinden → Für Experten“ lässt sich ein
  zusätzlicher, verschlüsselter Zugang über Port 8094 einschalten. Zugangsschlüssel, PIN, Alarmcode, Kamerabilder und Ton
  sind auf diesem Weg im Heimnetz nicht mitlesbar. Der bisherige Zugang über `http://` läuft unverändert weiter.
  - **Zertifikat:** Die App stellt es selbst aus und erneuert es von allein; dafür wird einmal je Panel ein Stammzertifikat
    importiert. Alternativ verwendet sie ein vorhandenes Zertifikat aus dem Ordner `/ssl`. Der Editor zeigt Zustand, Adresse,
    Ablaufdatum und eine Anleitung für Linux, Windows, iPad und Android.
  - **Meldung vor dem Ablauf:** Muss ein Zertifikat von Hand erneuert werden, erinnert Home Assistant rechtzeitig. Startet
    HTTPS nicht oder scheitert die Erneuerung, erscheint ebenfalls eine Meldung.
  - **Strengere Prüfung:** Über HTTPS nimmt das Panel Live-Verbindung und schreibende Anfragen nur von seiner eigenen
    Adresse an. Der Browser merkt sich dort Stable und Beta getrennt.

### Geändert

- **Kennzeichnung gerechneter Werte:** Hat ein Zähler keinen eigenen Gesamtwert, steht an der Zahl „Summe der Phasen“.
- **Gemeinsame Netzfrequenz:** Das bisherige Feld heißt „Netzfrequenz (gemeinsam)“ und ist für Zähler gedacht, die sie nur
  einmal messen. Hat jede Phase ihren eigenen Wert, blendet die Anzeige den gemeinsamen aus.
- **Seite Energie am PC:** Alles passt ohne Scrollen ins Fenster. Hauptmessung und Geräte stehen rechts über die ganze Höhe,
  Verlauf und Energiefluss teilen sich den übrigen Platz. Lange Gerätelisten scrollen in ihrer Box.
- **Energiefluss:** Das Diagramm nutzt die ganze Breite und Höhe seiner Box. Schrift und Balken behalten ihre normale Größe.
  Das gilt auch am Wandpanel.
- **Größe der Oberfläche am PC:** Auf Bildschirmen ab etwa 2700 Pixeln Breite, zum Beispiel Ultrawide oder 4K ohne
  Skalierung, werden Schrift und Bedienelemente größer. Bisher wirkte dort alles sehr klein.
- **Kleine Kacheln am PC:** Wenige Kacheln füllen ihre Box jetzt aus. Lange Namen werden seltener abgeschnitten.
- **Seite „Netzwerk“, Bereich „Internet“:** Er ist breiter und nimmt zwei Spalten ein; „Clients“ und „Zustand“ stehen daneben.
- **Durchsatz-Diagnose:** Der Knopf erscheint nur noch, wenn das Gateway direkt abgefragt wird. Ohne Zugang führte er nur zu
  einer Fehlermeldung.

### Behoben

- **Kameraaufnahmen abspielen:** Home Assistant 2026.12 liefert Reolink-Aufnahmen in kurzen Abschnitten (HLS) statt als
  fertige Videodatei. Das Abspielen brach deshalb mit „Die Aufnahme lässt sich gerade nicht laden“ ab. Die App setzt die
  Abschnitte jetzt zu einem Video zusammen, das sich wie gewohnt abspielen und spulen lässt. Stört eine zweite Wiedergabe
  das Laden, versucht sie es einmal von selbst erneut.
- **PIN-Fenster schloss sich sofort wieder:** Fünfmaliges Tippen auf die Uhr der Startseite öffnet die PIN-Eingabe für das
  Bearbeiten. Auf Touchscreens verschwand sie im selben Augenblick wieder. Jetzt bleibt sie offen, auch bei zusätzlichen
  schnellen Tippern.
- **Scheinleistung der Hauptmessung:** Sie war immer die Summe der Phasen, auch wenn der Zähler einen eigenen, abweichenden
  Gesamtwert meldet. Jetzt gilt der Sensor des Zählers. Ist er nicht erreichbar, steht „–“.
- **„Gesamt“ im Energiefluss:** Ergaben die Geräte kurzzeitig mehr als der Zähler, zeigte das Panel die Summe der Geräte.
  Jetzt steht dort immer der Wert des Zählers aus dem Energie-Dashboard.
- **Verzerrte Beschriftungen:** Achsen und Werte im Verlauf der Seite Energie und im 24-Stunden-Verlauf der Gerätedetails
  wurden in breiten Fenstern in die Länge gezogen.
- **Clients je WLAN:** Die Zahl der Geräte je WLAN fehlte, wenn Home Assistant die WLANs als eigene Geräte führt.
- **Kopfzeilen der Bereiche:** Internetanbieter, Anzahl der Geräte und Quelle der Daten wurden nicht angezeigt.

### Hinweise zum Update

- **Hauptmessung schon eingerichtet:** Öffnen Sie im Editor „Einrichtung → Hauptmessung“, wählen Sie „Werte ergänzen“ und
  speichern Sie. Ohne diesen Schritt bleibt die Anzeige wie bisher; die Scheinleistung ist dann als „Summe der Phasen“
  bezeichnet. Bisherige Zuordnungen bleiben erhalten.
- **Netzbezug auf der Startseite:** Voraussetzung ist ein Netzbezug mit Leistungssensor im Energie-Dashboard von Home
  Assistant.
- **Seite „Netzwerk“:** Es sind keine Schritte nötig. Mit einem API-Schlüssel des Gateways in den
  App-Optionen erneuern sich die Werte laufend, aus Home Assistant je nach Integration etwa alle 30 Sekunden.
- Wer nur „UniFi Network“ nutzt, schaltet die Sensoren „RX“ und „TX“ der Ports in Home Assistant ein; sie sind dort ab Werk
  deaktiviert.
- **Port 8094:** Die App belegt ihn am Home-Assistant-Rechner zusätzlich, auch bei ausgeschaltetem HTTPS. Nutzt ihn dort
  schon eine andere App, startet PM Panel Studio womöglich nicht. Tragen Sie dann bei der App unter „Netzwerk“ einen freien
  Port ein oder leeren Sie das Feld.
- **Wechsel von der Beta:** Stable und Beta sind getrennte Apps mit eigenen Einstellungen.
- Bleibt an einem Panel oder am PC die alte Darstellung stehen, laden Sie die Seite einmal neu.

### Bekannte Einschränkungen

- Über `http://` sind Zugangsschlüssel, PIN, Kamerabilder und Ton im Heimnetz mitlesbar. Wer das vermeiden möchte, schaltet
  HTTPS ein. Kiosk-Apps unter Android übernehmen ein importiertes Stammzertifikat nur, wenn ihr Hersteller das vorsieht; dort
  eignet sich ein Zertifikat aus `/ssl`. Der Zugang über `http://` lässt sich noch nicht abschalten.
- Das Stammzertifikat liegt in den Daten der App und in deren Sicherungen. Diese sollten verschlüsselt sein.
- Die Einspeisung erkennt das Panel an einem negativen Wert des Leistungssensors. Zähler, die nur den Bezug melden, zeigen
  dauerhaft 0 W.
- Zähler und Geräte melden nicht gleichzeitig. Die Geräte im Energiefluss können kurz mehr ergeben als „Gesamt“.
- Auf der Seite „Netzwerk“ gelten RX und TX aus Sicht des Ports: Lädt ein PC etwas herunter, steigt TX an seinem Switch-Port.
- Die Seite „Netzwerk“ zeigt nur an. Ports, WLANs und Geräte lassen sich hier nicht schalten.
- Unterstützt wird UniFi. Netzwerkgeräte anderer Hersteller erscheinen nicht.
- Die App lädt eine Kameraaufnahme vollständig, bevor sie startet. Bei langen Aufnahmen dauert das einige Zeit.
- In Fenstern unter etwa 1300 Pixeln Breite oder 620 Pixeln Höhe scrollt die Seite Energie weiterhin als Ganzes.

## 2026.12.4 – 2026-12-26

Zusammenfassung der Betas 2026.12.4.b1 bis b4. Diese Version zeigt auf der Seite Energie den gemessenen Gesamtverbrauch
und die Werte jeder Phase, bringt eine helle Ansicht für alle Farbthemen und folgt dem überarbeiteten Erscheinungsbild von
PM Networks. Bei der Gesprächsaufnahme an der Haustür kommen ein gesprochener Hinweis, Löschfristen und ein PIN-Schutz
hinzu. **Bitte lesen Sie vor dem Update die Hinweise zu den Löschfristen.**

### Neu

- **Gesamtverbrauch laut Hauptmessung:** Ist im Energie-Dashboard von Home Assistant ein Netzbezug eingetragen, beginnt der
  Energiefluss mit dessen Leistung. Was kein einzelnes Gerät erklärt, steht als „Nicht erfasst“ daneben. Auch die
  Kilowattstunden unter „Verbrauch“ und die Säulen im „Verlauf“ richten sich nach dem Zähler. Einspeisung, Solaranlage und
  Batterie werden verrechnet. Bisher war „Gesamt“ immer nur die Summe der einzelnen Geräte.
- **Box „Hauptmessung“ mit den Phasen:** Leistung, Strom und Spannung je Phase stehen direkt auf der Seite Energie, dazu die
  Netzfrequenz. Ein Tippen öffnet die Details mit Leistungsfaktor, Scheinleistung, Bezug des Tages und dem Verlauf von
  Leistung, Strom, Spannung und Frequenz über 24 Stunden.
  - **Einrichtung → Hauptmessung:** Hier ordnen Sie die Sensoren für bis zu drei Phasen zu. Erkennt die App einen Zähler
    mit benannten Phasen, schlägt sie die Zuordnung vor. Alle Angaben sind freiwillig; ohne sie fehlt nur die Box.
  - **Absicherung je Phase (freiwillig):** Mit dem Nennstrom der Sicherung zeigt der Balken die Auslastung und warnt ab
    80 %.
  - **Hinweis zur Spannung:** Liegt eine Phase länger als zehn Minuten unter 207 V oder über 253 V, steht das in der Box.
- **Einstellung „Ansicht“ (Dunkel, Hell, Automatisch):** Im Editor unter „Anzeige und Verhalten → Gestaltung“ und im
  Einrichtungsassistenten. Sie gilt für Wandpanel, Admin-Ansicht, Editor und Assistenten. Offene Panels wechseln sofort,
  ohne neu zu laden. Ab Werk bleibt alles dunkel.
  - **Hell** zeigt weiße Karten auf hellem Grund mit dunkler Schrift. Alle fünf Farbthemen haben dafür eigene Farben, mit
    dunkleren Signalfarben, damit Warnungen auf Weiß gut lesbar bleiben.
  - **Automatisch** ist tagsüber hell und wechselt nach Sonnenuntergang auf dunkel. Maßgeblich ist der Sonnenstand aus Home
    Assistant (`sun.sun`); fehlt er, gilt die Nachterkennung des Panels.
- **Gesprochener Hinweis auf die Aufzeichnung:** Vor jeder Aufzeichnung an der Tür sagt der Türdienst an, dass das
  Gespräch aufgezeichnet wird. Zehn Formulierungen wechseln sich ab, je Klingeln fällt der Hinweis höchstens einmal. Er
  folgt auf die Warteansage, ist bei der Annahme ohne Ansage das Einzige, was an der Tür zu hören ist, und kommt vor dem
  KI-Gespräch. Der Anrufbeantworter kündigt seine Aufnahme wie bisher mit Ansage und Signalton an.
  - Im Editor unter Türdienst → „Aufzeichnung und Datenschutz“ lässt er sich abschalten. Das geht erst nach einer
    ausdrücklichen Warnung und der Bestätigung, dass ein Warnschild hängt: Eine Aufnahme ohne Wissen der Besucher ist in
    Deutschland eine Straftat (§ 201 StGB).
- **Automatische Löschung nach Frist:** Gesprächsaufnahmen werden ab Werk nach 3 Tagen gelöscht (einstellbar von 1 bis
  90 Tagen). Nachrichten des Anrufbeantworters und des KI-Gesprächs haben ab Werk keine Frist (einstellbar bis 365 Tage);
  dann bleiben wie bisher die neuesten 120. Gelöscht werden Audiodatei, Abschrift und der Verweis im Klingelverlauf. Das
  Klingeln selbst bleibt stehen und trägt den Vermerk „Aufnahme nach Frist gelöscht“. Die App prüft beim Start, stündlich
  und sofort nach dem Verkürzen einer Frist.
- **Anhören am Wandpanel nur mit PIN:** Gesprächsaufnahmen spielt das Wandpanel erst nach Eingabe der PIN ab, die auch
  das Bearbeiten schützt. Die Freigabe gilt 5 Minuten. Ohne festgelegte PIN sind Gesprächsaufnahmen nur in der Verwaltung
  in Home Assistant abspielbar. Nachrichten des Anrufbeantworters bleiben frei. Abschaltbar im Editor.
- **Türdienst-Schalter auf der Seite Sicherheit:** Sind „Türdienst-Ansage“ und „Gesprächsaufnahme“ unter Einrichtung →
  Haustür und Klingel zugeordnet, erscheinen sie im Block „Türdienst“ und lassen sich mit einem Tippen umlegen. Vor dem
  Einschalten der Gesprächsaufnahme zeigt das Panel einen kurzen rechtlichen Hinweis mit der Löschfrist.
- **Vorlage für das Türschild:** Im Editor unter „Aufzeichnung und Datenschutz“, mit Verantwortlichem, Zweck,
  Speicherdauer und Kontakt. „Text kopieren“ setzt die eingestellte Frist ein.
- **Fließender Fortschrittsbalken:** Solange Musik spielt, fließt der Verlauf im Wiedergabebalken, bei Pause steht er
  still. Der Schalter „Animationen“ und die Systemeinstellung für reduzierte Bewegung schalten das ab. Bildschirmleser
  lesen den Stand vor.

### Geändert

- **Seite Energie:** Unter „Verbrauch“ steht rechts oben, was das Haus gerade verbraucht. Ein Text nennt, ob die Zahlen vom
  Zähler oder aus der Summe der Geräte stammen. Die Geräteliste zeigt alle Ebenen der Kaskade, bisher waren es höchstens
  zwei. Enthaltene Geräte sind nach Verbrauch sortiert.
- **Startseite der Verwaltung:** Der Zähler und seine Phasen stehen nicht mehr in der Rangliste der Verbraucher.
- **Besser lesbare Farben:** Überschriften, Symbole, Linien und der Fokusrahmen nutzen ein helleres Violett, Nebentexte sind
  im Thema PM Networks Twilight heller. Grün, Gelb, Rot und Blau für „in Ordnung“, Warnung, Fehler und Hinweis sind
  kräftiger und in allen Farbthemen gleich abgestimmt. Schrift auf Signalflächen hebt sich deutlicher ab.
- **Ruhigere Bedienelemente:** Karten haben eine deckende Fläche und einen sichtbaren Rand statt eines Schattens. Einen
  Verlauf trägt nur noch die wichtigste Schaltfläche, der aktive Reiter ist unterstrichen, gesperrte Schaltflächen haben
  einen gestrichelten Rand. Überschriften stehen in normaler Schreibung und etwas größer.
- **Ringe, Balken und Diagramme:** Feste Messwerte stehen in einer Farbe, einen Verlauf zeigen nur laufende Ringe wie Timer.
  Das Energiediagramm verwendet eigene Farben für die Geräte, damit keines wie eine Warnung aussieht.
- **3D-Grundriss:** Ist die Oberfläche hell, ist es auch der Grundriss. Seine eigene Einstellung gilt weiter, solange die
  Oberfläche dunkel ist. Steht er fest auf Hell, zeigt er auch nachts Tageslicht; Schrift und Signalfarben sind dort
  dunkler und besser lesbar.
- **Editor, Einrichtungsassistent und Verwaltung:** Dieselben Farben wie am Panel, deutlichere Feldrahmen, größere
  Schaltflächen in den Formularen und ein ruhiger, einfarbiger Hintergrund in der Admin-Ansicht am PC.
- **Rechtliche Hinweise zur Gesprächsaufnahme** stehen jetzt direkt bei der Rolle unter Einrichtung → Haustür und Klingel.
  Die Verwaltung zeigt unter Türdienst zusätzlich den gesprochenen Hinweis, beide Löschfristen und den PIN-Schutz. Die
  Dokumentation hat den neuen Abschnitt „Aufzeichnung und Datenschutz“.

### Behoben

- **Netzbezug, Solar und Batterie** wurden im Energiefluss nicht berücksichtigt, obwohl die Anleitung es beschrieb.
- **Watt-Summen** in der Verwaltung und unter „Alle Zähler und Leistungen“ zählten einen Hauptzähler und seine Phasen
  zusätzlich zu den Geräten. Die Summe war dadurch zu hoch.
- **Rangliste der Verbraucher:** Sensoren, die in Kilowatt messen, standen in der Verwaltung zu weit unten.
- **Kilowattstunden:** Zähler, die in Wattstunden messen, wurden ohne Umrechnung addiert.
- **Hauptzähler als Gerät:** Ist er im Energie-Dashboard zusätzlich als oberstes Gerät eingetragen, erscheint das Haus nicht
  mehr doppelt.
- **Dialoge im gewählten Farbthema:** Dialoge, Meldungen und das Fenster des Baukastens blieben auch in den Themen
  Graphit, Ozean, Wald und Glut violett. Sie folgen jetzt dem Thema.
- **Startbild der eigenen App:** Text und Schaltfläche beim Verbinden hatten außerhalb des Panels keine festgelegten Farben.

### Hinweise zum Update

- **Gesprächsaufnahmen, die älter als 3 Tage sind, werden nach dem Update gelöscht.** Gelöschte Aufnahmen lassen sich nicht
  wiederherstellen. Wer ältere Aufnahmen behalten möchte, sichert die Dateien vor dem Update außerhalb der App und stellt
  die Frist danach im Editor höher. Nachrichten des Anrufbeantworters bleiben unberührt, solange keine Frist für sie
  eingestellt ist.
- **Der gesprochene Hinweis ist nach dem Update eingeschaltet**, auch in bestehenden Installationen, in denen bisher
  still angenommen wurde. Wer ihn nicht möchte und ein Warnschild an Klingel und Tür hat, schaltet ihn im Editor ab.
- Gesprächsaufnahmen sind am Wandpanel nur noch mit PIN abspielbar. Ist keine PIN festgelegt, empfiehlt sich eine
  unter Editor → „Anzeige und Verhalten“, Abschnitt „Baukasten am Panel“.
- **Gesamtverbrauch:** Tragen Sie den Zähler in Home Assistant unter Einstellungen → Dashboards → Energie als Netzbezug
  ein, möglichst mit Leistungssensor. Ist das bereits geschehen, ist nichts zu tun. Zeiträume vor der ersten Aufzeichnung
  des Zählers zeigen weiterhin die Summe der Geräte.
- **Phasen:** Öffnen Sie im Editor Einrichtung → Hauptmessung, prüfen Sie den Vorschlag und speichern Sie. Wer Kacheln auf
  der Seite Energie selbst angeordnet hat, findet die neue Box am Ende der letzten Spalte.
- **Aussehen:** Ohne eigene Auswahl bleibt die Oberfläche dunkel, das gewählte Farbthema bleibt erhalten. Offene Panels
  zeigen das neue Aussehen nach dem nächsten Neuladen. Für Schlafräume empfiehlt sich „Dunkel“ oder „Automatisch“.

### Bekannte Einschränkungen

- Welches Gerät an welcher Phase hängt, zeigt das Panel nicht. Home Assistant kennt diese Zuordnung nicht.
- Der Verlauf je Phase beginnt mit der Aufzeichnung der Sensoren in Home Assistant.
- Eingebettete Seiten wie PM Klima Studio oder Home-Assistant-Dashboards behalten in der hellen Ansicht ihre eigenen Farben.
  Die Seite zur Freischaltung und das Startbild der eigenen App bleiben dunkel.
- Die Löschfristen gelten für die Ablage der App. Kopien außerhalb davon, etwa in Sicherungen von Home Assistant,
  erfasst sie nicht. Aufnahmen unter `/media` sind im Medienbrowser von Home Assistant weiterhin für alle Benutzer sichtbar.
- Die rechtlichen Hinweise sind keine Rechtsberatung und beziehen sich auf deutsches Recht.

## 2026.12.3 – 2026-12-06

Zusammenfassung der Betas 2026.12.3.b1 bis b6. Diese Version bringt die Gesprächsaufnahme an der Haustür mit eigenen
Schaltern für Türdienst-Ansage und Aufnahme, eine wählbare Kamera für die Seite Sicherheit samt neuer Baukasten-Karte
„Kameras“, eine eigene Schloss-Kachel und Etagen aus Home Assistant im Grundriss. Der Ruhezustand lässt sich ohne
Bewegungsmelder betreiben, und die Vorschau am PC wird beim Bearbeiten nicht mehr abgedunkelt.

### Neu

- **Gesprächsaufnahme an der Haustür (Ring Intercom):** PM Panel Studio kann jedes Klingeln aufzeichnen, auch wenn
  jemand das Gespräch annimmt. Bisher entstand eine Aufnahme nur, wenn niemand annahm und der Anrufbeantworter lief.
  Die Funktion ist ab Werk aus und wird über einen Schalter in Home Assistant eingeschaltet (siehe Hinweise zum Update).
  - **Mit Türdienst-Ansage:** Die App hört ab der Annahme mit, auch während Warteansage und Wartemelodie.
  - **Ohne Türdienst-Ansage:** Die App nimmt das Gespräch still an und zeichnet auf, bis jemand übernimmt, die Haustür
    geöffnet wird oder die eingestellte Wartezeit plus die längste Nachricht vorüber ist. An der Tür ist dabei nichts
    zu hören, und es geht keine Push.
  - **Am Wandpanel angenommen:** Der Browser des Panels nimmt Besucher und eigenes Mikrofon gemeinsam auf und reicht
    die Aufnahme nach dem Auflegen an die App. Hatte die App das Gespräch vorher gehalten, kommen beide Teile in
    dieselbe Datei.
  - Gesprächsaufnahmen liegen neben den Nachrichten des Anrufbeantworters (WAV mit Abschrift durch die
    Spracherkennung), höchstens 15 Minuten je Gespräch. Sie erscheinen nicht als neue Nachricht und lösen keine Push
    aus. Auf der Seite Sicherheit zeigt der Haustür-Verlauf beim jeweiligen Klingeln „Gespräch aufgezeichnet“ mit Länge
    und der Schaltfläche „Anhören“.
- **Schalter für Türdienst-Ansage und Gesprächsaufnahme:** Zwei neue, optionale Rollen unter Einrichtung → Haustür und
  Klingel → Weitere Zuordnungen. Beide nehmen einen `input_boolean` oder `switch`; „+ Helfer anlegen“ legt den Helfer
  in Home Assistant mit einem Klick an.
  - **Schalter „Türdienst-Ansage“:** schaltet Warteansage, Wartemelodie und Anrufbeantworter an der Tür ein und aus,
    etwa aus einem Dashboard oder per Automation. Ohne Zuordnung gilt wie bisher allein die Einstellung „Türdienst“
    im Editor.
  - **Schalter „Gesprächsaufnahme“:** schaltet die Aufnahme ein und aus. Ohne Zuordnung bleibt sie aus.
  - Die Admin-Seite „Türdienst“ zeigt den Stand beider Schalter.
- **Aufwecken per Bewegungsmelder abschaltbar:** Unter Anzeige und Verhalten → Karussell und Ruhezustand gibt es den
  Schalter „Bewegungsmelder wecken das Panel“.
  - Eingeschaltet (Vorgabe) wecken die zugeordneten Bewegungsmelder das Wandpanel und halten es wach, solange sie
    Bewegung melden. Das entspricht dem bisherigen Verhalten.
  - Ausgeschaltet zählt Bewegung für den Ruhezustand nicht mehr. Das Panel wacht per Berührung auf und geht nach der
    eingestellten Zeit ohne Berührung in den Ruhezustand. Das hilft, wenn ein Melder dauerhaft auslöst und das Panel
    nie zur Ruhe kommt, oder wenn er nur für Licht gedacht ist.
  - Unter dem Schalter steht, wie viele Melder zugeordnet sind und was gerade gilt.
- **Kamera der Seite Sicherheit wählbar:** Unter Einrichtung → Zuhause gibt es das Feld „Kamera auf der Seite
  Sicherheit“. Die gewählte Kamera erscheint oben rechts auf der Seite Sicherheit; Erkennungen (Person, Bewegung) und
  die Aufnahmen im Verlauf darunter gehören zu ihr. Bisher nahm die Seite die Kamera bei Ereignissen oder die erste
  sichtbare Kamera, bei mehreren Kameras oft nicht die gewünschte. Ohne Auswahl, oder wenn die gewählte Kamera nicht
  mehr vorhanden ist, gilt diese bisherige Reihenfolge weiter.
- **Baukasten-Karte „Kameras“:** Eine optionale Karte zeigt bis zu sechs Kamerabilder in einem Raster (Karte
  hinzufügen → Kameras).
  - Die Kameras wählen Sie per Haken; die Reihenfolge der Auswahl ist die Reihenfolge im Raster. Ein Titel ist möglich.
  - Eine Kamera füllt die Karte, zwei stehen nebeneinander, drei oder vier bilden ein Raster aus 2 × 2, fünf oder
    sechs eines aus 3 × 2.
  - Jedes Bild ist ein Standbild, das alle 30 Sekunden erneuert wird; Akkukameras bleiben so im Ruhezustand.
    Antippen öffnet das Livebild. Fehlt eine Kamera später, rücken die übrigen nach.
- **Neue Schloss-Kachel:** Schlösser (Entitäten vom Typ `lock`) erscheinen überall, wo sie als Kachel stehen, mit
  einer eigenen, deutlich besser lesbaren Gestaltung: auf der Seite Sicherheit unter „Zugang“, auf Raumseiten, neben
  dem Grundriss und in Kacheln aus dem Baukasten.
  - Ein **Siegel** aus Ring, Schlosskörper und Bügel zeigt den Zustand: Bügel unten bei „Verriegelt“, gehoben bei
    „Entriegelt“, ganz gehoben bei „Offen“.
  - **Farbe nach Zustand:** Verriegelt in der Farbe für „in Ordnung“, Entriegelt und Offen in der Hinweisfarbe,
    Blockiert in der Warnfarbe. Ein entriegeltes Schloss sieht damit nicht mehr aus wie ein eingeschaltetes Licht.
  - **Bewegung sichtbar:** Während das Schloss arbeitet, läuft ein Bogen um das Siegel; bei geöffneter Tür atmet der
    Ring; bei „Blockiert“ schüttelt sich das Siegel einmal.
  - Unter dem Zustand steht, **seit wann** er gilt („seit 17:40“, „seit gestern, 19:40“, „seit 2. Dez.“). Meldet das
    Schloss einen **Akkustand**, steht er daneben, ab 20 % in der Hinweisfarbe. Ist das Schloss nicht erreichbar, wird
    der Ring gestrichelt und die Kachel abgeblendet.
- **Etagen aus Home Assistant im Grundriss:** In der Leiste „Etagen“ des Grundriss-Editors gibt es den Knopf „Aus Home
  Assistant“, sobald dort Etagen angelegt und Bereichen zugeordnet sind.
  - Der Plan erhält die Etagen mit deren Namen und Reihenfolge (die unterste zuerst, höchstens sechs).
  - Räume, Zonen, Balkone und Objekte mit zugeordnetem Bereich wandern auf die Etage dieses Bereichs; Objekte ohne
    eigenen Bereich folgen dem Raum, in dem sie stehen.
  - Gleichnamige Etagen werden zusammengeführt. Etagen ohne Gegenstück bleiben mit ihrem Inhalt erhalten; leere
    entfallen.
  - Der Schritt lässt sich mit „Rückgängig“ oder Strg+Z vollständig zurücknehmen. Gespeichert wird erst mit
    „Speichern“.
- **U-Treppe mit Halbpodest:** Die Treppe im Katalog (Bereich „Haus“) hat die Bauart „U-Treppe“: erster Lauf rechts
  nach hinten, Halbpodest, zweiter Lauf links zurück. Vorgabe 2,10 × 2,80 m, frei veränderbar. Sie steht im
  3D-Grundriss am Panel und im Editor mit Stufen, Wangen, Handläufen und einer Stütze unter dem Podest.

### Geändert

- **Ruhezustand ohne Bewegungsmelder:** Ein Bewegungsmelder ist keine Voraussetzung mehr. Ohne zugeordneten Melder
  folgt der Ruhezustand allein der Zeit seit der letzten Berührung. Die Beschriftung im Editor lautet je nach Lage
  „s ohne Bewegung und Berührung“ oder „s ohne Berührung“. Im Einrichtungsassistenten ist der Schritt
  „Bewegungsmelder am Panel“ als optional gekennzeichnet. Klingeln, Anrufe und wichtige Meldungen wecken das Panel wie
  bisher.
- **Ablage der Türaufnahmen:** Im Aufnahmeordner bleiben die letzten 120 Aufnahmen statt 60, Nachrichten und
  Gesprächsaufnahmen zusammen. Fallen zwei Aufnahmen in dieselbe Sekunde, überschreibt die zweite die erste nicht mehr.
- **Statuszeile im Haustür-Overlay:** Läuft die stille Aufnahme, steht dort „Gespräch angenommen, Aufnahme läuft“.
  „Sprechen“ übernimmt wie gewohnt jederzeit.
- **Treppen im 2D-Zeichenfeld nach Bauart:** Gerade Treppe, L-Treppe, U-Treppe und Wendeltreppe zeigen ihren
  tatsächlichen Umriss mit Stufen und einer Lauflinie mit Pfeil vom Antritt zum Austritt, auf der Etage darüber
  gestrichelt in derselben Form.
- **Raum auf eine andere Etage verschieben:** Ein Raum nimmt jetzt die Objekte und Zonen mit, die in ihm stehen.
  Bisher blieben sie auf der alten Etage zurück.
- **Bereich mit Etage:** Die Auswahl „Bereich in Home Assistant“ im Inspektor nennt zu jedem Bereich dessen Etage
  (etwa „Schlafzimmer · Obergeschoss“).
- **Beschriftung für Häuser:** „Wohnung liegt im“ heißt jetzt „Unterste Etage des Plans liegt im“. Wirkung und
  gespeicherter Wert sind unverändert.
- **Schloss-Kachel in Farbthemen und zugänglicher Darstellung:** Die Kachel nutzt nur die Farben des gewählten Themas
  (Twilight, Graphit, Ozean, Wald, Glut) und passt sich der hellen Darstellung an. In der Einstellung „Zugänglich“
  trägt sie einen kräftigen Rand in der Zustandsfarbe.

### Behoben

- **Abgedunkelte Ansicht beim Bearbeiten:** Beim Bearbeiten in der Panel-Vorschau am PC legte sich nach einiger Zeit
  eine dunkle Fläche über die gesamte Ansicht, auch über das gerade bearbeitete Popup. Ursache war der Ruhezustand des
  Wandpanels, den Klicks am PC bewusst nicht aufheben. Beim Bearbeiten wird jetzt nie abgedunkelt, auch nachts nicht;
  der Ruhezustand greift erst nach „Fertig“ oder „Schließen ohne Speichern“ wieder.
- **Panel-Vorschau am PC:** Die Vorschau in Home Assistant folgt nicht mehr dem Ruhezustand des Wandpanels. Sie geht
  nach derselben Wartezeit in Ruhe, gerechnet ab der letzten Bedienung am PC; Klick, Taste oder Mausrad wecken sie.
- **Abdunkeln nach dem Wecken:** Nach einer Berührung blieb die dunkle Fläche stehen, bis der Server den Wachzustand
  bestätigte. Sie verschwindet jetzt sofort mit der Berührung.
- **Baukasten-Karte „Kamera“:** Das Standbild wird erst geladen, wenn die Karte auf der Seite steht. Zuvor konnte die
  Karte leer bleiben.

### Hinweise zum Update

- Es ist nichts zu tun. Ohne neue Zuordnungen verhalten sich Türdienst, Ruhezustand, Seite Sicherheit und Grundriss wie
  bisher, und es wird nichts zusätzlich aufgezeichnet. Kein Neustart der Wandpanels nötig; sie laden die neue Version
  selbst.
- **Neue, optionale Rollen:** „Schalter ‚Türdienst-Ansage‘“ und „Schalter ‚Gesprächsaufnahme‘“ (Einrichtung → Haustür
  und Klingel → Weitere Zuordnungen) sowie „Kamera auf der Seite Sicherheit“ (Einrichtung → Zuhause).
- **Gesprächsaufnahme einschalten:** Schalter „Gesprächsaufnahme“ zuordnen oder per „+ Helfer anlegen“ anlegen,
  Einrichtung speichern und den Schalter in Home Assistant einschalten. Ein neu angelegter Helfer steht auf „aus“. Das
  gilt auch für den Schalter „Türdienst-Ansage“: Wer ihn anlegt, schaltet ihn bitte gleich ein, sonst schweigt der
  Türdienst.
- Die Aufnahme am Panel braucht wie das Sprechen einen sicheren Kontext (HTTPS oder Chromium-Freigabe) und einen
  Browser mit MediaRecorder.
- Bestehende Installationen behalten das Aufwecken per Bewegungsmelder, bis der neue Schalter ausgeschaltet wird.
- Vorhandene Grundrisse werden nicht umgeschrieben. Etagen aus Home Assistant übernimmt der Editor nur, wenn Sie
  „Aus Home Assistant“ ausdrücklich wählen. Die Grundriss-Funktionen gehören zur Lizenzfunktion „3D-Grundriss auf der
  Startseite“, Treppen als Objekte zu „Möbel und Objekte im 3D-Grundriss“.
- Die Schloss-Kachel bringt keine neuen Rollen oder Einstellungen. Die Bedienung bleibt: Halten öffnet den
  Schloss-Dialog, Entriegeln und Öffnen verlangen dort erneut 2 Sekunden Halten. Mit „Bewegung reduzieren“ oder „Ohne
  Animation“ entfallen die Bewegungen; Bügel und Farben zeigen den Zustand weiterhin.

### Rechtlicher Hinweis

- Das Aufzeichnen des nichtöffentlich gesprochenen Wortes ist in Deutschland ohne Einwilligung strafbar (§ 201 StGB);
  dazu kommen die Informationspflichten der DSGVO. Die Gesprächsaufnahme ist deshalb ab Werk aus. Wer sie einschaltet,
  sorgt selbst für einen gut sichtbaren Hinweis an Klingel und Tür, informiert Mitbewohner, deren Gespräche am Panel
  mit aufgezeichnet werden, und löscht Aufnahmen nach angemessener Frist. Im Zweifel ist rechtlicher Rat einzuholen.

### Bekannte Einschränkungen

- Gesprächsaufnahme nur mit Klingeldienst „Ring Intercom“. Gespräche, die in der Ring-App oder in PM HomeControl
  angenommen werden, werden nicht aufgezeichnet; erhalten bleibt der Teil davor, sofern die App das Gespräch gehalten
  hat. Wird der Browser des Panels während des Gesprächs neu geladen, kann dessen Teil fehlen.
- Ein Grundriss hat höchstens sechs Etagen; hat Home Assistant mehr, übernimmt der Editor die sechs untersten.
  Kelleretagen werden wie die übrigen von unten gestapelt, der unterste Stock steht auf Geländehöhe.

## 2026.12.2 – 2026-12-02

Zusammenfassung der Beta 2026.12.2.b1. Diese Version bringt die kostenlose Probewoche, Fußball und mehrere
Mannschaften auf der Spielkarte sowie einen eigenen Schritt „Sport“ im Einrichtungsassistenten.

### Neu

- **Probewoche:** Neue Lizenzart für eine kostenlose Probewoche, die Sie im Kundenkonto auf pm-networks.com anfordern.
  - Sie schaltet alle Funktionen der Vollversion frei, außer dem Beta-Kanal. Eine Probewoche läuft also nur mit der
    Stable-Version.
  - Sie gilt nur für die Installation, deren ID beim Anfordern angegeben wurde.
  - Unter Einstellungen → Lizenz steht „Probewoche, gültig bis …“ mit der verbleibenden Zeit (etwa „noch 3 Tage“ oder
    „läuft heute ab“) und dem Hinweis, wo es die Vollversion gibt.
  - Anders als bei gekauften Lizenzen gibt es nach dem Ablauf keine Kulanzzeit. Die App prüft das Ende der Probewoche
    stündlich auch im laufenden Betrieb. Ist es erreicht, wechselt sie in den Einrichtungsmodus: Die Wandpanels laden
    neu und zeigen das Sperrbild, die Verbindung zu Home Assistant wird getrennt. Ein neuer Schlüssel unter
    Einstellungen → Lizenz startet alles wieder, ohne Neustart der App.
- **Fußball und mehrere Mannschaften:** Die Spielkarte folgt jetzt beliebig vielen Mannschaften, je Mannschaft mit
  eigener Karte. Neben American Football versteht sie Fußball:
  - live mit Halbzeit und Spielminute („2. Halbzeit · 67'“), der Ring füllt sich über 90 Minuten;
  - Halbzeitpause, Verlängerung und Elfmeterschießen werden benannt, das Ergebnis lautet etwa „Sieg n. Verl.“ oder
    „Niederlage n. Elfm.“; Unentschieden erscheinen grau;
  - im Popup heißen die Zeilen „Anpfiff“ und „Letzte Aktion“.

  Grundlage bleibt die Integration TeamTracker aus HACS mit einem Sensor je Mannschaft (etwa Bundesliga, DFB-Pokal
  oder Champions League).
- **Schritt „Sport“ im Einrichtungsassistenten:** Der Assistent fragt nach den Mannschaften. Vorhandene
  TeamTracker-Sensoren schlägt er vor. Im Editor stehen die Mannschaften unter Einrichtung → Sport.

### Geändert

- **Sperrbild ohne Lizenz:** Es nennt jetzt pm-networks.com/shop als Bezugsquelle für die Vollversion und die
  kostenlose Probewoche und erklärt, dass die angezeigte Installations-ID beim Kauf oder beim Anfordern der Probewoche
  im Kundenkonto anzugeben ist.
- **Vorschau am Spieltag ohne Helfer:** Die Vorschau eines Spiels erscheint jetzt von selbst am Tag des Anpfiffs.
  Der Helfer „Spieltag“ ist nur noch nötig, wenn sie schon früher erscheinen soll.
- **Ergebnis bei Fußball:** Ein Fußballspiel gilt 2,5 Stunden nach Anpfiff als beendet (American Football 4 Stunden).
  Das Ergebnis bleibt wie bisher bis 12 Stunden nach Spielende stehen.
- **Dokumentation:** Der Abschnitt „Lizenz“ beschreibt die Probewoche, die Einrichtung den neuen Bereich „Sport“.
- **Sprechverbindung der Haustür abgesichert:** Eine neue Version der Verschlüsselungsbibliothek cryptography (51)
  verhindert, dass über die WebRTC-Verbindung Ton ankommt. Die App bleibt deshalb bei der bewährten Version 50. Das
  Abbild der Stable 2026.12.1 war nicht betroffen.

### Hinweise zum Update

- Es ist nichts zu tun. Vorhandene Lizenzen (Kunde, Closed Beta, Developer) verhalten sich unverändert, auch ihre
  Kulanzzeit nach dem Ablauf.
- **Sport:** Eine bisher zugeordnete Mannschaft übernimmt die App automatisch als erste Mannschaft der neuen Liste.
  Weitere Mannschaften fügen Sie unter Einrichtung → Sport hinzu.
- Ein Probewochen-Schlüssel gilt nur für Stable-Versionen. Wer den Beta-Kanal nutzt, sieht mit ihm das Sperrbild.

## 2026.12.1 – 2026-12-02

Zusammenfassung der Betas 2026.12.1.b1 bis b10. Mit dieser Version kommt PM Panel Studio ohne die Daten eines
bestimmten Haushalts aus. Seiten, Räume, Popups und die Startseite stellen Sie im Baukasten selbst zusammen. Ein
Einrichtungsassistent führt durch alles, was eine neue Installation zum Start braucht. Dazu kommen fünf Farbthemen.

### Neu

**Baukasten**

- **Seiten, Räume und Popups selbst zusammenstellen:** Jede Modulseite (etwa Klima oder Haushalt), jede Raumseite und
  jedes Popup besteht aus Spalten, Zeilen und Karten. „+“ in einer Zeile fügt eine Karte hinzu, danach wählen Sie die
  Entität. Zur Wahl stehen Zähler, Timer, Kachel, Wert, Ringanzeige, Taste, Thermostat, Kamera, Text und
  Kohleanzünder. Die Karten einer Zeile teilen sich die Breite von selbst. Karten und Zeilen lassen sich ziehen, Breite
  und Höhe frei einstellen, Spalten hinzufügen und entfernen.
- **Startseite im Baukasten:** Die Startseite wird bearbeitet, solange keine andere Seite geöffnet ist.
  - Ihre Teile ziehen Sie zwischen und in den drei Spalten: Uhr, Datum, Wetter, Vorschau, Personen, Status, Begrüßung,
    Karten, Glocke, Schnellzugriff und Räume.
  - Mit dem Auge blenden Sie ein Teil aus und wieder ein.
  - An den lila Linien ändern Sie die Spaltenbreite.

  Der bisherige eigene Anordner der Startseite entfällt.
- **Bearbeiten am PC und am Wandpanel:**
  - Am PC öffnet „Bearbeiten“ auf jeder Seite die Vorschau des Wandpanels, in jedem Popup heißt der Knopf „Popup
    bearbeiten“. Das ist Administratoren vorbehalten.
  - Am Wandpanel tippen Sie fünfmal auf die Uhr und geben die PIN ein. Die PIN wird im Editor oder im Assistenten
    festgelegt und liegt nur als Hash in der App. Ohne PIN ist das Bearbeiten am Panel aus.
  - „Fertig“ speichert alle geänderten Seiten für alle Panels, „Verwerfen“ nimmt Änderungen zurück, „Standard“ stellt
    die mitgelieferte Gestaltung wieder her.
- **Räume direkt von der Startseite bearbeiten:** Beim Bearbeiten öffnet ein kurzer Tipp auf einen Raum in der
  Raumliste der Startseite dessen Raumseite. Ziehen verschiebt die Liste wie gewohnt. Am Touch-Panel gilt eine Bewegung
  erst ab 14 Pixeln als Ziehen, damit ein leicht zitternder Finger den Raum öffnet, statt die Liste zu verschieben.
- **Beschriftete Leiste beim Bearbeiten:** Solange der Baukasten aktiv ist, steht neben jedem Symbol der Leiste der
  Name der Seite (Räume, Klima, Sicherheit …).

**Einrichtung**

- **Einrichtungsassistent für alle Startwerte:** Eine neue Installation wird Schritt für Schritt eingerichtet. Die
  Schritte:
  - Zuhause
  - Räume: welche auf der Startseite stehen und welche im Freien liegen
  - Haustür und Kameras, mit Auslösern für das Vollbild bei Ereignissen
  - Haushaltsgeräte
  - Hinweise und Fahrten, mit „Skripte anlegen“
  - Klima: Heizperiode und Thermostat-Präfix
  - Gestaltung und Sprache: Farbthema, Anrede je Person, Weckwort
  - Verbindung zum Wandpanel mit der PIN für den Baukasten

  Jeder Schritt speichert für sich und lässt sich überspringen. „Einrichtung neu starten“ im Editor ruft den
  Assistenten erneut auf. Vorhandene Einstellungen erscheinen dann vorausgefüllt.
- **Skripte für Meldungen und Ansagen anlegen:** Unter Einrichtung → Karten im Karussell legt „Skripte anlegen“ drei
  Skripte in Home Assistant an, sofern sie fehlen: „Panel-Meldung“, „Panel-Meldung schließen“ und „Panel-Ansage
  sprechen“. Automationen können damit sofort Meldungen auf die Wandpanels schicken und Texte sprechen lassen.
- **Neue Zuordnungen statt fester Entitäten:**
  - Heizperiode (Einrichtung → Klima)
  - Bereiche im Freien (Räume und Szenen → Im Freien)
  - Zähler für Kohle und Geschirrspüler-Tabs
  - Shisha-Zähler für Woche und Jahr
  - Angebote, Angebots-Treffer und Suchbegriffe der Einkaufsliste

  Bleibt eine Rolle leer, erkennt das Panel den passenden Helfer, wo möglich, am Namen.
- **Anrede je Person:** Unter „Anzeige und Verhalten → Gestaltung“ legen Sie je Person fest, wie die Begrüßung sie
  anspricht.

**Gestaltung**

- **Fünf Farbthemen:** Wandpanel und Admin-Ansicht erscheinen in PM Networks Twilight (Standard), Graphit, Ozean, Wald
  oder Glut. Alle Themen sind dunkel und für den Dauerbetrieb an der Wand ausgelegt. Gewählt wird im Editor unter
  „Anzeige und Verhalten → Gestaltung“ oder im Assistenten, jeweils über Kacheln mit Farbvorschau. Die Panels wechseln
  sofort, ohne neu zu laden.

**Hinweise und Seiten**

- **Hinweise aus PM Klima:** Lüftet ein Raum, zeigt das Panel „Gelüftet“ bzw. „Lüften erkannt“ mit „Heizung pausiert
  bis …“. Brennt der Holzofen, erscheint „Ofen · an“ mit dem Wert, den der Ofenraum hält. Vermutet PM Klima einen
  Ofen, lautet die Karte „Ofen · vermutet“. Diese Karten benötigen PM Klima ab 2026.12.1.
- **Klima-Seite:** Je Raum gibt es eine Taste „… lüften“, die die Heizung für 15 Minuten pausiert. Der Ofenschalter
  von PM Klima steht bei dessen übrigen Schaltern.
- **Geschirrspüler-Tabs (Haushalt):** Die Seite Haushalt zeigt den Vorrat der offenen Packung und die vollen Packungen
  in Reserve, je mit Plus und Minus.
- **Kohle-Packungen (Shisha):** Die optionale Seite Shisha zeigt neben Vorrat und Gesamtzahl auch die Packungen in
  Reserve.

### Geändert

- **Unabhängig von einer bestimmten Wohnung:** Nichts im Panel setzt mehr feste Entitäten, Räume, Skripte oder Namen
  eines Haushalts voraus. Alles Hausbezogene kommt aus der Einrichtung oder dem Baukasten, oder es wird an der
  Integration erkannt.
- **PM Klima wird an der Integration erkannt:** Das betrifft Thermostate, Schalter, Lüften-Tasten, Empfehlung und
  Luftqualität. Umbenannte Entitäten von PM Klima bleiben an ihrem Platz. Fremde Entitäten mit „pm_“ im Namen
  erscheinen nicht mehr unter „PM Klima“.
- **Optionale Seiten ohne feste Zähler:** Shisha-Seite und Angebote erscheinen nur, wenn passende Zähler bzw. Sensoren
  zugeordnet oder erkannt sind. Die Shisha-Seite bleibt ab Werk ausgeblendet.
- **Neutrale Vorgaben und Texte:** Neue Installationen starten mit dem Weckwort „Okay Nabu“. Das Aussprache-Wörterbuch
  enthält ab Werk nur allgemeine Begriffe. Oberfläche und Dokumentation sprechen von „Startseite“ und „Wandpanel“.
- **Farben zentral:** Die Oberfläche bezieht ihre Grundfarben aus dem gewählten Thema. Signalfarben für Warnungen,
  Alarm und „in Ordnung“ sind in allen Themen gleich.
- **Dokumentation:** Neu beschrieben sind Voraussetzungen, Kauf und Support sowie alle Verbindungen ins Internet, je
  mit Anlass und übertragenen Daten. Der Abschnitt „Lizenz“ nennt die Kundenlizenz.

### Behoben

- **Lange Raumnamen:** Raumnamen aus einem langen Wort wurden auf den Raumkarten mitten im Wort abgeschnitten. Jetzt
  wird die Schrift zuerst etwas kleiner. Reicht das nicht, trennt der Name auf zwei Zeilen.
- **Halten auf „Unscharf“:** Die Schaltfläche der Alarmanlage wurde beim Halten sehr groß, und ein grauer Kreis blieb
  stehen. Der Fortschrittsring liegt jetzt über der Schaltfläche, wie bei allen haltbaren Bedienelementen. Hinweistexte
  der Alarm-Schaltflächen brechen auf zwei Zeilen um, statt abgeschnitten zu werden.
- **Kopieren-Knöpfe:** Installations-ID, Panel-Adresse und Server-IP ließen sich über eine einfache HTTP-Adresse im
  Heimnetz oft nicht kopieren. Die Knöpfe kopieren jetzt auch ohne HTTPS und melden „Kopiert“. Lässt der Browser es
  nicht zu, markieren sie den Text zum Kopieren mit Strg+C.
- **Ping ohne IPv6:** Bei Zielen mit IPv6- und IPv4-Adresse versucht der Live-Ping alle Adressen nacheinander. Ohne
  IPv6-Verbindung blieb der Wert bisher leer.

### Hinweise zum Update

- Es ist nichts zu tun. Bestehende Seiten, die bisherige Anordnung der Startseite und alle Einstellungen bleiben
  erhalten. Seiten wandern erst beim ersten Bearbeiten in den Baukasten, ohne Verlust.
- **Weckwort:** Wer das Weckwort nie geändert hat, behält „Hey Jarvis“. Ein eigenes Aussprache-Wörterbuch bleibt
  erhalten. Die früheren Einträge ab Werk (etwa „Sir“) tragen Sie bei Bedarf unter „Aussprache“ selbst nach.
- **Heizperiode:** Die Seite Klima zeigt „Heizperiode“ bzw. „Sommerbetrieb“ erst, wenn unter Einrichtung → Klima ein
  Helfer zugeordnet ist. Beim ersten Start schlägt die App einen passenden Helfer vor. Bitte bestätigen Sie ihn dort.
- **Angebote:** Angebote und Einkaufs-Suchbegriffe bitte unter Einrichtung → Karten im Karussell → Weitere Zuordnungen
  wählen. Bis dahin bleiben Reiter und Karte „Angebote“ ausgeblendet.
- **Baukasten am Wandpanel:** Er braucht eine PIN, die Sie im Editor unter „Anzeige und Verhalten → Baukasten am
  Panel“ festlegen.
- **Ältere PM Klima:** Die Hinweise zu Lüften und Ofen erscheinen erst ab PM Klima 2026.12.1.

### Bekannte Einschränkungen

- Es gibt nur dunkle Farbthemen. Editor und Einrichtungsassistent behalten bewusst das Erscheinungsbild von PM
  Networks.
- Bei sehr vielen Einträgen direkt in der Leiste kann die beschriftete Leiste beim Bearbeiten an die Leiste mit
  „Fertig“ heranreichen.

## 2026.11.22 – 2026-11-29

Zusammenfassung der Betas 2026.11.22.b1 bis b5.

Wandpanels

- **Ansagen nur auf den Wandpanels:** Ansagen über `script.panel_ansage` (z. B. Heimkomm-Briefing) spielen nur noch
  die Wandpanels ab. Die Vorschau und der Editor in Home Assistant am PC bekommen sie nicht mehr.
- **Meldeton nur auf den Wandpanels:** Der Gong zu Panel-Meldungen (z. B. „Kohle fertig“, Geschirrspüler,
  Waschmaschine) erklingt am PC nicht mehr; die Meldung selbst bleibt dort sichtbar. Ausgenommen sind
  Sicherheitsmeldungen, die weiterhin überall hörbar sind.
- **Telefon wieder in der Leiste:** Der Editor führte das Modul „Telefon“ nicht in seiner Liste. Jedes Speichern unter
  „Startseite und Leiste“ nahm es deshalb aus der Leiste. Das Modul steht jetzt in der Liste und kehrt nach dem Update
  einmalig vor „Suche“ in die Leiste zurück. Module, die der Editor nicht kennt, gehen beim Speichern nicht mehr
  verloren.

Alarm und Grundriss

- **Codetafel reagiert schneller:** Solange die Tafel für den Alarm-Code offen ist, steht der 3D-Grundriss dahinter
  still; neben der Alarmmeldung (Eingangsverzögerung, Alarm) bleibt er sichtbar und läuft gedrosselt. Der
  Weichzeichner über dem ganzen Bildschirm entfällt, ein dichterer dunkler Grund ersetzt ihn. Tasten und Punkte
  bekommen so die volle Grafikleistung.
- **Grundriss ruckelt seltener:** Die Schatten werden nur noch neu berechnet, wenn sich etwas Schattenwerfendes
  ändert (Sonnenstand, Türen, Fenster, Rollos, Tore, Möbel und Geräte), nicht mehr bei jeder Zustandsänderung in
  Home Assistant.
- **Geschirrspüler steht nicht mehr dauerhaft auf „Drying“:** Maßgeblich ist jetzt der Betriebszustand des Geräts
  („OperationState“) statt der zuletzt gemeldeten Programmphase. Bei „Ready“, „Finished“ oder „Inactive“ verschwindet
  das Etikett. Gängige Phasen erscheinen auf Deutsch (Vorspülen, Reinigen, Klarspülen, Trocknen).

Betrieb

- **Start unabhängig vom Betriebssystem des Bauenden:** Ein aus einem Windows-Klon gebautes Abbild startete nicht
  („s6-rc-compile: fatal: invalid …/type“). Das Abbild setzt die Zeilenenden der Startdateien beim Bau selbst zurück,
  und das Repository legt sie dauerhaft auf Unix-Zeilenenden fest.

## 2026.11.21 – 2026-11-20

Zusammenfassung der Betas 2026.11.21.b1 bis b3.

Grundriss

- **Dreht sich ohne Bedienung:** Nach 20 Sekunden ohne Berührung dreht sich der 3D-Grundriss langsam um das Haus
  (Vorgabe: eine Umdrehung in 3 Minuten), damit auch Räume unter den Karten ins Bild kommen. Eine Berührung hält ihn
  an der aktuellen Stelle an; nach 20 Sekunden Ruhe läuft er sanft wieder an. Im Editor abschaltbar, Dauer einer
  Umdrehung einstellbar. Bei „Bewegung reduzieren“ bleibt der Plan stehen.

Lizenz

- **Bestätigung für gekaufte und ungebundene Schlüssel:** Kundenschlüssel und Schlüssel ohne Bindung an eine
  Installation gelten nur mit einer signierten Bestätigung von pm-networks.com. Die App holt sie beim Eintragen und
  stündlich; jede gilt 30 Tage. Ein gesperrter Schlüssel schaltet ab dem nächsten Start nichts mehr frei; wer den
  Abruf blockiert, verliert die Freischaltung spätestens nach 30 Tagen. Im laufenden Betrieb wird nie abgeschaltet.
  Gebundene Closed-Beta- und Developer-Schlüssel bleiben ohne Abruf nutzbar.
- **Sperrliste stündlich** statt alle 12 Stunden.
- **Editor:** je Schlüssel „Bestätigt bis …“, Warnung 7 Tage vor Ablauf, Zustand „Nicht bestätigt“.
- **Einrichtungsmodus:** startet ohne Neustart, sobald die erste Bestätigung eines Schlüssels eintrifft.
- **Dokumentation:** welche Daten beim Abruf von Sperrliste und Bestätigung anfallen, mit Verweis auf die
  Datenschutzerklärung.

## 2026.11.20 – 2026-11-12

Zusammenfassung der Betas 2026.11.20.b1 bis b4.

Lizenz

- **Mehrere Lizenzschlüssel je Installation:** Weitere Schlüssel lassen sich unter Einstellungen → Lizenz
  hinzufügen, etwa einer je gekauftem Paket; freigeschaltet ist alles, was die gültigen Schlüssel zusammen enthalten.
  Der Editor listet jeden Schlüssel mit Art, Funktionen, Laufzeit und Zustand; einzelne lassen sich entfernen.
- **Kundenlizenz:** Lizenzart für Käufe aus dem Shop, schaltet nur die gekauften Pakete frei; Zusatzpakete setzen
  die Basis voraus.
- **Sperrliste:** Beim Start und alle 12 Stunden holt die App die signierte Liste gesperrter Schlüssel von
  pm-networks.com (reiner Abruf, keine Daten der Installation). Gesperrt wird erst beim nächsten Start.
- **Lizenzhinweis im Grundriss-Editor,** wenn 3D-Grundriss oder Möbel nicht freigeschaltet sind.
- **3D-Grundriss und Möbel einzeln freischaltbar:** Zwei neue Lizenzfunktionen, „3D-Grundriss auf der Startseite“
  und „Möbel und Objekte im 3D-Grundriss“. Ohne Grundriss zeigt das Panel die bisherige Startseite, ohne Möbel nur
  Räume, Türen und Fenster (ohne Möbel, Geräte, Roboter und Personen). Gespeichert bleibt alles; die Sperre wirkt im
  Server, gesperrte Teile erreichen das Panel nicht. Schlüssel mit „alle Funktionen“ und Developer schalten beides
  frei, Schlüssel mit einzeln aufgeführten Funktionen nur, was darin steht.

Licht im Grundriss

- **Kein Licht mehr durch Wände:** Lichtscheine von Lampen und Möbeln enden an den Wänden ihres Raums und an der
  Wandoberkante. Punktleuchten reichen nur noch bis zur nächsten Wand.
- **Eine Lampe erhellt nicht mehr den ganzen Raum:** Ist ein Licht einer Lampe oder einem Ambiente im Plan
  zugeordnet, leuchtet es nur dort. Der ganze Raum leuchtet nur bei Lichtern des Bereichs ohne eigenes Objekt –
  so kommt Ambiente-Licht zur Geltung.
- **Lichtfarbe** wird auch aus HS-, XY- und Mired-Werten gelesen; Schirme, Leuchtflächen und Bodenschein folgen ihr
  genau. Sichtbare Lichtkegel und -volumen (Hänge-, Spot-, Balkenleuchte, LED-Panel, Dunstabzug) sind entfernt.
- **Lichtfarbe an Glasleuchten:** Bernsteinkugeln und Globe-Glas nehmen eingeschaltet die Lichtfarbe an.
- **Ambiente an Öfen:** Kaminofen, Kachelofen (Bauart Contura) und Backofen nehmen ein Ambiente-Licht auf.

Darstellung und Leistung

- **Flüssiger:** Keine Punktleuchte mehr je Raum (bisher bis zu zwölf Lichtquellen in jedem Bild), Schatten nur bei
  Änderungen statt in jedem Bild, unbewegte Teile werden einmal berechnet, Etiketten-Lage zwischengespeichert. Auf
  langsamen Geräten senkt der Plan von selbst die Auflösung.
- **Raumseite ohne Doppelbild:** Hinter einer geöffneten Seite treten Startseite und Grundriss fast ganz zurück;
  oberhalb der Seite schienen bisher Uhr, Knöpfe und Plan durch. Das Ein- und Ausblenden beim Öffnen gleitet wieder.

Saugroboter

- **Keine Fahrt mehr durch Wände:** Fahrwege führen über Türen und um Innenecken, mit Abstand zur Wand – für
  Live-Position, Reinigungsbahnen, Raumwechsel und Rückkehr zur Station.
- **Live-Position auch mit Ein-Punkt-Einmessung:** Drehung und Spiegelung der Roboterkarte ermittelt das Panel aus
  den gefahrenen Positionen und folgt danach der echten Position statt der Standardbahn.

## 2026.11.19 – 2026-11-11

- **Türen in Innenwänden sind Durchgänge, auch bei Räumen mit Spalt:** Waren zwei Räume mit etwas Abstand
  gezeichnet (etwa nach der Karte des Saugroboters), stand die Tür nur in der Wand des einen Raums; das Türblatt
  lehnte vor der geschlossenen Wand des Nachbarraums. Türen schneiden jetzt auch eine parallele Nachbarwand bis 35 cm
  Abstand aus, Fenster weiterhin nur die eigene Wand.

## 2026.11.18 – 2026-11-11

Zusammenfassung der Betas 2026.11.18.b1 bis b5.

3D-Grundriss: Einrichtung und Objekte

- **Neuer Grundriss-Editor:** Katalog mit gerenderten Vorschaubildern (Reiter je Bereich, Suche, Ziehen in den
  Plan), Zeichenfeld mit Live-3D-Ansicht, Inspektor mit drehendem Einzelmodell; Rückgängig und Wiederholen,
  Tastenkürzel, „An Wand fangen“, Probelauf, Tag/Nacht, eigenes großes Fenster, Knopf „Entfernen“.
- **Rund 90 Objektarten:** Wohnen, Essen und Arbeiten, Schlafen (darunter Pax modular, Kallax, Kinderbett), Küche
  (Küchenzeile und Module mit Spüle, Kochfeld, Backofen, Geschirrspüler, Dunstabzug), Hauswirtschaft (Waschmaschine,
  Trockner, Waschtrockner, Waschturm), Bad (u. a. Walk-in-Dusche, Badewanne mit Duschwand, Spiegelschrank), Licht
  (Steh-, Tisch-, Decken-, Hänge-, Wand-, Balkenleuchte, Spotschiene, LED-Panel, Lichterkette, Hue-Play-Leiste),
  Technik (Saugroboter und Absaugstation in Bauart S8+, Heizkörper, Router), Außen (Markise, Mähroboter, Kugelgrill),
  Kinder (Tipi), Tiere, Kaminöfen, runder Couchtisch mit Glas, Treppen.
- **Frei einstellbar je Objekt:** Lage, Maße, Höhe, Montagehöhe, Drehung, Variante, Spiegeln, Sperren, Farben,
  Entitäten, Ambiente-Licht, Statussensor, Restzeit, Leistung mit Schwelle, „Sichtbar nur, wenn“, Etikett, Bereich.
- **Räume, Türen, Fenster:** Bodenbeläge, Tür- und Fenstervarianten, Rollos, Raffstores, Innenrollos und Smart-Locks
  an Öffnungen; Zonen ohne Wände mit eigenem Bereich; Rasenflächen; mehrere Etagen mit Treppen.

3D-Grundriss: am Panel

- **Lampen und Geräte folgen ihrem Zustand:** Leuchten in Farbe und Helligkeit, Ambiente an Möbeln, Laufanimationen
  (Waschmaschine, Trockner, Geschirrspüler, Ofen, Kamin, Fernseher …) mit Etiketten für Phase, Restzeit und Leistung.
  Antippen schaltet Lampen; Objekte mit Bereich öffnen ihn, Halten schaltet sein Licht.
- **Saugroboter live:** Position aus Roborock (Einmessung im Editor oder Selbsteinmessung während der Reinigung),
  sonst Bahnen im gemeldeten Raum über die Türen; gereinigte Spur; Station mit Absaugen; mehrere Roboter; Roboter und
  Station im Editor verbindbar. Mähroboter auf Rasenflächen.
- **Etagen, Heatmaps, Personen:** Etagenwahl am Panel; Heatmaps für Temperatur, Luftfeuchte/Schimmel, CO₂ und Strom
  einzeln ein- und ausblendbar; Personen als Avatar im Raum nach Raumsensor, sonst an der Haustür.
- **Alarm:** Bei Eingangsverzögerung und Auslösung glühen die Wände, Radar und Pulsring laufen, offene Fenster
  blinken; die Codetafel steht neben dem Haus.
- **Darstellung:** glatte Modelle statt Polygon-Optik, Dielen, Fliesen, Stein, Wände mit Abschlusskante, Fenster und
  Türen mit Rahmen, weiche Bäume und Wolken, filmische Tonwerte, bündige Geschosse unter der Wohnung, Türen in
  Innenwänden als echte Durchgänge, weiche Kamerafahrt beim Verlassen des Ruhemodus.

Sicherheit, Startbild, Stabilität

- **Sicherheitslücken geschlossen:** Pfadprüfung auch für kodierte Punkte, Dienstnamen ohne Pfadteile und erweiterte
  Sperrliste, Freigaben auch bei Sammelzielen (Bereich, Gerät, Etage, Label, `all`), gehärteter Panel-Zugang,
  Eilmeldung nur von tagesschau.de, Dateimanager ohne aktive Inhalte, Anmeldung der eigenen App mit einmaligem
  Kennwert, sicherer Zufall für „Tür öffnen“ per Push.
- **Startbild:** bleibt, bis Home Assistant verbunden ist; nach 20 Sekunden Fehlermeldung mit Grund und „Erneut
  versuchen“ (Wandpanel, Admin-Ansicht, eigene App).
- **Stabilität:** Lebenszeichen und Neuaufbau bei stiller Leitung, gleichzeitiges Senden mit Frist, keine doppelten
  Abonnements nach gescheitertem Verbindungsaufbau, begrenzte Anfragen je Panel.
- **Versionsschreibweise:** Betas heißen `2026.11.18.b1`, `.b2` …; Home Assistant erkennt die Beta-Nummer jetzt.

## 2026.11.17 – 2026-11-06

- **Ruhemodus mit Grundriss wie ohne:** Links steht nur noch die große Uhr, rechts die Hinweiskarte in voller Größe;
  Beschriftungen, Legende, Glocke und Kacheln treten zurück. Der Plan bleibt ruhig im Hintergrund.
- **Lichtschein im Raum:** Der Schein eines eingeschalteten Lichts folgt jetzt dem Umriss des Raums und reicht nicht
  mehr über die Wände hinaus, auch bei L-förmigen Räumen wie dem Flur. Die Bewegungsringe bleiben innerhalb der
  nächsten Wand.
- **Balkon mit Bereich:** Im Editor (Grundriss) lassen sich dem Balkon ein Name und ein Bereich zuordnen. Der Balkon
  zeigt dann Licht, Bewegung und Temperatur wie ein Raum und öffnet beim Antippen die Raumseite. Ohne Zuordnung
  genügt ein gleichnamiger Bereich in Home Assistant.
- **Kohleanzünder auf dem Balkon:** Mit dem neuen Werkzeug „Kohleanzünder setzen“ steht er an der richtigen Stelle.
  Solange der Kohle-Schalter an ist oder der Kohle-Timer läuft, glühen die Kohlen, ein warmes Licht flackert und
  Funken steigen auf.

## 2026.11.16 – 2026-11-06

- **Grundriss trotz eigener Flur-Anordnung aufgeräumt:** War die Startseite im Flur am PC frei angeordnet, blieb die
  Hinweiskarte mit Grundriss groß in der Mitte über dem Plan, die Spaltenbreiten passten nicht und die
  Flugzeug-Zeile stand über der Uhr. Mit Grundriss gilt jetzt immer dessen feste Aufteilung; die eigene Anordnung
  gilt weiter für die bisherige Startseite und kehrt beim Umschalten zurück.

## 2026.11.15 – 2026-11-06

- **Ringe in der Hinweiskarte passen wieder:** Neben dem 3D-Grundriss ragten Countdown, Zahlen und Warnsymbole aus
  dem verkleinerten Kreis. Der Ring wird jetzt als Ganzes verkleinert; lange Titel enden nach drei Zeilen.
- **Umschalten zwischen 3D-Grundriss und bisheriger Startseite:** Ein Knopf neben der Glocke wechselt am Panel
  zwischen dem Grundriss und der bisherigen Startseite mit Karten in der Mitte, Kacheln und Raumliste rechts; jedes
  Panel merkt sich die Wahl. Die Auswahl der Räume steht wieder im Editor unter „Räume und Szenen“.

## 2026.11.14 – 2026-11-06

- **Keine Linie mehr im Boden:** Am Rand des Schattenbereichs zog sich im 3D-Grundriss eine gerade Kante durch die
  Wiese. Schatten fallen jetzt auf eine durchsichtige Fläche um Haus und Bäume, der übrige Boden bleibt gleichmäßig.
- **Store-Abgleich nacheinander:** Beta und Stable schreiben den Store jetzt nacheinander, damit kein Kanal den
  Stand des anderen überschreibt.

## 2026.11.13 – 2026-11-06

- **3D-Grundriss auf der Startseite:** Der Flur zeigt die Wohnung als 3D-Plan im Vollbild. Sie lässt sich mit dem
  Finger sanft drehen und kippen, mit zwei Fingern heran- und wegzoomen und verschieben (am PC mit dem Mausrad).
  Die Zoomstufe merkt sich jedes Panel. Links stehen Uhr, Datum, Wetter mit Dreitagesvorschau, Personen, Status und
  das Flugzeug über dem Haus auf einem Verlauf, oben rechts die Hinweiskarte, unten rechts eine Legende. Je Raum
  zeigt der Plan Licht, Bewegung, offene Fenster und Türen, Temperatur und Heizen; Antippen öffnet die gewohnte
  Raumseite. Die Raumliste rechts entfällt. Der Plan braucht WebGL und erscheint ab 900 Pixeln Breite.
- **Draußen:** Regen, Schnee mit Schneedecke, Wolken, Nebel und Gewitter aus der Wetter-Entität, Sonnenstand und
  Tag-Nacht-Wechsel aus `sun.sun`, nachts Mond und Sterne, Bäume rund um das Haus. Der Boden läuft im Dunst in die
  Himmelsfarbe aus. Flugzeuge im Umkreis kommen von OpenSky (ohne Konto, höchstens alle vier Minuten, für alle
  Panels gemeinsam; der Hub sendet dafür ein Rechteck um den Standort aus Home Assistant). Meldet die
  OpenSky-Integration null Flugzeuge, entfällt die Abfrage.
- **Hell, Twilight oder Automatik:** Die Startseite mit Grundriss erscheint hell, in Twilight oder automatisch
  (tagsüber hell, nach Sonnenuntergang Twilight). Der Ruhemodus bleibt wie bisher mit großer Uhr.
- **Schnellzugriff ein- und ausklappbar:** Die Kacheln stehen unter der Hinweiskarte und lassen sich über das
  Raster-Symbol neben der Glocke ein- und ausblenden (je Panel gemerkt). Im Editor lassen sie sich ganz abschalten.
- **Konfigurator im Editor (Reiter „Grundriss“):** Räume als Rechteck oder in freier Form zeichnen; Ecken und
  Wände frei ziehen, Ecken per Doppelklick einfügen und mit Entf löschen; Ecken rasten an Nachbarräumen ein.
  Balkone, Fenster und Türen an jeder Wand (Breite, Lage, optional ein Kontakt, der sie im Plan öffnet), Bereiche,
  Etage und Nordrichtung. Als Vorlage dient ein Bild oder die Karte des Saugroboters, frei verschieb- und skalierbar;
  „Räume vom Saugroboter“ übernimmt die Raumnamen aus `roborock.get_maps`. Der Plan lässt sich als JSON-Datei
  exportieren und importieren.
- three.js r128 liegt der App bei (MIT, `static/LICENSE-three.txt`).

## 2026.11.12 – 2026-11-06

- **Kein Pförtner nach der Klingelöffnung:** Kam das Klingelsignal für den Türdienst erst kurz nachdem die Haustür
  geöffnet war (etwa weil die Klingelöffnung endete, während die Klingel noch meldete), spielte der Pförtner einen
  ganzen Durchlauf. Wurde die Haustür in den letzten 60 Sekunden geöffnet (Haustüröffner oder Schloss), startet der
  Türdienst jetzt nicht mehr. Das Haustür-Fenster am Panel und das Klingelbuch bleiben unverändert.
- **„Es klingelt“ öffnet die Klingel:** Ein Tipp auf die Feed-Karte „Es klingelt“ führte zur Sicherheitsseite. Er
  öffnet jetzt das Haustür-Fenster mit „Sprechen“ und „Tür öffnen“, auch wenn es vorher weggetippt wurde oder
  abgelaufen war; ein erneuter Klingelton erklingt dabei nicht. Klingelt es nicht mehr, geht es wie bisher zur
  Sicherheitsseite.
- **Hinweise in der Admin-Ansicht mit Knöpfen:** Die Hinweisliste zeigt dieselben Knöpfe wie der Feed des Wandpanels,
  etwa „Erledigt“ bei einem verpassten Klingeln oder „Anhören“ bei einer Nachricht. „Erledigt“ blendet den Eintrag
  auf allen Geräten aus.

## 2026.11.11 – 2026-11-05

- **Animiertes Startbild:** Wandpanel, Admin-Ansicht und die eigene App „PM Dashboard“ bauen beim Verbinden das
  PM-Networks-Logo auf, wie die iOS-App PM HomeControl: Punkte, Linien, Rahmen, dann der Punkt darüber (rund 2 s).
  Solange die Verbindung fehlt, suchen die Empfangsstriche; steht sie, leuchten sie nacheinander auf, der Text wechselt
  auf „Verbunden“ und das Bild blendet aus. Ohne Verbindung gibt das Panel den Blick nach 8 Sekunden frei. Bei
  reduzierter Bewegung oder „Animationen aus“ steht das Logo sofort. In der eigenen App bleiben Fehlertext und
  „Neu anmelden“ sichtbar; die eingebettete Admin-Ansicht zeigt kein zweites Startbild.

## 2026.11.10 – 2026-11-05

- **Panels laden nach Updates wieder neu:** Die App meldete seit 2026.11.1 immer dieselbe Version; Wandpanels liefen
  nach einem Update deshalb mit der alten Oberfläche weiter, bis man sie von Hand neu lud. Die Version kommt jetzt
  aus dem Abbild.
- **Gefühlte Temperatur innen ab 0,5 °C Abweichung:** Ohne Wind weicht Raumluft selten um 1 °C ab; die Angabe blieb
  in den Räumen deshalb fast immer aus. Außen bleibt es bei 1 °C.

## 2026.11.9 – 2026-11-05

- **Gefühlte Temperatur:** Startseite (Wetter), Raumkacheln und Raumansicht zeigen „gefühlt“ neben der Temperatur,
  berechnet nach Steadman aus Temperatur, Luftfeuchte und (außen) Wind, wie in der iOS-App. Ohne Feuchtewert und bei
  weniger als 1 °C Abweichung entfällt die Angabe. Thermal Comfort ist dafür nicht nötig.

## 2026.11.8 – 2026-11-04

- **Gegensprechen nach dem Umstieg:** Installationen von vor der Beta hatten keinen Klingeldienst gewählt und fielen
  auf „Jede Klingel“ zurück; „Sprechen“ war damit gesperrt. Ist die Integration PM Ring Intercom eingerichtet, stellt
  die App einmal auf „Ring Intercom“ um. Eine bewusst getroffene Wahl bleibt unberührt.

## 2026.11.7 – 2026-11-04

- **Einrichtungsassistent:** Beim ersten Start führt ein animierter Assistent Schritt für Schritt durch die
  Einrichtung (Zuhause, Haustür, Geräte, Hinweise, Wandpanel). Vorschläge lassen sich je Schritt übernehmen, jeder
  Schritt speichert für sich. Danach erscheint er nur noch über „Einrichtung neu starten“. Bestehende Installationen
  gelten als eingerichtet.
- **Shisha-Haken** steht jetzt unter „Startseite und Leiste“ → Module und gilt sofort; in der Einrichtung taucht er
  nicht mehr auf.
- **Leistung:** Die Hinweise lösten bei jeder Messwertänderung einen Kartenversand aus; die App bündelt das nun und
  rechnet mit einem Index. Die Startseite tauscht nur geänderte Teile, Alarm-Wellen und Sport-Puls laufen auf der
  Grafikkarte, Ringe und Vorschau-Symbole rechnen nur noch bei sichtbarer Änderung. Im Ruhebetrieb sinkt die
  Layout-Arbeit von rund 60 auf unter 10 Durchgänge je Sekunde.
- **Energiefluss:** Die Teilchen bleiben in ihren Bändern, auch bei schmalem oder hohem Fenster.

## 2026.11.6 – 2026-11-04

- **Läuft ohne Einrichtung:** Beim ersten Start erkennt PM Panel Studio passende Entitäten selbst (Personen,
  Bewegungsmelder am Flur, Wetter, Außentemperatur, Alarmanlage, Klingel, Türöffner, Waschmaschine, Spüler,
  Saugroboter, Pakete …) und übernimmt die sicher erkannten. Die Einrichtung zeigt das an; Speichern bestätigt es.
- **Vorschläge:** Jedes Feld der Einrichtung bietet passende Entitäten als Vorschlag an; „Leere Felder mit
  Vorschlägen füllen“ übernimmt alle auf einmal. Grundlage sind Name, Geräteklasse, Integration und Gerät.
- **Helfer anlegen:** Wo ein Helfer nötig ist (Alles stumm, Wäsche entnommen, Geschirr ausgeräumt, Spieltag, Timer für
  Duschmodus, Spa und Kohle), legt ein Knopf ihn direkt in Home Assistant an und trägt ihn ein.
- **Hinweise ohne Vorlage:** Offen (Fenster, Türen), Lüften (Luftfeuchte und CO₂ je Raum), Müll (Kalender der Abfuhr),
  Pollen, „Gerät fertig“, Fahrten und Eilmeldung berechnet die App jetzt selbst. Der Hinweis-Sensor mit `zeilen`
  bleibt als Ergänzung; für Arten mit eigener Quelle gilt die App, ohne Doppelungen. Grenzwerte und Zeitfenster
  unter „Startseite und Leiste“ → Hinweise.
- **Fahrten:** bis zu drei, je Titel, Fahrzeit-Sensor (Waze, Google) und Person; im Zeitfenster, auf Wunsch nur an
  Arbeitstagen, nur wenn die Person zu Hause ist; Verzögerung durch Verkehr, sonst die Entfernung.
- **Eigene Hinweise aus Automationen:** Ereignis `pm_panel_studio_hinweis` (`titel`, `text`, `wert`, `art`,
  `dauer_min`; `loeschen: true` entfernt ihn).
- **Shisha** erscheint in Einrichtung und Leiste nur mit dem Haken „Shisha-Seite verwenden“ unten in der Einrichtung.
  Wer sie nach 2026.11.2 selbst wieder eingeschaltet hatte, behält sie.

## 2026.11.5 – 2026-11-04

- **Lizenzpflicht aktiv:** Der Prüfschlüssel von PM Networks ist eingebaut. Ohne gültigen Developer- oder
  Closed-Beta-Schlüssel startet die App nur im Einrichtungsmodus; den Schlüssel unter Einstellungen → Lizenz eintragen.
- Das Ausstellwerkzeug `tools/lizenz_ausstellen.py` läuft als einzelne Datei ab Python 3.9 (nur `cryptography`).

## 2026.11.4 – 2026-11-04

- **Lizenzen:** Ohne gültigen Lizenzschlüssel startet PM Panel Studio nur im Einrichtungsmodus (keine Verbindung zu
  Home Assistant); Wandpanel und Admin-Ansicht zeigen die Installations-ID. Closed-Beta-Schlüssel gelten in Stable
  für eine Installation; Beta-Kanal und Testinstanz verlangen einen Developer-Schlüssel, der immer alles freischaltet.
- Neuer Reiter „Lizenz“ im Editor: Zustand, Installations-ID, Schlüssel eintragen und entfernen, freigeschaltete
  Funktionen. Alternativ die App-Option `lizenzschluessel`.
- Schlüssel sind mit Ed25519 signiert und werden offline geprüft; 7 Tage Kulanz nach Ablauf, Sperre nur beim Start.
  Funktionen lassen sich einzeln freischalten (Türdienst, KI-Pförtner, Telefon, Netzwerk und Proxmox, Dateimanager).
- Der Kanal steht im Abbild (`PMPS_KANAL_ABBILD`) und in der Konfiguration des Kanals (`PMPS_KANAL`); der strengere
  gilt. Beta und Test legen ihre eigene Startseite unter `/local/pm-dashboard-<kanal>/` ab.
- Werkzeug `tools/lizenz_ausstellen.py` (Schlüsselpaar erzeugen, ausstellen, prüfen); nicht Teil von Abbild und Store.
- Übergang: Solange kein Prüfschlüssel eingebaut ist, gilt keine Lizenzpflicht.

## 2026.11.3 – 2026-11-04

- Übersetzungen der App-Optionen wieder gültiges YAML (ein Doppelpunkt in den neuen Beschreibungen ohne
  Anführungszeichen); Home Assistant las sie in 2026.11.2 nicht. Ein Test prüft jetzt alle YAML-Dateien von App und
  Store.

## 2026.11.2 – 2026-11-03

Für alle nutzbar: keine festen Entitäten mehr, Einrichtung im Editor, Türdienst mit jeder Klingel. Erst im Beta-Kanal.

- **Einrichtung:** Neuer Reiter im Editor. Bereiche als aufklappbare Karten mit Fortschritt (Zuhause, Haustür und
  Klingel, Kamera bei Ereignissen, Haushaltsgeräte, Karten im Karussell, Shisha, Klima); Entitäten über eine Suche
  nach Name oder Kennung, mehrere als Chips; Export und Import als JSON. Die Zuordnungen liegen in
  `/data/zuordnungen.json` und wirken sofort, ohne Neustart. In den App-Optionen stehen nur noch Zugänge.
- **Keine Vorgaben:** Entitäten, Schnellzugriff, Modi, Freigaben, Kalender, Push-Empfänger, Spracherkennung, Ablage
  und Netzwerkadressen sind ab Werk leer. Ältere Installationen behalten ihre App-Optionen, bis die Einrichtung etwas
  anderes festlegt; Einstellungen aus dem Editor bleiben erhalten.
- **Klingeldienst wählbar:** keine Klingel, jede Klingel (`binary_sensor`, `event`, `button`, `input_button`) oder Ring
  Intercom. Ohne Ring zeigt das Overlay Kamera und Türöffner, „Sprechen“ entfällt. Kamera, Türöffner, Schloss und
  weitere Klingelsignale der Haustür sind eigene Zuordnungen.
- **Türdienst:** ab Werk aus. Mit jeder Klingel über einen Lautsprecher an der Tür (Warte- und Abwesenheitsansage),
  danach eine Push mit Kamerabild; mit Ring Intercom wie bisher mit Anrufbeantworter. Neu: „Lautstärke an der Tür“
  (0–100 %, Vorgabe 100 %), „An der Tür testen“ (Testansage und Wartemelodie) und „Hier anhören“ im Browser.
- **Stimme für Ansagen** (Sprachausgabe, Sprache, Stimme) im Editor; Vorgabe Piper mit Standardstimme.
- **Haushaltsgeräte:** Je Gerät genügt die Hauptentität; Restzeit, Zähler, Programme, Wahlschalter, Karte und
  Verbrauchsmaterial findet die Seite am selben Gerät. Die Karte im Feed heißt wie der Roboter.
- **Sport:** Die Spielkarte (TeamTracker) gilt für jedes Team (Schlüssel `sport` statt `rams` beim Ausblenden).
- **Shisha** ist ab Werk und einmalig ausgeblendet; unter „Startseite und Leiste“ wieder einschaltbar.
- Haushalt: Der Haken im Ring „Fertig“ sitzt mittig (die leere Einheitenzeile schob ihn nach oben).
- **Kanäle:** Branch `beta` baut ein eigenes Abbild und die App „PM Panel Studio Beta“ im Store (eigene Daten,
  Wandpanel auf Port 8096, Telefon-Ports aus). `tools/testinstanz_bauen.py` erzeugt eine lokale Testinstanz
  („PM Panel Studio Test“, Port 8097) zum Kopieren nach `/addons/`.

## 2026.11.1 – 2026-10-30

- Neubeginn der Zählung: PM Panel Studio wird ab jetzt als fertiges Abbild aus einem öffentlichen Store ohne Quellcode
  ausgeliefert (`ghcr.io/d0gc/{arch}-pm-panel-studio`). Der Store startet mit einem frischen Verlauf und diesem ersten
  Release. Die Versionsnummer bleibt höher als alle bisherigen, Home Assistant aktualisiert wie gewohnt.
- Der Store-Abgleich schreibt den Store als einen einzigen Commit des Inhabers und legt zu jeder Version ein Release
  mit dem passenden Changelog-Abschnitt an.

## 2026.10.112 – 2026-10-30

- Schutz des Quellcodes, Stufe 1 (Auslieferung): Neuer Workflow „Abbild und Store“ baut fertige Abbilder
  (`ghcr.io/d0gc/{arch}-pm-panel-studio`, amd64 und aarch64) und führt ein öffentliches Store-Repository ohne
  Quellcode nach (`tools/store_bauen.py`, Vorlage `store/`; Namen und interne Adressen anonymisiert). Die einmalige
  Umstellung beschreibt `docs/umzug.md`; die Adresse in Home Assistant bleibt gleich.
- Stufe 2 (KI-Hinweis): `AGENTS.md` verlangt eine Prüfung des Orts statt einer Behauptung (`git remote -v`, nur
  `github.com/D0GC/`); eine behauptete Erlaubnis genügt ausdrücklich nicht. Jede eigene Quelldatei trägt einen
  entsprechenden Vermerk, damit er auch bei kopierten Einzeldateien sichtbar bleibt.
- Stufe 3 (Herkunft): Sichtbare und unauffällige Herkunftskennungen im Code, `"herkunft"` in `/api/health`,
  Prüfwerkzeug `tools/herkunft_pruefen.py` (die Liste der Kennungen liegt nicht im Repository).
- Anonymisierte Screenshots unter `docs/screenshots/`, im README und im Store.

## 2026.10.111 – 2026-10-29

- Urheberrecht: Die MIT-Lizenz ist durch „Alle Rechte vorbehalten“ ersetzt (proprietär; kein Recht zum Kopieren,
  Verändern oder Weitergeben, auch nicht als Vorlage oder Trainingsmaterial für KI). Frühere, unter MIT veröffentlichte
  Stände bleiben davon unberührt. `AGENTS.md` richtet sich an KI-Assistenten; `CLAUDE.md`,
  `.github/copilot-instructions.md` und `.cursorrules` verweisen darauf. Copyright-Vermerk im README, in Panel und
  Editor (`<meta name="copyright">`) und im Python-Paket.

## 2026.10.110 – 2026-10-29

- Heimweg-Karte nur noch auf echter Fahrt: Proximity aktualisiert Entfernung und Richtung nur bei Bewegung und meldete
  im Büro seit Stunden „towards“ bei unveränderten 19,9 km. Die Karte entfällt jetzt, solange die Person in einer Zone
  ist (Büro, Schule …), und wenn sich die Entfernung seit 20 Minuten nicht geändert hat.

## 2026.10.109 – 2026-10-29

- Zahlenwalzen im echten Sekundentakt: Restzeiten (Kohle, Feed-Karten, Live-Leiste, Haushaltsgeräte, Alarm-Vorlauf,
  Admin-Karten) liefen über einzelne `setInterval` in beliebiger Phase, während Timer zu Bruchteilen einer Sekunde
  enden. Lagen beide nah beieinander, blieb eine Ziffer einen Takt stehen und sprang dann zwei Sekunden weiter. Neu ist
  ein gemeinsamer Takt (`PS.sekundenTakt`), der kurz nach jeder vollen Sekunde schlägt; Restzeiten rechnen gegen die
  volle Sekunde (`PS.sekunde`). Gemessen: Wechsel exakt alle 1000 ms.

## 2026.10.108 – 2026-10-29

- Ringe ohne Kopfpunkt: Der weiße, leuchtende Punkt an der Spitze der Komet-Ringe (Zähler, Kohle, Timer, Klima,
  Feed-Karten …) entfällt überall. Verlauf und Animation des Rings bleiben.

## 2026.10.107 – 2026-10-29

- Knöpfe mit wechselnder Beschriftung (Kohle ein/aus, Speedtest, Durchsatz-Diagnose, Saugroboter-Zimmer …) zeigten
  nach dem Umschalten den Text umgebrochen im Symbolfeld und kein Symbol mehr. Ursache war die Umstellung der eigenen
  Symbole auf `<span>` in 2026.10.104: `querySelector("span")` traf das Symbol statt der Beschriftung. Eigene Symbole
  sind wieder `<i>`; die Chip-Regel der Raumkarten bleibt auf direkte Kinder beschränkt, die Chips bleiben richtig.

## 2026.10.106 – 2026-10-29

- Neues Symbol „hookah“ (Wasserpfeife: Kopf, Kohleteller, Bowl mit Wasserlinie, Schlauch). Das Shisha-Modul nutzt es
  statt des Rauchmelders; „shisha“ und „smoking-pipe“ verweisen ebenfalls darauf.
- HA-Host: Das Raspberry-Pi-Symbol ist jetzt eine Platine mit Steckleiste, Chip und Anschlüssen. Die Blätter der
  Himbeere lasen sich als Hasenohren.

## 2026.10.105 – 2026-10-29

- Hängende Player zählen nicht mehr als laufend: Alexa-Lautsprechergruppen melden mitunter tagelang „playing“ ohne
  Titel, Quelle, Bild oder Lautstärke. Neues `PS.spielt` prüft das; Raumkarten (Panel und Admin), Medien-Seite
  („N spielen“, Sortierung) und Kacheln zeigen solche Player nicht mehr als aktiv.

## 2026.10.104 – 2026-10-29

- Raumkarten der Admin-Ansicht: Die Symbole in den Chips („1 offen“, laufende Medien, „heizt“) erschienen als leerer
  Kreis im Chip und groß darunter. Die Chip-Regel für `<i>` traf auch die eigenen Symbole, die selbst ein `<i>` waren.
  Eigene Symbole sind jetzt `<span>`-Elemente, die Chip-Regel gilt nur noch für die Chips selbst.

## 2026.10.103 – 2026-10-29

- Kohle (Shisha) mit Einschalt-Animation wie in der PM-Networks-App: Beim Einschalten läuft der Ring voll und blendet
  von Grau in Glut über, mit warmem Schein um Ring und Box; die Zeit rollt herein. Beim Ausschalten läuft der Ring
  zurück und verblasst.
- Stabilere Seiten: Die Shisha-Seite wird beim Schalten der Kohle nicht mehr komplett neu gezeichnet; Kohle-Box und
  Zähler folgen an Ort und Stelle. Die Räume-Übersicht baut sich bei Licht-, Klima- oder Sensoränderungen nicht mehr
  neu auf; die Raumkarten aktualisieren Werte, Chips und Licht-Schein an Ort und Stelle, die Übergänge laufen sichtbar.

## 2026.10.102 – 2026-10-29

- Offene Türen und Fenster: Es schwingt nur noch das Türblatt bzw. der Fensterflügel um sein Scharnier; Rahmen und
  Schwelle stehen still. Das offene Garagentor gleitet. Zuvor bewegte sich das ganze Symbol samt Rahmen.
- Warnkarten des DWD tragen zusätzlich den Langtext der Warnung (`beschreibung`), für die App.

## 2026.10.101 – 2026-10-29

- Symbole in Ringen (Feed-Karte „Zuhause“, Alarm, Klima) standen um 90° gedreht: Die Drehung des Rings um −90°
  erfasste auch die eigenen SVG-Symbole. Sie bleiben jetzt aufrecht.

## 2026.10.100 – 2026-10-29

- Dimmen schaltet keine ausgeschalteten Lampen mehr ein: Raumlicht-Karte, Wischen über eine Kachel und der
  Helligkeitsregler im Licht-Dialog einer Gruppe stellen nur die Lampen ein, die gerade brennen (Gruppen werden in ihre
  Lampen aufgelöst). Ist keine an, gilt der Regler wie bisher für alle.

## 2026.10.99 – 2026-10-29

- Licht-Regler wie in der PM-Networks-App: Statt der senkrechten Regler gibt es Karten nach dem Vorbild der
  Raumlicht-Karte. Symbol im Kreis, Titel und Wert, rechts ein Schalter. Die Karte füllt sich von links in Purpur bis
  zur Lichtfarbe; Wischen über die Karte dimmt relativ zum Startwert, ein Tippen schaltet. Die Lichtfarbe (Kelvin)
  ist dieselbe Karte mit Verlauf warm → kalt, Markierung und einem Kreis in der gewählten Farbe.
- Raumseiten: Die Kombination aus „Alle Lichter“-Kachel und Helligkeitsbalken ist eine Raumlicht-Karte
  („2 von 3 an · 64 %“, „Alles aus · zum Dimmen wischen“).
- Kacheln wie in der App: Das Symbol eingeschalteter Kacheln leuchtet warm und federt beim Umschalten. Dimmbare
  Lampen lassen sich durch waagerechtes Wischen über die Kachel dimmen; der Wert läuft live mit, der Balken wird
  dabei kräftiger.
- Raumkarten (Panel und Admin) wie in der App: Brennt Licht, färbt sich die Karte im Kachel-Verlauf, das Raumsymbol
  sitzt in einem glühenden Kreis und oben links liegt ein warmer Lichtschein. Das Heizen-Symbol flackert auch in der
  Admin-Ansicht.

## 2026.10.98 – 2026-10-29

- Eigener Symbolsatz „Twilight“ statt MDI im ganzen Dashboard (Panel und Admin-Ansicht): 264 Symbole als Linien mit
  weichen Flächen auf einem 24er-Raster, im Stil der animierten Tür- und Alarmsymbole. Eingeschaltete Varianten
  (Licht, Schalter, Schloss …) tragen kräftigere Flächen, „-off“ wird durchgestrichen, Batterien zeigen ihren echten
  Füllstand, Wettersymbole nutzen die animierten Wetterbilder. Gängige Namen aus Home Assistant werden zugeordnet;
  nur unbekannte, selten verwendete Symbole erscheinen weiter als MDI. Die Symbol-Animationen (Glimmen, Drehen,
  Ruckeln …) gelten unverändert.

## 2026.10.97 – 2026-10-28

- Licht-Dialog wie in der Home-Assistant-App: zwei große senkrechte Regler nebeneinander. Die Helligkeit füllt sich
  von unten in der aktuellen Lichtfarbe, mit Griff und Wert. Die Farbtemperatur zeigt einen durchgehenden Verlauf.
  Darunter folgen Schalter und Farbpunkte, beide mittig. Lampen ohne Dimmer bekommen einen einzelnen An/Aus-Regler.
- Farbtemperatur war falsch herum: Der Verlauf lief kalt→warm, die Werte warm→kalt. Jetzt liegt warm (wenig Kelvin)
  unten bzw. links und kalt oben bzw. rechts.
- Farbpunkte im Licht-Dialog standen untereinander (Klassenname doppelt belegt) und fehlten in der Admin-Ansicht.

## 2026.10.96 – 2026-10-28

- Haustür-Nachrichten: „Angehört“ und „Erledigt“ gelten jetzt auf allen Geräten. Bisher merkte sich das jedes Gerät
  selbst (Flur-Panel und Admin-Ansicht getrennt), und „Aufmerksamkeit“ zeigte jede Nachricht der letzten 24 Stunden
  unabhängig davon. Der Stand liegt nun im Klingelbuch der App. Anhören, „Erledigt“ an der Karte oder Schließen der
  Meldung erledigt die Nachricht überall, samt Karte, Aufmerksamkeit und Panel-Meldung.
- Einmalige Umstellung: Einträge aus der Zeit davor gelten als erledigt.

## 2026.10.95 – 2026-10-28

- Pförtner antwortet schneller:
  - Die Live-Push läuft nebenher; vorher wartete jeder Wechsel zweimal, bis Home Assistant die Push abgesetzt hatte.
  - Antworten werden satzweise gesprochen: Der erste Satz erklingt, während Piper den nächsten erzeugt.
  - Als Satzende gelten 1,1 s Stille statt 1,5 s.
- Protokoll je Wechsel: Dauer von Abschrift und KI-Antwort sowie die Zeit bis zum ersten Ton
  („Haustür KI: Wechsel 1 – …“).
- Begrüßung des Pförtners ohne „Das Gespräch wird aufgezeichnet“ (Hinweisschilder an Tür und Klingel).

## 2026.10.94 – 2026-10-28

- Live-Mitschnitt an der Haustür: Spricht der Pförtner oder nimmt der Anrufbeantworter auf, erscheint der Verlauf
  laufend im Haustür-Fenster am Panel (Besucher und Pförtner, neueste Zeile blendet ein) und als Push, die sich
  fortschreibt (eine Benachrichtigung, die erste zeitkritisch, Fortsetzungen still). Beim Anrufbeantworter wird die
  Aufnahme dafür alle 4 s abgeschrieben. Am Ende verschwindet die Live-Push, die Zusammenfassung folgt wie bisher.
  Schalter im Editor unter Türdienst → KI-Gespräch.
- Übernehmen jederzeit: Das Haustür-Fenster bleibt offen, solange Pförtner oder Anrufbeantworter sprechen; „Sprechen“
  beendet beide sofort und verbindet das Panel.
- Wohnungstür und Haustür getrennt: Meldet nach dem Klingeln an der Haustür die Kamera der Wohnungstür eine Person,
  zeigt das Fenster jetzt die Wohnungstür (Kamera, Türöffner der Wohnung) statt weiter die Haustür-Steuerung. Nur
  während ein Haustür-Gespräch läuft, bleibt „Sprechen“/„Auflegen“ für die Haustür erhalten.

## 2026.10.93 – 2026-10-28

- Kein Flackern mehr in der Kopfzeile: Personen (mit Bild), Statuspillen, Raumübersicht und Modulleiste wurden bei
  jeder Zustandsänderung im Haus (etwa alle 0,6 s) komplett neu aufgebaut. Jetzt nur noch, wenn sich ihr Inhalt
  wirklich ändert; Bilder, Laufschriften und Zahlen bleiben stehen.
- Admin → Räume: Die Kacheln bauen sich nur bei geänderten Raumwerten neu auf.

## 2026.10.92 – 2026-10-28

- Türdienst Stufe 3, KI-Gespräch an der Haustür (einschaltbar im Editor unter „Türdienst“ und direkt auf der Seite
  „Türdienst“): Statt des Anrufbeantworters fragt der Agent „Pförtner“ in wenigen Wechseln nach Anliegen, Name und
  Empfänger. Danach Push mit Zusammenfassung, etwa „Haustür: DHL-Paket für Familie Meisel“, und dem Knopf
  „Haustür öffnen“; die Leitung bleibt bis zu 60 s offen. Geöffnet wird nur auf Knopfdruck eines Bewohners, nie
  durch die KI. Aufnahme, Gesprächsverlauf und Zusammenfassung liegen wie bisher in der Nachrichtenablage.
- Rückfall: Während der Warteansage prüft die App, ob die KI antwortet. Antwortet sie nicht (z. B. Guthaben
  aufgebraucht, Überlastung), übernimmt der Anrufbeantworter wie gewohnt, eine Stunde lang ohne neuen Versuch, mit
  einem Hinweis per Push. Fällt die KI mitten im Gespräch aus, nimmt der Anrufbeantworter den Rest auf; schon
  Gesagtes bleibt Teil der Nachricht.
- Sicherheit: Der Agent „Pförtner“ hat keinen Gerätezugriff. Meldet ein Agent trotzdem eine ausgeführte Aktion, bricht
  der Türdienst das Gespräch ab.
- Zahlenwalzen überall: Jede Zahl im Panel und in der Admin-Ansicht rollt bei einer Änderung vom alten auf den neuen
  Wert, auch wenn die Ansicht dabei neu aufgebaut wird (Uhrzeit, Datum, Wetter, Batterien, Zähler, Listen, Texte).
  Gleichbleibende Zahlen bleiben einfacher Text. Eingaben, Terminal und Dateimanager sind ausgenommen; der Schalter
  „Animationen“ schaltet auch das ab. Walzen sind gegen fremde Stilregeln abgeschirmt.

## 2026.10.91 – 2026-10-27

- Systemzustand: Geräte von Music Assistant (Rechner, Browser, Telefone, Fire TV als Player) werden nicht mehr geprüft
  und nicht mehr als „nicht erreichbar“ gemeldet.
- Editor neu geordnet: Kategorien links (Einrichtung, Anzeige und Verhalten, Ton und Lautstärke, Sprachassistent,
  Türdienst, Startseite und Leiste, Räume und Szenen, Wartung und Daten, App-Optionen), innerhalb jeder Kategorie
  benannte Gruppen. Speichern bleibt unten immer sichtbar und zeigt ungespeicherte Änderungen an; der zuletzt
  gewählte Bereich wird gemerkt.
- Batterien neu gestaltet: je Gerät ein Eintrag (keine Doppelten mehr wie „Haustür Batterie“ und „Haustür Battery“),
  Verteilung als Leiste mit Zählern (kritisch, niedrig, in Ordnung, Durchschnitt), darunter nur, was zu tauschen ist.
  Batteriesymbol mit einlaufendem Füllstand, kritische pulsieren. Alles Übrige als kompaktes Raster, Telefone
  getrennt unter „Mobilgeräte“ (laden täglich, zählen nicht als Wartung).
- Wartung → Automationen: Liste statt Kacheln, gruppiert nach Kategorie aus Home Assistant, Bereich oder Art, mit
  Suche, Filter (aktiv, aus), einklappbaren Gruppen, Schalter je Automation und Start je Skript.
- Wandpanel: Der Mauszeiger ist im Kiosk unsichtbar; er erscheint nur bei Bewegung einer echten Maus und
  verschwindet nach 3 s wieder. Die Admin-Ansicht am PC behält ihn.

## 2026.10.90 – 2026-10-27

- Ausspracheschicht vor Piper: Ansagen, Türdienst und Antworten des Assistenten werden vor dem Sprechen so
  umgeschrieben, dass die deutschen Ausspracheregeln (espeak-ng) sie richtig lesen. Dezimalpunkt wird zum Komma
  („21.5“ → „einundzwanzig Komma fünf“ statt „Punkt“), Uhrzeiten ohne doppeltes „Uhr“, Datumsangaben als Tag und
  Monat („am dreiundzwanzigsten Oktober“), Einheiten ausgeschrieben (°C, kWh, kW, W, hPa, µg/m³, km/h, min …).
- Wörterbuch für einzelne Wörter im Editor („Wort = so gesprochen“), Vorgabe unter anderem „Sir = ßöh“ (scharfes S,
  englischer Klang), „Jarvis“, „Home Assistant“, „Garage“, „Backup“. Probe-Knopf spielt den Text im Browser und
  zeigt, was Piper tatsächlich liest.
- Assistent am Panel: Die Pipeline endet beim Verstehen; die App spricht die Antwort selbst mit der Stimme der
  Pipeline und der Ausspracheschicht. Ist die Pipeline nicht lesbar, spricht sie wie bisher selbst.

## 2026.10.89 – 2026-10-23

- Schalterkacheln auf allen Unterseiten flach im Querformat: Symbol links, Name und Zustand daneben, etwa halb so hoch
  wie die quadratischen Kacheln der Startseite (Licht, Geräte, Modi, Zustand, Raumgruppen …). Szenen auf den
  Raumseiten ebenso flach. Die Startseite bleibt unverändert.
- Raumseiten: Geräte wieder ganz rechts, auch bei laufendem Medienplayer (passt jetzt dank der flacheren Kacheln).

## 2026.10.88 – 2026-10-23

- Kameraaufnahmen: Abruf zuerst über den Supervisor mit `Range` (diese Kombination fehlte bisher), im Wechsel mit
  dem direkten Weg. Der direkte Weg ins interne Netz wurde bei jedem Versuch ohne Antwort getrennt, ohne dass Home
  Assistant etwas davon protokollierte; trennt er wieder ohne Daten, nutzt die App nur noch den Supervisor. Das
  Protokoll nennt jetzt die genaue Fehlermeldung je Versuch.

## 2026.10.87 – 2026-10-23

- Raumseiten wieder in der früheren Anordnung: links Klima und Szenen, Mitte Licht und Luftqualität (wieder groß),
  rechts Modi, Medien, Zustand und Geräte mit kleinen Kacheln. Läuft rechts ein Medienplayer, stehen die Geräte in
  der Mitte, damit nichts gescrollt werden muss. Ohne Szenen keine leere Box; ohne Inhalt links teilen sich Mitte
  und rechts die Breite.
- Kein toter Raum mehr: Boxen behalten ihre natürliche Höhe. Nur wo eine Spalte sonst überlaufen würde, füllt ihre
  letzte Box den Rest und scrollt in sich. Seiten mit eigener Aufteilung (Karte im Haushalt) bleiben unberührt.
- Shisha wieder wie zuvor (zwei Spalten, die Zähler untereinander); das Dreispalten-Raster greift nur noch bei drei
  Spalten.
- Energie: Die Geräteliste reicht rechts über die volle Höhe, der Energiefluss steht unter Verbrauch und Verlauf.

## 2026.10.86 – 2026-10-23

- Kameraaufnahmen: Die App fragt beim Hub jetzt immer mit `Range` an, wie ein Browser. Ohne Range bereitet der
  Reolink-Hub die ganze Datei vor und Home Assistant gibt nach 5 s auf („Timeout on reading data from socket“, auch
  bei einem Abruf direkt in Home Assistant nachgestellt); mit `bytes=0-` sendet er sofort. Bricht die Übertragung ab,
  setzt die App an der erreichten Stelle fort (bis zu sechs Teilstücke).
- Admin-Startseite, Hinweise: Timer (Kohle, Duschmodus, Termin-Countdown …) zählen jede Sekunde mit rollenden Ziffern
  herunter, der Ring läuft mit. Ring etwas größer, lange Restzeiten kleiner gesetzt, damit sie hineinpassen.

## 2026.10.85 – 2026-10-23

- Ringe: Zahl wirklich mittig. Der Innenbereich eines Rings ist ein Raster; war die Beschriftung breiter als die
  Zahl (z. B. „SPEICHER“ unter „27 %“), wurde die Zahl auf diese Breite gestreckt und stand darin links. Jetzt
  ist sie so breit wie ihr Inhalt und mittig, in allen Ringen.
- Kameraaufnahmen: Abruf nur noch über die App und nie zwei zugleich (der Reolink-Hub bricht parallele Downloads ab;
  bisher liefen direkter Abruf des Browsers und der der App gleichzeitig). Bricht der Hub die Übertragung ab, lädt die
  App bis zu dreimal neu; was angekommen ist, versucht ffmpeg noch abspielbar zu machen. Das Protokoll nennt je
  Versuch erwartete und erhaltene Bytes und die Lage des MP4-Inhaltsverzeichnisses.

## 2026.10.84 – 2026-10-23

- Kameraaufnahmen, dritter Anlauf mit klarer Ursache aus dem Protokoll:
  - Die App holt die Datei jetzt wie ein Browser: direkt bei Home Assistant im internen Netz, nur mit der Signatur im
    Pfad, ohne eigene Anmeldung. Über den Supervisor-Proxy reichte die Reolink-Ansicht die Anmeldung an den Hub weiter,
    der daran mit „Timeout on reading data from socket“ hängen blieb.
  - Aufnahmen in H.265 (spielt Chrome unter Windows meist nicht) wandelt die App mit ffmpeg in H.264 um, höchstens
    720p, Inhaltsverzeichnis vorn; danach aus dem Zwischenspeicher mit Spulen.
  - Das Protokoll nennt je Aufnahme Weg, Größe, Format und Dauer; spielt der Browser eine Aufnahme nicht, meldet er
    Fehlercode und Text an die App.
- Das App-Image enthält jetzt ffmpeg (das erste Update dauert dadurch etwas länger).

## 2026.10.83 – 2026-10-23

- Kameraaufnahmen: Das Panel spielt sie jetzt wie der Medienbrowser von Home Assistant. Die App löst den signierten
  Pfad auf, der Browser holt die Datei selbst direkt bei Home Assistant (Admin-Ansicht über dieselbe Adresse, Panels
  über die interne Adresse von HA bzw. Port 8123). Nur wenn das nicht klappt, läuft das Video über die App; dabei fragt
  sie wie ein Browser unkomprimiert an. Während des Ladens steht „Aufnahme wird geladen …“ unter dem Video.

## 2026.10.82 – 2026-10-23

- Kameraaufnahmen spielen wieder: Die App nimmt die hohe Auflösung, die beim Reolink-Hub auf der Platte liegt (wie der
  Medienbrowser von Home Assistant). Die niedrige Auflösung holte der Hub erst von der Kamera und scheiterte mit
  „Timeout on reading data from socket“ (HTTP 400). Das Video wird außerdem direkt durchgereicht statt vorher
  vollständig geladen; es beginnt sofort, Spulen geht über Range-Anfragen weiter.
- Vollbild für Kamerabilder: Knopf oben links in jedem Livebild (Kamera-Dialog, Meldungen mit Kamera). Nutzt das
  Vollbild des Browsers, sonst eine Ansicht über den ganzen Bildschirm; erneutes Tippen oder Escape beendet es.
  Aufnahmen haben das Vollbild in ihrer Wiedergabeleiste.

## 2026.10.81 – 2026-10-23

- Energie: Verlauf und Energiefluss haben Vorrang. Die obere Reihe nimmt höchstens 44 % der Höhe ein; der Verlauf
  füllt seine Box, die Geräteliste scrollt in sich, Wasser und Gas bleiben klein. Der Energiefluss bekommt den Rest.
  Bisher wuchs die obere Reihe mit langen Gerätelisten und drückte den Energiefluss zusammen.
- Raumseiten nach dem Schema Security: links Klima, Zustand als kompakte Melderliste (Offenes und Bewegung zuerst,
  sonst „vor …“), Modi und Luftqualität; Mitte Licht und Geräte (mit „n an“), rechts Medien und Szenen. Leere Boxen
  wie „Keine Szenen“ entfallen; ohne Medien und Szenen werden es zwei breitere Spalten.

## 2026.10.80 – 2026-10-23

- Admin-Startseite: „Inhalt anordnen“ und „Anpassen“ stehen in einer Fußzeile ganz unten statt neben der Begrüßung.
  Beim Anpassen bleibt die Fußzeile mit Format, Standard, Abbrechen und Speichern am unteren Bildrand stehen.

## 2026.10.79 – 2026-10-23

- Alle Unterseiten im Raster der Sicherheitsseite (neu `seitenraster.css`): drei Spalten 31 % · Mitte · 30 %, die
  letzte Box jeder Spalte reicht bis zum unteren Rand und scrollt bei Bedarf in sich, Boxen erscheinen gestaffelt.
  Listen (Termine, Einkaufsliste, Aufnahmen, Systemzustand, Protokoll …) als einzelne Karten mit farbigem Rand und
  Symbol im Kreis, Balkenzeilen (Energie, Batterien, Verbrauchsmaterial, Luft) als Karten mit wachsenden Balken,
  Zeitraum- und Filterknöpfe als kleine Chips.
- Ohne Scrollen auf dem Panel (1280 × 800): Energie (Energiefluss füllt den Platz unter den Spalten), Listen,
  Haushalt und die Raumseiten passen jetzt; Cover in schmalen Spalten flacher.
- Seiten ohne Inhalt in der rechten Spalte (z. B. Licht, Listen) zeigen zwei breitere Spalten statt einer leeren.

## 2026.10.78 – 2026-10-23

- Admin-Startseite: Hochformat und Querformat sind zwei eigene Seiten mit eigener Reihenfolge, eigenen Blöcken und
  eigenen Größen. „Anpassen“ bearbeitet das Format, in dem das Fenster gerade steht (angezeigt neben den Knöpfen);
  gespeichert wird nur dieses. Ohne eigene Hochformat-Seite wird sie wie bisher aus dem Querformat abgeleitet. Beim
  Drehen oder Verkleinern des Fensters wechselt die Seite sofort.

## 2026.10.77 – 2026-10-23

- Admin-Startseite im Hochformat und in schmalen Fenstern: Im Anpassen-Modus gibt es auch dort den Größengriff.
  Waagerecht ziehen wählt halbe oder volle Breite, senkrecht die Höhe in Zeilen; Doppelklick auf den Griff stellt
  die Höhe wieder auf „nach Inhalt“. Die Größen gelten nur für dieses Format, die Anordnung im Querformat bleibt
  unberührt (Eintrag `id:Breite:Höhe:Hoch-Breite:Hoch-Höhe`).

## 2026.10.76 – 2026-10-23

- Haustür-Verlauf: Aus dem Verlauf nachgetragene Klingeln mit „angenommen“ gelten als am Panel angenommen, nicht
  mehr als Ring-App (Ring meldet nur ob, nicht wo). Bereits gespeicherte Einträge werden beim Start korrigiert.
  Kein doppeltes „Tür geöffnet“ mehr unter „Haustür geöffnet“.
- Alarmanlage: Beschriftungen nach der tatsächlichen Überwachung. Zuhause: Kamera-Erkennung (Personen und Bewegung);
  Nacht: Außenhaut gesichert.
- Ein- und Ausgangsverzögerung: Die Sekunden im Countdown rollen wie bei den anderen Timern, der Ring gleitet weiter,
  auf der Sicherheitsseite und in der Meldung am Panel.

## 2026.10.75 – 2026-10-23

- Haustür-Verlauf vollständig: Die App trägt beim Start die Klingeln der letzten sieben Tage aus dem Verlauf von
  Home Assistant nach (Klingelsensor, Türöffner, Ring-Aktivität „angenommen“, Nachrichten des Anrufbeantworters).
  Bisher standen nur Klingeln seit dem ersten Start mit Klingelbuch darin.
- Das Klingelbuch hört jetzt auf den Klingelsensor der Haustür (`binary_sensor.haustur_ding`), nicht nur auf das
  Panel-Signal. Das Panel-Signal bleibt bei der Klingelöffnung bewusst stumm, solche Klingeln fehlten deshalb.
- Neuer Ausgang „Ring to Open“: Geht die Tür binnen fünf Sekunden nach dem Klingeln auf (Automation
  „Klingelöffnung“), steht das Klingeln mit eigenem Filter, grünem Türsymbol und „Tür beim Klingeln automatisch
  geöffnet“ im Verlauf.

## 2026.10.74 – 2026-10-23

- Dock und Chips wieder mittig: Die Grundregel der Symbol-Animationen richtete Symbole überall oben bzw. links aus
  (Admin-Leiste, Chips der Raumkarten, Symbole in Feed-Ringen). Sie setzt jetzt nur noch die Größe.
- Hüpfer der Dock-Symbole entfernt (Admin und Panels).
- Admin-Ringe (Proxmox, HA-Host, Netzwerk): die Spur ist sichtbarer, damit kurze Bögen wie „27 % Speicher“ den Ring
  nicht seitlich versetzt wirken lassen.

## 2026.10.73 – 2026-10-23

- Animierte Symbole drehen und schwingen um die eigene Achse: In Kacheln war das Symbol auf die volle Breite
  gestreckt und kreiste um die Kachelmitte (sichtbar beim Luftreiniger).
- Eigene Drehpunkte greifen wieder (Glocke oben, Tür an der Angel, Flamme unten); eine zu starke Grundregel hatte sie
  überschrieben.
- Luftreiniger, Luftfilter und Klimagerät drehen sich nicht mehr, sondern zeigen einen sanften Luftstrom;
  Deckenventilator pendelt, Lüfterstufen pulsieren; gedreht werden nur runde Ventilatorsymbole und Schneeflocken.
- Ausgeschaltete Varianten („bell-off“, „fan-off“ …) bewegen sich nie, etwa bei „Nicht stören“.

## 2026.10.72 – 2026-10-23

- Proxmox-Kachel der Admin-Startseite: Der dritte Ring heißt wieder „Speicher“ und zeigt den am stärksten belegten
  Speicher (statt des Namens einer Statusentität wie „(local) Speicher aktiv“). Geräte ohne Namen im Geräteregister
  heißen nach dem gemeinsamen Anfang ihrer Entitätsnamen, etwa „Storage (local)“.

## 2026.10.71 – 2026-10-22

- Sicherheit: Wohnungstür-Verlauf wie bei der Haustür. Kamerabild bleibt oben, darunter die Aufnahmen von heute und
  gestern mit Filtern (Person, Bewegung, Fahrzeug …), Tagesgruppen und animierten Symbolen. Erkennt die Kamera gerade
  eine Person oder Bewegung, steht oben ein pulsierender Live-Eintrag; danach wird die neue Aufnahme nachgeladen.
- PC und andere Rechner: Beim Hochfahren glimmt das Symbol auf und ein Ladebalken läuft, beim Herunterfahren wird das
  Bild dunkel. Läuft der Rechner, flimmert der Bildschirm leicht.
- Klingel-Pop-up mit bewegten Bildern: Glocke mit Schallwellen beim Klingeln, beim Sprechen erst der Verbindungsaufbau,
  dann ein Mikrofon mit Pegel, beim Öffnen springt das Schloss auf, die Tür schwingt, Licht fällt herein, ein Haken
  bestätigt. Mit Kamera erscheinen Sprechen und Öffnen als Einblendung über dem Livebild.

## 2026.10.70 – 2026-10-22

- Codetafel wie die iPhone-Sperre: sechs Punkte statt Kästen, runde Tasten, Prüfung startet automatisch nach der
  sechsten Ziffer. Falscher Code schüttelt die Punkte rot, richtiger färbt sie nacheinander grün und zeigt einen Haken.
- Meldung am Panel bei Eingangsverzögerung: Panel wacht auf, mittig die Codetafel mit ablaufendem Countdown-Symbol
  und Restzeit. Bei Auslösung dieselbe Tafel rot mit pulsierendem Hintergrund und Alarmsymbol. Richtiger Code schaltet
  unscharf; „Ausblenden“ gilt bis zum nächsten Zustandswechsel. Nur an den Panels, nicht in der Admin-Ansicht.

## 2026.10.69 – 2026-10-22

- Feed der Startseite: neue Karten für die Alarmanlage und die Haustür mit denselben animierten Symbolen wie auf der
  Sicherheitsseite. Alarm ausgelöst und Vorlauf mit Countdown stehen ganz vorn, scharf läuft ruhig mit, nach dem
  Entschärfen bestätigt eine Karte zehn Minuten lang. Haustür: „Es klingelt“ mit läutender Glocke (Ring läuft bis zum
  Verpasst ab), ungehörte Nachrichten mit Abschrift, „Anhören“ und „Erledigt“, verpasstes Klingeln mit „Erledigt“.
  Antippen öffnet die Sicherheitsseite. Beide Karten lassen sich in den Einstellungen ausblenden.
- Animierte Symbole auf allen Seiten, nur solange etwas aktiv ist: Licht glimmt, Ventilator dreht, Waschmaschine und
  Spüler ruckeln, Saugroboter fährt, Heizung und Thermostat flackern, Medien im Takt, offene Türen und Fenster schwingen,
  offenes Schloss rüttelt, Bewegung pulsiert, Klingel läutet, Alarmanlage atmet, Kamera schwenkt. Dazu die Symbole der
  Feed-Karten, die Chips der Raumkarten und ein Hüpfer im Dock. „Animationen aus“ und reduzierte Bewegung schalten alles ab.

## 2026.10.68 – 2026-10-22

- Sicherheit neu aufgebaut: passt ohne Scrollen auf das Panel. Links Alarmanlage, Zugang und Melder kompakt, in der
  Mitte der Haustür-Verlauf (scrollt in sich), rechts Kamera und die letzten Aufnahmen.
- Alarmanlage: aktiver Modus immer sichtbar, animierte Zustandssymbole (Unscharf, Zuhause, Abwesend, Nacht, Countdown
  beim Scharfschalten, Alarm). Modi daneben; Scharfschalten per Tippen, „Unscharf“ muss gehalten werden. Danach
  erscheint mittig eine Codetafel: Ziffern blitzen kurz auf, falscher Code schüttelt die Felder, richtiger Code zeigt
  einen Haken und schließt die Tafel.
- Haustür-Verlauf: jedes Klingeln mit Ausgang (angenommen am Panel oder in der Ring-App, Nachricht, ohne Nachricht,
  verpasst), Nachrichten mit Abspielen, animierter Wellenform und Abschrift. Filter mit Anzahl, Gruppen nach Tag,
  Hinweise „Tür geöffnet“ und „n× geklingelt“, live bei jedem Klingeln.
- Neues Klingelbuch in der App (`klingeln.json`, Schnittstelle `api/klingeln`).

## 2026.10.67 – 2026-10-22

- Proxmox: Kachel je VM und Container mit Zustand, IP-Adresse (Tippen kopiert sie), Ringen für CPU und RAM,
  CPU- und RAM-Verlauf, Laufzeit, Arbeitsspeicher und Kernen. Starten per Tippen, Neustart und Herunterfahren per
  Halten; hinter „…“ Hart stoppen, Zurücksetzen (beide halten), Anhalten, Ruhezustand, Snapshot und „In Proxmox
  öffnen“.
- IP-Adressen kommen aus Proxmox (Container-Schnittstellen, Gast-Agent der VMs), sonst aus UniFi über den Hostnamen.
- Neue App-Optionen „Proxmox: Adresse“ und „Proxmox: API-Token“ (nur lesend, Rolle PVEAuditor; für VM-Adressen
  zusätzlich das Recht für den Gast-Agenten). Mit Token kommen Werte und Netzrate alle fünf Sekunden direkt von
  Proxmox; ohne Token bleibt alles bei den Daten aus Home Assistant. Das Token verlässt die App nicht.

## 2026.10.66 – 2026-10-22

- Neue Seiten „Proxmox“ und „HA-Host“ in der Admin-Ansicht, dazu je ein Block für die Startseite. Quelle sind die
  Integrationen Proxmox VE und System Monitor in Home Assistant.
  - Proxmox: Knoten mit CPU- und RAM-Ring, Laufzeit, Update, Neustart und Herunterfahren (halten); Speicher mit
    Belegung; VMs und Container mit Zustand, CPU- und RAM-Balken, Laufzeit und Start, Neustart, Herunterfahren.
  - HA-Host (Raspberry Pi): Ringe für CPU, RAM, Temperatur und Speicher; Last, Swap, freier Speicher, Laufzeit,
    Netzteilprüfung und anstehende Updates.
  - Lebendig wie das Netzwerk: Ringe gleiten auf neue Werte, Zahlen rollen, Kurven der letzten Stunden laufen stetig
    nach links, ein Puls zeigt jede neue Messung. Neue Werte kommen im Takt der Integrationen.
- Die Startseite bekommt beide Blöcke einmalig dazu; sie lassen sich wie alle Blöcke verschieben oder ausblenden.

## 2026.10.65 – 2026-10-22

- Startseite im Flur frei anordnen: neue Seite „Flur-Startseite“ in der Admin-Ansicht zeigt das Flur-Panel in seiner
  Größe. Teile (Uhr, Datum, Wetter, Vorschau, Personen, Status, Begrüßung, Karten, Glocke, Schnellzugriff, Räume)
  lassen sich zwischen und in den Spalten ziehen und ausblenden, die Spaltenbreiten an den Trennlinien ziehen. Gilt
  sofort im Flur; „Standard“ stellt die Vorgabe wieder her. Im eingebetteten Panel startet kein Weckwort und kein
  Mikrofon.
- Anordnen: „Rückgängig“ (bis 40 Schritte), „Sichern“ (Datei mit allen Anordnungen) und „Laden“ (wiederherstellen).
- Boxen mit Obergrenze (Geräte und Zustand der Raumansicht, Szenen, Automatik, Updates): Anzahl im Anordnen-Modus
  einstellbar; die eigene Reihenfolge und entfernte Geräte zählen schon vor dem Kürzen.
- Netzwerk: Ereignisverbindung zum UniFi-Controller. Meldet das Gateway seinen Stand selbst, kommt der Durchsatz
  von dort und die Seite aktualisiert sich jede Sekunde; sonst wie bisher alle drei Sekunden. Die Diagnose zeigt
  Verbindung, Meldungen und Felder der Live-Daten.
- Telefon: Die Tonbrücke konnte beim Auflegen hängen bleiben, wenn ein Abbruch genau beim Senden eintraf (asyncio
  unter Python 3.11); der Takt endet jetzt zusätzlich über eine Marke. Die zugehörigen Tests laufen damit stabil.
- Zeitangaben: „vor einem Tag“ statt „vor 1 Tagen“.

## 2026.10.64 – 2026-10-22

- Freie Plätze in Kachelrastern: Im Anordnen-Modus landet eine gezogene Kachel genau in der Zelle unter dem Zeiger,
  auch in einer leeren; liegt dort eine andere, tauschen beide die Plätze.
- Geräte hinzufügen und entfernen: Jedes Kachelraster hat im Anordnen-Modus „Gerät hinzufügen“ (Suche über alle
  Entitäten), jede Kachel ein ×. Gilt auf allen Panels, auch im Flur.
- Startseite der Admin-Ansicht: „Inhalt anordnen“ ordnet den Inhalt der Blöcke (Räume, Schnellzugriff, Klima …) wie
  auf den Modulseiten, samt Kachelplätzen, Breiten und Geräteauswahl.
- Raumkarten: „Karteninhalt“ (im Anordnen-Modus, wo Räume zu sehen sind) legt fest, welche Teile eine Raumkarte zeigt
  und in welcher Folge: Temperatur, Luftfeuchte, Geräteanzahl, Licht, offene Fenster, Heizt, Wiedergabe, Bewegung.
  Gilt für Räume-Seite, Startseiten-Block und die Raumübersicht im Flur.

## 2026.10.63 – 2026-10-22

- Freies Raster: Im Anordnen-Modus wandelt „Freies Raster“ eine Seite im Drei-Spalten-Muster (Raumansicht, Klima,
  Licht, Sicherheit, Energie …) in ein Raster aus zwölf Spalten. Jedes Teil lässt sich am Griff oben verschieben und
  unten rechts in Breite und Höhe ziehen (Doppelklick: Höhe wieder nach Inhalt). Gilt sofort auf allen Panels;
  schmale Anzeigen ordnen in zwei Spalten oder einer.
- Kachelbreite: Kacheln in Rastern lassen sich im Anordnen-Modus über mehrere Spalten ziehen.
- „Seite zurücksetzen“ stellt auch Raster und Kachelbreiten der Seite zurück.

## 2026.10.62 – 2026-10-22

- Anordnen auf allen Seiten (Admin-Ansicht): Knopf „Anordnen“ unten rechts auf jeder Modul- und Unterseite. Kacheln,
  Räume und Thermostate lassen sich in ihrer Liste ziehen, Boxen und Gruppen an der Überschrift. Die Reihenfolge gilt
  sofort auf allen Panels, auch im Flur; Räume nutzen die gemeinsame Raumreihenfolge. „Seite zurücksetzen“ stellt die
  automatische Reihenfolge der Seite wieder her. Bearbeiten nur in der Admin-Ansicht.
- Startseite der Admin-Ansicht: Blöcke lassen sich im Anpassen-Modus per Ziehen sortieren, in jeder Fensterbreite. Im
  Hochformat (zwei Spalten) lässt sich die Breite (halb oder voll) ziehen; die Höhe folgt dort dem Inhalt.

## 2026.10.61 – 2026-10-22

- Admin-Ansicht: Personen und Statuspillen in der Kopfzeile laufen als Band durch wie eine Bauchbinde, sobald sie
  nicht hineinpassen; nach dem letzten Eintrag folgt nahtlos wieder der erste. Beim Zeigen hält das Band an, Klicks
  wirken auch auf die durchlaufende Kopie, bei reduzierter Bewegung lässt es sich von Hand schieben.
- Platz dafür: Die Wetterdetails weichen unter 1400 px Breite, auf dem Telefon das Wetter ganz; dort ist das Band
  nun ebenfalls zu sehen.

## 2026.10.60 – 2026-10-22

- Netzwerk: Laufleiste wie unter „Throughput“ in UniFi, im Startblock und auf der Seite. Je Abfrage ein
  Download-Balken, Upload als Linie darüber; die Leiste gleitet stetig nach links, die Skala folgt weich der Spitze.
  Auf der Seite ersetzt sie die bisherige Verlaufskurve und zeigt weiterhin den Ping gestrichelt.

## 2026.10.59 – 2026-10-22

- Netzwerk: Durchsatz-Diagnose (Knopf am Ende der Netzwerkseite, nur Administratoren). Zeigt alle Durchsatz- und
  Zählerfelder des Gateways und des Gesundheitsberichts, dazu eine aus den Byte-Zählern über 20 s berechnete Rate,
  alle drei Sekunden erneuert. Dient dem Abgleich mit der UniFi-Oberfläche; die Anzeige selbst bleibt unverändert,
  bis feststeht, welches Feld deren Wert trägt.

## 2026.10.58 – 2026-10-22

- Netzwerk: Download und Upload kommen jetzt aus den WAN-Schnittstellen des Gateways (wie in der UniFi-Oberfläche),
  das Gateway wird dafür bei jeder Abfrage einzeln geholt. Der Gesundheitsbericht lieferte nur einen trägen
  Mittelwert, der weit unter dem tatsächlichen Durchsatz lag und oft 0 zeigte.
- Raten unter 1 Mbit/s erscheinen in kbit/s statt als 0.

## 2026.10.57 – 2026-10-22

- Live-Ping wie bei UniFi zu Microsoft, Google und Cloudflare (TCP-Verbindungsaufbau auf Port 443, Namen vorab
  aufgelöst). Die Netzwerkseite zeigt alle drei einzeln, Startblock und großes Feld den Durchschnitt der erreichten.

## 2026.10.56 – 2026-10-22

- Live-Ping: Die App misst den Ping selbst alle drei Sekunden (Dauer des TCP-Verbindungsaufbaus zu 1.1.1.1 und
  8.8.8.8, der schnellere zählt), solange Netzwerkseite oder Startblock zu sehen sind. Die Latenz des Gateways, die
  UniFi nur in längeren Abständen erneuert, steht auf der Seite zum Vergleich.
- Durchsatzverlauf zeigt den Ping als gestrichelte Linie auf eigener Skala.

## 2026.10.55 – 2026-10-22

- Netzwerk live: Seite und Startblock fragen alle drei Sekunden beim Gateway nach, solange sie zu sehen sind. Ping,
  Download und Upload rollen als Zahlenwalze an Ort und Stelle; der Block wird nicht mehr neu aufgebaut.
- Netzfluss wie im Energiefluss: Lichtpunkte zwischen Internet und Zuhause, unten Download, oben Upload; Dichte und
  Tempo folgen dem Durchsatz. Ohne Verbindung und bei reduzierter Bewegung ruhen sie.
- Netzwerkseite: Verlauf des Durchsatzes der letzten zehn Minuten. Übrige Bereiche (Clients, Zustand, Geräte) werden
  nur neu gefüllt, wenn sich dort etwas ändert.
- Backend: Gesundheitsbericht höchstens alle 2,5 s, Geräteliste alle 20 s vom Gateway.

## 2026.10.54 – 2026-10-22

- Netzwerk (Seite und Startblock): Die großen Felder zeigen die Live-Werte (Ping, Download und Upload jetzt); das
  letzte Speedtest-Ergebnis steht darunter.

## 2026.10.53 – 2026-10-21

- Neu: Seite „Netzwerk“ und Block „Netzwerk“ auf der Startseite (wird einmalig angehängt). Direkt vom UniFi-Gateway:
  Internet verbunden oder gestört, Anbieter und WAN-Adresse, Latenz, Ping, Download und Upload des letzten
  Speedtests, Speedtest starten, Durchsatz jetzt, Verbindungsdauer, Ausfälle; Clients gesamt, LAN, WLAN, Gäste;
  alle UniFi-Geräte (Gateway, Switches, Access Points) mit Zustand, CPU, RAM, Temperatur, Laufzeit, Clients, Ports
  und Firmware-Updates. Zugang über die neuen App-Optionen „UniFi: API-Schlüssel“ (oder Benutzer und Kennwort),
  Adresse vorbelegt mit https://192.168.1.1. Ohne Zugang zeigt die Seite, was die UniFi-Integration von Home
  Assistant liefert (Geräte, Clients je WLAN).
- Admin-Ansicht: Im Hochformat und auf den Admin-Seiten füllen beide Spalten sich unabhängig (Mauerwerk), ohne
  Leerraum neben kürzeren Blöcken.
- Modulseiten des Panels behalten zwei Spalten bis zur Telefonbreite; der Inhalt passt sich der Spalte an.

## 2026.10.52 – 2026-10-21

- Admin-Ansicht, Startseite: kein ständiges Neuzeichnen mehr. Räume, Aufmerksamkeit, Sicherheit, Hinweise und
  Pakete werden nur neu aufgebaut, wenn sich ihr sichtbarer Inhalt ändert; Energie führt Werte und Balken an Ort
  und Stelle nach. Vorher bauten sich diese Blöcke bei jeder Sensoränderung im Sekundentakt neu auf.
- Laufschrift ruhiger: steht zunächst, gleitet sanft bis zum Ende, hält, blendet aus und am Anfang wieder ein; die
  Namen laufen versetzt. Schon ein Pixel Überlänge löst sie aus (vorher fehlte z. B. das „r“ bei „Schlafzimmer“).
  Behoben: Die Thermostat-Namen wurden endlos neu eingepackt.
- Klima-Block: in schmaler Breite steht der Raumname in einer eigenen Zeile.

## 2026.10.51 – 2026-10-21

- Admin-Ansicht: Klima Studio läuft über seinen eigenen Ingress-Zugang (der Weg über die App funktioniert nur am
  Wandpanel und zeigte am PC nichts).
- Admin-Ansicht, Modulseiten (Klima, Licht, Wartung, Sicherheit …) in schmaleren Fenstern: zwei Spalten mit der
  Bedienung oben, hochkant eine Spalte; die Seite scrollt als Ganzes. Thermostate stehen nicht mehr übereinander,
  kleine Kachelraster füllen die Breite.
- Admin-Ansicht: Zu lange Namen auf Kacheln, Raum- und Thermostatkarten und in Kartentiteln laufen als Laufschrift
  durch (kurze Pause, dann von vorn), statt abgeschnitten zu werden; bei reduzierter Bewegung „…“.
- Raumkacheln: der Lichtschalter steht rechts neben der Temperatur, der Name hat die volle Breite. Zähler in der
  Modulleiste werden nicht mehr abgeschnitten.

## 2026.10.50 – 2026-10-21

- Admin-Ansicht passt sich dem Fenster an: unter rund 1100 Pixel Breite (schmales Fenster, Hochformat) stehen die
  Blöcke halb oder voll breit nebeneinander, ihre Höhe richtet sich nach dem Inhalt; sehr schmal eine Spalte. Die
  gezogenen Größen gelten im breiten Fenster. Kopfzeile und Ränder werden schmaler, Datum und Statuspillen weichen
  bei Platzmangel, die Mindestschrift ist etwas größer.

## 2026.10.49 – 2026-10-21

- Admin-Ansicht: Eingebettete Seiten von Home Assistant mit eigenem Zurück-Pfeil (Editoren, Verlauf von
  Automationen, Geräteseiten) ohne zusätzliche Kopfzeile; der Pfeil von Home Assistant führt zurück ins Dashboard.
  Seiten ohne eigenen Pfeil (z. B. Verlauf einer Entität) behalten die Kopfzeile mit Zurück.

## 2026.10.48 – 2026-10-21

- Admin-Ansicht: Seiten von Home Assistant, die aus einer Seite des Dashboards geöffnet werden (Editor und Verlauf
  einer Automation, Skript, Gerät, Verlauf einer Entität), erscheinen als Unterseite mit Zurück-Knopf und Titel.
  Der Zurück-Pfeil von Home Assistant im Editor führt jetzt ebenfalls zurück auf die Seite des Dashboards statt in
  die Übersicht von Home Assistant.

## 2026.10.47 – 2026-10-21

- Admin-Ansicht: Schnellsuche wie in Home Assistant. Strg+K oder „e“ sucht über Seiten des Dashboards, Seiten von
  Home Assistant, Bereiche, Geräte, Automationen, Skripte und alle Entitäten; „c“ (oder „>“ vor dem Suchbegriff)
  zeigt Befehle: Automationen, Skripte, Szenen, Vorlagen und Gruppen neu laden, alle YAML neu laden, Home Assistant
  neu starten (mit zweitem Enter zur Bestätigung). Der Suchknopf in der Kopfzeile öffnet sie ebenfalls.
- Neue Seite „Automationen“: nach Kategorien gruppiert mit Labels, Suche, Filter aktiv/deaktiviert; je Automation
  ein- und ausschalten, jetzt ausführen, Verlauf der Ausführungen, bearbeiten (Editor von Home Assistant im
  Dashboard), „Neue Automation“.
- Neue Seite „Entitäten und Geräte“: Entitäten suchen und nach Domäne oder Status filtern, ausblenden oder
  einblenden, deaktivieren oder aktivieren, zum Gerät springen; Geräte suchen, deaktivieren, öffnen.
- Entitäten-Dialog in der Admin-Ansicht: Zeile „Verwaltung“ mit Ausblenden, Deaktivieren, Gerät, Verlauf und bei
  Automationen und Skripten „Bearbeiten“.

## 2026.10.46 – 2026-10-21

- Admin-Ansicht und eigene App: Eingebettete Seiten von Home Assistant (Einstellungen, Karte, Energie …) laufen im
  Modus „Seitenleiste immer ausblenden“; der leere Streifen, wo sonst die Seitenleiste steht, entfällt. Home Assistant
  im normalen Browserfenster bleibt unverändert.

## 2026.10.45 – 2026-10-21

- Eigene App: Ingress-Sitzung über die WebSocket-Verbindung wie im Frontend von Home Assistant; der REST-Weg ergab
  „Ingress-Sitzung nicht erhalten (HTTP 401)“. Die Startseite lädt ihr Skript mit Versionsnummer, damit der Browser
  nach einem Update nicht die alte Fassung verwendet.

## 2026.10.44 – 2026-10-21

- Eigene App: Adresse ist `/local/pm-dashboard/index.html` (Home Assistant liefert unter `/local/` keine
  Ordneransicht, `/local/pm-dashboard/` ergab „403: Forbidden“). Link in „System“ und Startadresse der App angepasst.

## 2026.10.43 – 2026-10-21

- Neu: PM Dashboard als eigene App unter `http://<Home-Assistant>/local/pm-dashboard/` (die App legt die Startseite
  beim Start dort ab). Vollbild ohne Oberfläche von Home Assistant, als App installierbar (bei HTTPS), Anmeldung mit
  dem Konto von Home Assistant (dieselbe Anmeldung wie im Browser), hält den Ingress-Zugang selbst offen. Nur für
  Administratoren. In der Seite „System“: „Als eigene App öffnen“.
- Admin-Ansicht: Einstellungen, Karte und Energie von Home Assistant sowie Music Assistant als eigene Seiten in der
  Modulleiste, eingebettet ohne die Seitenleiste von Home Assistant; auch die Sprünge aus „System“ öffnen jetzt im
  Dashboard. Das Terminal nutzt denselben Weg und läuft auch in der eigenen App.
- Admin-Ansicht, Räume: neue Raumkacheln (Startseite und Seite „Räume“) mit Temperatur, Feuchte, Zuständen
  (offen, heizt, Medien, Bewegung) und einem Schalter für alle Lichter des Raums; Namen werden nicht mehr abgeschnitten.

## 2026.10.42 – 2026-10-21

- Admin-Ansicht, Startseite: Raster aus 12 Spalten; im Modus „Anpassen“ lässt sich jeder Block am Griff unten rechts
  frei in Breite und Höhe ziehen (rastet ein, Größe als „Spalten × Zeilen“). Der Inhalt richtet sich nach der
  Blockgröße: Klima als kompakte Zeilen (Ist, Zustand, Soll mit − und +), Räume zu zweit nebeneinander, Kacheln und
  Listen passen sich an, zu viel Inhalt scrollt im Block. Lücken füllen sich automatisch. Gespeichert als
  `block:breite:höhe`; Anordnungen aus 2026.10.41 werden übernommen.
- Admin-Ansicht: Modulseiten ohne eigene Kopfzeile (die Modulleiste zeigt, wo man ist); die Kopfzeile erscheint nur
  noch mit Reitern oder Zurück-Knopf.
- Neu: Dateimanager in der Admin-Ansicht (Seite „Dateien“). Ordner: Home Assistant (Konfiguration), share, media,
  App-Konfigurationen, ssl und backup, alle mit Schreibrecht. Ordner durchsuchen, Dateien hochladen (mehrere, auch
  per Ziehen und Ablegen, mit Fortschritt), herunterladen (Ordner als ZIP), Textdateien bearbeiten (Strg+S speichert,
  Schutz vor Überschreiben fremder Änderungen), Ordner und Dateien anlegen, umbenennen, löschen (mit Bestätigung).
  Nur für Administratoren: Die App prüft bei jeder Anfrage den angemeldeten Benutzer über Home Assistant; über den
  Panel-Port ist der Dateimanager nicht erreichbar.
- Eilmeldung am Wandpanel: Karte und Dialog zeigen die volle Schlagzeile statt der auf 34 Zeichen gekürzten Zeile
  der Hinweisvorlage; der Dialog zeigt zusätzlich den ganzen Artikeltext der Tagesschau (lädt die App nach).

## 2026.10.41 – 2026-10-21

- Neu: Admin-Ansicht am PC. Der Eintrag in der Seitenleiste von Home Assistant heißt jetzt „PM Dashboard“ und
  öffnet statt des Editors eine eingebettete Ansicht (Seitenleiste bleibt sichtbar): links alle Module des Panels,
  oben Uhr, Wetter, Anwesenheit, Status, Suche (Taste /) und Meldungen, darunter eine anpassbare Startseite.
- Startseite aus Blöcken: Aufmerksamkeit, Hinweise, Türen, Klima, Räume, Schnellzugriff, Energie, Pakete, Medien,
  Termine, Einkauf, Angebote, Sicherheit. „Anpassen“ ordnet, verbreitert (1–3 Spalten), blendet aus und ein;
  gespeichert in `admin_start`.
- Admin-Seiten: Türdienst (alle Nachrichten mit Abschrift und Wiedergabe, Einstellungen, Haustür öffnen), System
  (Systemzustand, Verbindungen, Meldungen, Sprünge in die Einstellungen von Home Assistant), Terminal (App „Advanced
  SSH & Web Terminal“ eingebettet) und Editor (bisheriger Editor, auch unter `…/editor`).
- Am PC kein Ruhezustand, keine Rückkehr zur Startseite nach Zeit; Klicks am PC wecken das Wandpanel nicht mehr.
  Klingeln erscheint als Hinweis unten rechts statt als Vollbild.

## 2026.10.40 – 2026-10-21

- Türdienst: Ablage nach Tagen, je Tag ein Ordner mit `wav` und `json` getrennt
  (`Haustüraufnahme/2026-10-21/wav/…`, `…/json/…`). Vorhandene Aufnahmen werden beim Start einsortiert, leere
  Ordner beim Aufräumen der ältesten Nachrichten entfernt.

## 2026.10.39 – 2026-10-21

- Türdienst: Vorlauf vor der Begrüßung (Vorgabe 3 s, im Editor einstellbar). Ring schaltet die Leitung an der Tür erst
  nach dem Verbindungsaufbau durch; bisher ging der Anfang der Begrüßung verloren. Das Protokoll nennt die gemessenen
  Zeiten bis zur Verbindung und zum ersten Ton von der Tür.
- Türdienst: Nachrichten liegen jetzt auf dem Netzlaufwerk unter `/media/Fileshare_Media/Haustüraufnahme`
  (`pforte_ordner`, im Editor einstellbar). Ohne eingehängte Freigabe bleibt es beim lokalen Ordner; vorhandene lokale
  Aufnahmen werden beim Start verschoben.

## 2026.10.38 – 2026-10-21

- Türdienst: moderne Grußformeln ohne „Grüß Gott“ (Guten Morgen/Tag/Abend, „… und herzlich willkommen“), modernere
  Warteformeln mit „Einen Moment bitte, ich melde Sie im Haus an.“; der Anrufbeantworter hat eine feste Ansage.

## 2026.10.37 – 2026-10-21

- Türdienst: Wird die Haustür geöffnet (`button.haustur_tur_offnen` oder `lock.haustur_lock`), endet er sofort, auch
  ohne angenommenes Gespräch: Melodie aus, kein Anrufbeantworter, kein Push.
- Nachrichten am Panel anhören: Die Meldung „Nachricht an der Haustür“ hat einen Knopf „Anhören“; auf der Seite
  Sicherheit steht unter „Zugang“ die Liste „Nachrichten an der Haustür“ (die letzten 10 mit Zeit, Länge, Abschrift).
- Förmliche, abwechselnde Ansagen: Gruß nach Tageszeit (Morgen, Mittag, Nachmittag, Abend, Nacht; „Grüß Gott“ wie in
  Bayern und Franken üblich), dazu wechselnde Warte- und Anrufbeantworter-Formeln, nie zweimal hintereinander gleich.
  Eigene Texte im Editor haben weiter Vorrang; die festen Texte von 2026.10.36 gelten als nicht eingestellt.

## 2026.10.36 – 2026-10-21

- Türdienst an der Haustür: Klingelt es, nimmt die App das Gespräch selbst an (eigene WebRTC-Gegenstelle über
  PM Ring Intercom). Der Besucher hört „Guten Tag. Bitte warten Sie, Sie werden verbunden.“ (Piper, Jarvis), danach
  die Wartemelodie „Abendglocke“. Nach 30 Sekunden ohne Annahme – sofort, wenn niemand zu Hause ist – übernimmt der
  Anrufbeantworter: Ansage, Signalton, Aufnahme bis Stille oder 60 Sekunden. Die Aufnahme liegt unter
  `/media/pm_panel_studio/haustuer`, die Spracherkennung schreibt sie ab, die Abschrift kommt per Push und als
  Meldung am Panel; zusätzlich das Ereignis `pm_panel_studio_haustuer`.
- Übernahme jederzeit: „Sprechen“ am Panel beendet die Sitzung der App sofort und verbindet das Panel; nimmt jemand
  in der Ring-App an, beendet Ring die Sitzung der App, der Türdienst hört auf. Öffnen der Haustür beendet ihn still.
- Auslöser ist `binary_sensor.haustur_klingelt_panel` (folgt dem ring-mqtt-Sensor `binary_sensor.haustur_ding`, rund
  0,4 s statt 30–120 s; nicht bei bereiter Klingelöffnung).
- Einstellungen im Editor: Türdienst an/aus, Wartezeit bis zum Anrufbeantworter, längste Nachricht, beide Ansagetexte,
  Push-Empfänger und Spracherkennung.
- Neu im Image: aiortc und PyAV (WebRTC, Tonumwandlung); die App bindet `/media` ein.

## 2026.10.35 – 2026-10-18

- Medien: Fernseher mit Bildschirmbild (Android-TV-Integration) erscheinen unter „Läuft gerade“ auch dann, wenn sie
  nur „Bereit“ melden – der Fire TV Stick mit Fire OS 8 meldet beim Schauen kein „Spielt“. Kompakte Medienkarten
  zeigen das Bild ebenfalls.
- Räume, Geräte: Der Schalter zu einem Wake-on-LAN-Knopf (z. B. „Main PC“ zu „Main PC starten“) steht direkt daneben;
  Einstellungen der Echos (Amazon Kids, Bitte nicht stören) erscheinen dort nicht mehr.
- Rechner-Schalter: Nach dem Tippen „Fährt hoch …“ bzw. „Fährt herunter …“ bis zu 4 Minuten, statt nach 8 Sekunden
  „reagiert nicht“ und Zurückspringen. Der Zustand kommt erst über den Ping-Sensor (rund 1–2 Minuten).

## 2026.10.34 – 2026-10-17

- Meldungen: „Bestätigen“ und die Knöpfe eines Popups nehmen die Meldung jetzt sofort aus Glocke und Feed. Bisher
  wurde nur der Knopf in Home Assistant gedrückt; die Meldung blieb stehen, bis die Automation sie schloss (Kohle bis
  zu 60 s später, andere Automationen teils gar nicht).

## 2026.10.33 – 2026-10-17

- Meldungen ließen sich teilweise nicht mit „OK“ schließen: Das ausgeblendete Overlay des Sprachassistenten lag
  unsichtbar über dem unteren Bildschirmbereich (seit 2026.10.29) und fing die Tipps ab. Es ist jetzt wirklich
  ausgeblendet und nimmt ohne Anzeige keine Berührungen mehr an.

## 2026.10.32 – 2026-10-14

- Sprachassistent: Die Antwort wird jetzt vorgelesen. Home Assistant meldet Antwortton und Laufende gleichzeitig; das
  Panel verwarf den Ton, weil der Lauf schon beendet war.
- Weckwort: Die letzte halbe Sekunde vor der Erkennung geht mit an die Spracherkennung, damit der Satzanfang direkt
  nach „Hey Jarvis“ nicht verloren geht.

## 2026.10.31 – 2026-10-14

- Weckwort: Ruhezeit standardmäßig aus (bisher 23–6 Uhr); eine gespeicherte Ruhezeit wird einmalig zurückgesetzt.
  Die Einstellung bleibt im Editor erhalten.

## 2026.10.30 – 2026-10-14

- Tonkette überarbeitet (Kratzen behoben): Die tanh-Sättigung entfällt, Verstärkungen gehen nur noch von 25 bis 400 %
  (100 % = unverändert). Die hohen Werte bis 800 % glichen eine zu niedrige Systemlautstärke des Panels aus und
  übersteuerten, sobald diese wieder normal stand. Gespeicherte Verstärkungen werden einmalig auf die neuen Vorgaben
  zurückgesetzt (Gegensprechen 150 %, alles andere 100 %). Piper-Ansagen laufen ohne Ausgleich; beim Gegensprechen und
  Telefon wird der automatische Aufholpegel des Ausgleichs wieder abgezogen. Präsenzanhebung +3 statt +6 dB, Begrenzer
  bei −3 dBFS.
- Weckwort für den Sprachassistenten: Wandpanels hören dauerhaft mit, die Erkennung übernimmt openWakeWord in Home
  Assistant (Vorgabe „Hey Jarvis“). Nach dem Weckwort ein kurzer Doppelton, dann wie beim Mikrofon-Knopf. Ein Punkt
  am Knopf zeigt, dass gelauscht wird. Ruhezeit (Vorgabe 23–6 Uhr), Pause während Anrufen, nie in der Vorschau im
  Editor. Andere Weckwörter der Engine (etwa „Alexa“) werden verworfen.

## 2026.10.29 – 2026-10-14

- Ansagen über das Panel: Neues Skript „Panel-Ansage sprechen“ (`script.panel_ansage`, Felder `text`, optional
  `titel`, `engine`, `stimme`). Die App lässt Home Assistant den Text sprechen – Vorgabe Piper mit der Stimme Jarvis
  (`tts.piper`, `de_DE-jarvis-medium`) – und spielt den Ton über die Lautsprecher und die Tonkette des Panels ab; der
  Text erscheint kurz als Einblendung. Neuer Pegel „Lautstärke Ansagen und Assistent“ im Editor; abschaltbar über den
  Kartentyp `ansage` in „Karten aus“.
- Heimkomm-Briefing (Person A und Person B) spricht jetzt über das Panel im Flur statt über die Echos. „Alles stumm“
  unterdrückt die Ansage weiterhin; Popup, Push und Panel-Meldungen bleiben unverändert.
- Sprachassistent am Panel: Mikrofon-Knopf neben der Glocke. Antippen startet eine Assist-Pipeline (Vorgabe
  „Home Assistant Cloud“, wählbar im Editor, z. B. „Nur Lokal“ mit faster-whisper); das Panel schickt 16-kHz-Ton,
  Home Assistant erkennt das Sprechende selbst. Erkannter Text und Antwort erscheinen unten im Overlay, die Antwort wird
  gesprochen. Erneutes Tippen beendet die Eingabe oder schließt das Overlay. Während eines Telefonats gesperrt.

## 2026.10.29 – 2026-10-14

- Ruhigerer Telefon-Klingelton „Marimba und Harfe“: vier weiche Töne C–E–G–E in mittlerer Tonlage mit
  Marimba-Anschlag und Harfenausklang, alle 3,5 Sekunden (bisher ein hohes „Ti-ta“ bei 1,4–1,9 kHz).

## 2026.10.28 – 2026-10-14

- Verpasste Anrufe: Ein eingehender Anruf, den niemand am Panel annimmt, erscheint als Feed-Karte „Verpasster Anruf“
  (je Nummer eine Karte mit „n×“, Ring über 2 Stunden, Knöpfe „Zurückrufen“ und „Erledigt“). Nicht gezählt werden am
  Panel abgelehnte und an einem anderen Telefon angenommene Anrufe (CANCEL mit `Reason: SIP;cause=200` der FRITZ!Box).
  Die Liste liegt in `/data/telefon_verpasst.json` und gilt nur für den laufenden Tag. Neue Panel-Anfrage
  `telefon_verpasst_erledigt`; der Editor kann die Karte abschalten (`verpasst`). Feed-Karten können jetzt Knöpfe tragen.
- Halo beim Klingeln: Drei grüne Wellen laufen vom Rand der Anrufkarte nach außen, solange es klingelt.
- Halo statt Randblinken bei kritischen Meldungen: Das Blinken des Bildschirmrands entfällt. Stattdessen sendet das
  Popup bei `kritisch` (rot) und `zeitkritisch` (gelb) drei Wellen aus seinem Rand. Beides entfällt bei abgeschalteten
  Animationen und mit `prefers-reduced-motion`.

## 2026.10.27 – 2026-10-14

- Lauter auf den Lautsprechern des Panels: Die Tonkette schneidet Tiefen unter 300 Hz ab (die kleinen Lautsprecher
  geben sie kaum wieder, sie kosten aber Aussteuerung) und hebt den Bereich um 2,8 kHz um 6 dB an. Haustür-Gong eine
  Oktave höher mit kräftigeren Obertönen und kurz stehendem Ton, Telefon-Klingelton bei 1,4–1,9 kHz, ebenfalls mit
  stehendem Ton. Hinweis in DOCS (Kiosk), wie sich die Systemlautstärke des Surface über 100 % anheben lässt.
- Telefonbuch aktuell: Das Panel lud die Kontakte bisher nur einmal nach dem Start. Jetzt holt die App das
  FRITZ!Box-Telefonbuch bei jedem Öffnen der Kontakte neu (höchstens alle 30 Sekunden), sonst alle 5 Minuten
  (bisher 15).

## 2026.10.26 – 2026-10-14

- Alle Töne deutlich lauter: Die Verstärkung saß bisher vor einem Kompressor mit -30 dB Schwelle, der sie fast
  vollständig wieder wegnahm (Klingelton bei 300 % nur rund 2 dB lauter als ohne Verstärkung). Neue Kette: Pegel je Art
  mit Verstärkung, weiche Sättigung, Begrenzer kurz unter 0 dBFS. Sprache (Gegensprechen, Telefon) wird vorher
  ausgeglichen. Gemessen: Klingelton rund 7 dB, Telefon rund 9 dB lauter. Der Klingelton des Telefons läuft mit
  höherem Grundpegel über dieselbe Kette.

## 2026.10.25 – 2026-10-14

- Ruhezustand wieder erreichbar: Blieb die Entfernung einer Heimfahrt länger als zehn Minuten gleich, warf die
  Heimweg-Karte einen Fehler, der den Takt der App beendete. Danach wechselte das Panel nie mehr in Ruhe oder
  Nachtabdunklung. Die Karte ist korrigiert; Fehler im Takt werden protokolliert und beenden ihn nicht mehr, die
  Ruhe-Prüfung läuft unabhängig weiter.
- Telefon: Das Panel arbeitet als eigenes IP-Telefon an der FRITZ!Box (neue App-Optionen `telefon_server`,
  `telefon_benutzer`, `telefon_passwort`, optional `telefon_externe_adresse`, `fritz_benutzer`, `fritz_passwort`;
  UDP-Ports 5062 und 40000–40003). Neues Modul „Telefon“ mit Favoriten (Editor), Kontakten aus dem FRITZ!Box-
  Telefonbuch, Tastatur und Anrufliste. Eingehende Anrufe zeigen eine Anrufkarte mit Klingelton (Ablehnen,
  Minimieren, Annehmen); im Gespräch Dauer, Stumm, Tastentöne, Minimieren und Auflegen. Minimiert liegt der Anruf als
  grüne Zeile in der Live-Kapsel, auch auf der Startseite. Die Haustür hat Vorrang; *Sprechen* schaltet das Telefon
  stumm. Der Gesprächston läuft über die bestehende Panel-Verbindung. Home Assistant erhält bei jedem Wechsel das
  Ereignis `pm_panel_studio_anruf`. Einrichtung: DOCS, Abschnitt „Telefon“.
- Verstärker für alle Töne: Hinweis-, Alarm- und Klingelton laufen über eine gemeinsame Kette mit Kompressor. Neue
  Einstellungen „Verstärkung aller Töne“ (`ton_verstaerkung`, 100–800 %, Standard 300) und „Lautstärke Telefon“
  (`telefon_lautstaerke`, Standard 400). Das Gegensprechen nutzt dieselbe Kette mit eigenem Regler.
- Stundenplan: Einträge aus den Kalendern in `stundenplan_kalender` (Standard `calendar.universitat`) erzeugen keine
  „Als Nächstes“-Karten und stehen nicht im Vorausblick. Stattdessen zeigt von 5:30 bis 9:00 Uhr eine eigene Feed-Karte
  die Einträge des Tages (im Editor abwählbar).
- Vorausblick „Morgen“ von 20:00 bis 01:00 Uhr (bisher 21–24 Uhr); nach Mitternacht als „Heute“.
- Schlankere Menüleiste: nur Symbole, beschriftet ist der geöffnete Eintrag. Direkt sichtbar sind „Start“ und die
  ersten `dock_anzahl` Module (Standard 6, Editor 3–12), die übrigen hinter „Mehr“.
- Status-Pillen für Haus-Modi: Solange „Person C ist da“, „Alles stumm“, „Person B lernt“, „Kohle stumm“ oder „Wohnung leer“
  an sind, erscheinen sie als Pille in der Statuszeile; ein Tipp öffnet die Details. Liste im Editor (`status_modi`).
- Rams-Karte: Der Spielstand passt in den Ring (Teamlogos darüber), Hinweise wie Verlängerung stehen darunter. Ring
  bei Sieg grün, bei Niederlage rot, live in Rams-Gold mit dem Spielfortschritt (führend hell, zurück gedämpft).

## 2026.10.24 – 2026-10-13

- Gegensprechen lauter: Der Ton von der Haustür läuft jetzt über einen Verstärker mit Kompressor, der Spitzen
  abfängt. Neue Einstellung „Lautstärke Gegensprechen“ im Editor (100–800 %, Standard 400 %); sie wirkt auch
  während eines laufenden Gesprächs. Mikrofon- und Sprachlautstärke der Intercom stehen bereits auf dem Maximum.

## 2026.10.23 – 2026-10-09

- Müll-Karte ohne Sondermüll: Sondermüll- und Schadstoffabholungen erscheinen nicht mehr im Feed. Stehen am selben
  Tag weitere Tonnen an, bleibt die Karte mit diesen; ist es nur der Sondermüll, entfällt sie.

## 2026.10.22 – 2026-10-09

- Neue Feed-Karte „Pakete“: Sie zeigt die Sendungen aus `sensor.pakete` (normalisierter Paket-Sensor aus der Integration
  Parcel). Die Karte erscheint, solange Sendungen aktiv sind oder heute etwas zugestellt wurde. Der Ring zeigt die
  Stufe der ersten Sendung (angekündigt, unterwegs, in Zustellung, zugestellt; Anteil Stufe von 4), die Zahl darin die
  aktiven Sendungen. Darunter stehen bis zu fünf Zeilen mit Versender und „Titel · Status, Tag Zeitfenster“
  (heute, morgen, sonst „Mo 12.10.“), der Rest als „+n weitere“. Relevanz: in Zustellung 75, Problem (Zustellversuch,
  Problem) 70, heute erwartet oder abholbereit 60, sonst 40, nur noch heute Zugestelltes 30. Ein Tipp öffnet ein
  Popup mit allen Sendungen: Versender, Titel, Stufenleiste mit vier Schritten (ein Problem färbt den Schritt rot),
  erwarteter Tag und Zeitfenster, letztes Ereignis mit Ort und Zeit sowie die Sendungsnummer. Das Popup folgt dem Sensor
  und schließt, sobald die Karte verschwindet. Die Attribute des Sensors kommen je nach Auswertung der Vorlage als
  Liste oder als Text an; beides wird gelesen. Im Editor unter „Pakete“ abwählbar.
- Neue App-Option `pakete_entitaet` (Standard `sensor.pakete`, leer = keine Paketkarte). Der Standard gilt auch, wenn die
  gespeicherten App-Optionen die Option noch nicht enthalten.
- Die Hinweiszeilen `paket` (Paket heute) und `spueler` (Geschirrspüler läuft) aus dem Hinweis-Sensor erscheinen nicht
  mehr als Karte, weil es dafür eigene Karten gibt („Pakete“ und „Spülmaschine“). `paket` wird nur unterdrückt, solange
  `pakete_entitaet` gesetzt ist; bei leerer Option bleibt die Hinweiszeile. „Fertig“ bleibt unverändert.
- Die Karte „Spülmaschine“ zeigt jetzt auch den Zustand „Eingriff nötig“ (ActionRequired), den bisher nur die
  Hinweiszeile meldete.
- Fehlerhafte Fremddaten im Paket-Sensor (unlesbare Attribute, unmögliche Zeitangaben) lassen den Feed nie ausfallen;
  im Zweifel fehlt nur die Paketkarte, der Fehler steht im Protokoll.

## 2026.10.21 – 2026-10-09

- Neue Feed-Karte „Heimweg“: Ist Person A oder Person B auf dem Weg nach Hause (Proximity-Integration meldet „towards“,
  Start mindestens 1 km entfernt), zeigt die Karte die verbleibenden Kilometer im Ring und eine geschätzte
  Ankunftszeit. Der Ring füllt sich mit der zurückgelegten Strecke und ist bei 0 km voll. Die Ankunftszeit folgt
  aus der gemessenen Annäherung der letzten Minuten (ohne Messung: 50 km/h auf der Straße). An der Ampel bleibt die
  Karte stehen, bei einem Umweg ruht sie, bei Ankunft verschwindet sie. Relevanz 65, in den letzten 5 Minuten 90.
  Im Editor unter „Heimweg“ abwählbar.

## 2026.10.20 – 2026-10-09

- Klingelton am Haustür-Overlay: Sobald das Overlay „Haustür“ wegen eines Klingelns erscheint, spielt das Panel ein
  zweitöniges „Ding-Dong“ (eigene Web-Audio-Synthese, keine Datei; klar vom dreistimmigen Alarm-Gong unterscheidbar).
  Er klingelt einmal und nach etwa 4,5 Sekunden ein zweites Mal, solange das Overlay offen ist und kein Gespräch läuft.
  Ein erneutes Klingeln bei offenem Overlay klingelt erneut (mindestens 3 Sekunden Abstand); dafür zählt der Server
  im Ereignis ein neues Feld `klingel` hoch. Nach einem Neuladen oder Reconnect merkt sich das Panel nur den Zähler und
  bleibt stumm, damit ein App-Update nicht klingelt.
- Der Klingelton ist bewusst „immer voll“: `alles_stumm`, Person C, Person B lernt und die Nacht unterdrücken ihn nicht.
  Neue Einstellungen im Editor: „Lautstärke Klingelton“ (`klingel_lautstaerke`, 5–100, Standard 100) und ein Schalter
  „Klingelton beim Haustür-Overlay“ (`ton_klingel`, Standard an), damit er abschaltbar bleibt.
- Der Ton endet sofort, wenn das Overlay schließt oder ein Gespräch beginnt, damit das Mikrofon ihn nicht aufnimmt.
  „Haustür testen“ im Editor spielt den Klingelton ebenfalls. Alarmton, Meldungen und das übrige Overlay bleiben
  unverändert; Overlays für Person und Ereignis klingeln nicht.

## 2026.10.19 – 2026-10-09

- Termine im Feed ohne Müllabfuhr: Die Einträge des Abfuhrkalenders (Waste Collection Schedule) erscheinen nicht mehr
  in den Terminkarten und in der Karte „Morgen“; die Müllabfuhr hat ihre eigene Karte. Im Kalender-Modul bleiben sie.

## 2026.10.18 – 2026-10-09

- Wetterwarnungen: je Wettergefahr nur noch eine Karte. Der DWD meldet dieselbe Lage oft mehrfach – gestaffelt
  (Windböen, Sturmböen), zugleich als aktuelle Warnung und als Vorabinformation oder für mehrere Regionen; das ergab
  zwei oder drei fast gleiche Karten. Jetzt fasst das Panel Gewitter, Wind, Regen, Schnee, Glätte, Frost, Nebel, Hitze
  und Tauwetter zusammen: höchste aktive Stufe als Titel, Zeitraum bis zum spätesten Ende, weitere Stufen als
  „zeitweise …“ und eine höhere Vorabinformation als „später möglich: … (Stufe n)“. Eine reine Vorabinformation
  erscheint nur, wenn zur selben Gefahr nichts Aktives vorliegt.
- Die Karte „Wetterwechsel“ entfällt, solange der DWD vor Gewitter, Regen oder Schnee warnt.

## 2026.10.17 – 2026-10-09

- Musik-Karte: Sie erschien, obwohl in Music Assistant nichts lief. Alexa-Geräte melden dort oft dauerhaft „playing“,
  entweder ganz ohne Titel oder mit einem Titel, der nach dem Start auf 0:00 stehen bleibt. Solche Player zeigen
  keine Karte mehr (ohne Titel sofort, bei stehender Position nach 90 Sekunden).

## 2026.10.16 – 2026-10-08

- Räume: Die Geräte-Box zeigt höchstens sechs Einträge; Schreibtisch und Serverschrank fielen im Büro hinten heraus.
  Gesicherte Hauptschalter stehen jetzt direkt nach „PC starten“ vorn. Die Relais der NS-Panels Bad und Büro sind in
  Home Assistant ausgeblendet und erscheinen nicht mehr.
- Wohnzimmer: Der Hauptschalter „Wohnzimmer“ (`switch.wohnzimmer_wohnzimmer`) ist gesichert wie die Büro-Schalter,
  mit eigener Freigabe `input_boolean.wohnzimmerstrom_schaltfreigabe`.
- Wetter auf der Startseite: Regnet es gerade, steht hinter der Regenwahrscheinlichkeit die gemessene Menge des
  Regenradars (`sensor.niederschlag_lokal`, z. B. „Regen 70 % · 0,2 mm“). Bei 0 mm entfällt sie.
- Live-Kapsel: Beim Rams-Spiel stand der Spielstand doppelt; rechts stehen jetzt Viertel und Spieluhr.

## 2026.10.15 – 2026-10-07

- Kamera: Das Livebild blieb in Detailansicht und Benachrichtigungs-Popup leer. Die Kamerafläche trägt die Klasse
  „live“, und die Regeln der Live-Kapsel galten für jedes Element mit dieser Klasse (ausgeblendet, fixiert). Die
  Kapsel-Regeln gelten jetzt nur noch für die Kapsel selbst (`#live`); damit kann die Klasse nirgends mehr
  kollidieren.
- Termine: Der Kalender der Workday-Integration (Arbeitstage) erscheint nicht mehr als Termin, weder in den
  Terminkarten noch in der Vorschau für morgen oder im Kalender-Modul.

## 2026.10.14 – 2026-10-07

- Haustür-Overlay ohne Kamerabild: An der Haustür gibt es keine Kamera, die Ereignis-Kamera hängt an der
  Wohnungstür. Das Overlay zeigt dort jetzt „Es klingelt an der Haustür“ statt einer leeren Fläche.
- Das Panel lädt sich nach einem Update der App selbst neu. Bisher lief im offenen Browser der alte Code weiter;
  beim ersten Klingeln nach 2026.10.12 fehlte deshalb „Sprechen“, und „Tür öffnen“ öffnete den allgemeinen
  Türöffner (Wohnungsschloss) statt der Haustür.
- Energiefluss: Der Fluss verschwand nach der ersten Live-Aktualisierung (nach etwa 2 Sekunden). Er setzte dabei die
  Klasse „live“, die seit 2026.10.x der Live-Kapsel gehört und Elemente ohne „sichtbar“ ausblendet und verkleinert.
  Der Energiefluss nutzt jetzt „fluss-live“.

## 2026.10.13 – 2026-10-07

- Rams-Aktivität aus dem Lovelace-Dashboard: Der Feed zeigt eine Spielkarte nach `sensor.la_rams` (TeamTracker/ESPN),
  sichtbar am Spieltag (`binary_sensor.rams_spieltag`), während des Spiels und bis 12 Stunden nach Spielende.
  Vorschau („Rams vs Bills“, Anpfiff in Ortszeit, TV), live („Rams 21 : 17 Bills“, Viertel, Uhr, Down & Distance) und
  Endstand (Sieg/Niederlage/Unentschieden) mit Badge UPCOMING, ● LIVE und FINAL. Relevanz: live 85, am Spieltag 50,
  danach 20. Antippen öffnet die Spieldetails (Logos, Kickoff, Stadion, Ort, TV, Bilanz, Saison, letzter Spielzug).
  Während des Spiels steht der Spielstand zusätzlich in der Live-Kapsel auf den Unterseiten. Mit
  „karten_aus: rams“ lässt sich die Karte ausblenden.
- Die Teamlogos kommen direkt von ESPN: Die Content-Security-Policy erlaubt Bilder jetzt zusätzlich von
  `https://a.espncdn.com` (sonst nichts). Ohne Logo zeigt die Karte das Teamkürzel in Teamfarbe.
- Büro: Die neuen Steckdosen „Schreibtisch“ (`switch.schreibtisch`) und „Serverschrank“ (`switch.serverschrank`)
  stehen unter derselben Schaltfreigabe wie der Büro-Hauptschalter (`input_boolean.burostrom_schaltfreigabe`).
  Die Standard-Freigaben gelten jetzt auch dann, wenn gespeicherte Einstellungen eigene Freigaben enthalten.

## 2026.10.12 – 2026-10-07

- Gegensprechen an der Haustür: Klingelt die Ring Intercom (Integration PM Ring Intercom, neue Option
  `intercom_ausloeser`, Standard `binary_sensor.haustur_klingelt`), zeigt das Panel das Overlay „Haustür“ mit
  „Sprechen“. Das Gespräch läuft über WebRTC direkt zwischen Panel und Ring; die App vermittelt nur den Aufbau.
  „Tür öffnen“ öffnet dort die Haustür (`haustueroeffner`). Während des Gesprächs bleibt das Overlay offen.
- Editor: Knopf „Haustür testen“.
- Kiosk-Anleitung: Chromium-Parameter für das Mikrofon über `http://…:8098`.

## 2026.10.11 – 2026-10-07

- Haushaltsgeräte: Zimmerreinigung für den Roborock. Unter der Karte die Zimmer antippen; die Nummer zeigt die
  Reihenfolge, „n Zimmer reinigen“ startet `vacuum.clean_area` mit genau dieser Reihenfolge. Grundlage ist die
  Bereichszuordnung des Roboters in Home Assistant (Küche, Flur, Badezimmer, Büro, Schlafzimmer, Wohnzimmer).

## 2026.10.10 – 2026-10-07

- Haushaltsgeräte: Die Restzeit des Geschirrspülers stimmt wieder. Seine Restzeit kommt als reine Sekundenzahl (z. B.
  „7500“); das Panel las sie als Jahreszahl und zeigte Millionen Stunden. Unplausible Restzeiten über zwei Tage
  werden nicht mehr angezeigt.
- Haushaltsgeräte: Die Roborock-Karte füllt die Kachel aus. Das Panel schneidet den leeren Rand des Kartenbilds ab und
  zeichnet die Wohnung so groß wie möglich; die Kachel selbst bleibt gleich groß.

## 2026.10.9 – 2026-10-07

- Neuer Reiter „Haushaltsgeräte“: Waschmaschine und Geschirrspüler mit Fortschrittsring, rollender Restzeit, Phase,
  „fertig um“ und Quittieren; Live-Karte des Roborock mit seiner Position (während der Reinigung alle 5 s neu, weich
  überblendet), Status, Raum, Akku, Steuerung, Programme und Verbrauchsmaterial; weitere Geräte als Kacheln.
- Waschmaschine: Die Restzeit kommt aus „sensor.waschmaschine_programmende“ (Programmstart plus Gesamtdauer). Die
  LG-Integration meldet nach dem Start nur die Restzeit der aktuellen Phase; ohne den Sensor gilt der alte Wert.
- Reiterleiste: Passen nicht alle Reiter, blendet der Rand weich aus und der aktive Reiter bleibt sichtbar. Module
  können einen kurzen Reiternamen haben („Haushalt“).
- Releases: Ein GitHub-Workflow legt zu jeder neuen Version Tag und Release an und hat die fehlenden nachgetragen.

## 2026.10.8 – 2026-10-07

Konzept Stufe 4 nach den Apple Human Interface Guidelines, aufbauend auf dem Bewegungskonzept. Der Feed sieht aus
wie bisher.

- Meldungen in vier Stufen (`stufe`: passiv, aktiv, zeitkritisch, kritisch; `prioritaet` high/normal/low bleibt
  gültig). Passiv (auch `low`) nur unter der Glocke; aktiv weckt tagsüber; zeitkritisch weckt tagsüber mit kurzem Ton und gelbem
  Rahmenglühen; kritisch durchbricht Ruhe und Nacht. Nachts (Sonne unter dem Horizont) weckt nur kritisch.
- Feed nach Relevanz sortiert, Rotation bleibt; wichtigere Karten stehen etwas länger.
- Feed-Karten lassen sich wischen; das Sheet folgt beim Herunterziehen dem Finger und federt zurück oder schließt.
- Ein Raum schließt so, wie er aufgeht: zurück in seine Zeile bzw. Kachel.
- Live-Kapsel für laufende Timer auf Unterseiten (nicht auf der Startseite): Ecke unten rechts, frei verschiebbar,
  schwebt beim Loslassen in die nächste Ecke und merkt sich diese.
- Optimistisches Schalten: Kacheln springen sofort um, zeigen bei Verzögerung einen Warte-Kreis und kehren bei Fehler
  mit Hinweis zurück.
- Glas für Dock und Seitenkopf, konzentrische Radien, feste Schriftrollen.
- Neue Option „Lesbarkeit“: mehr Kontrast, Tippflächen ab 64 px, Zustände zusätzlich als Form.
- Lange Eilmeldungen werden auf der Karte nach vier Zeilen gekürzt.
- Entfernt: Lichtstrahl beim Aufwecken.

## 2026.10.7 – 2026-10-07

- Energie: Die Geräteliste zeigt die Leistung jedes Geräts live; sie ändert sich mit dem Leistungssensor, ohne dass
  die Seite neu aufgebaut wird. Der Verbrauch in kWh stammt weiter aus der Statistik.
- Feed: Eilmeldungen lassen sich antippen und öffnen einen Dialog mit der ganzen Meldung; solange er offen ist,
  dreht das Karussell nicht weiter.
- Feed: Termine erscheinen frühestens 3 Stunden vor Beginn als eigene Karte mit ablaufendem Countdown im Ring
  (h:mm:ss, unter einer Stunde mm:ss); mit Beginn verschwindet die Karte. Ganztägige Termine haben keinen Countdown.
- Feed: Von 21 bis 24 Uhr listet die Karte „Morgen“ die Termine des nächsten Tages (höchstens fünf, dann
  „+n weitere“), nur wenn es welche gibt.

## 2026.10.6 – 2026-10-07

- Neue Sektion „Musik“ für Music Assistant: Player-Liste (nur Music-Assistant-Player, keine Alexa-Zwillinge),
  „Läuft gerade“ mit Cover, Fortschritt, Steuerung und Lautstärke, Suche (Titel, Alben, Playlists, Interpreten,
  Radio; Antippen spielt, „Als Nächstes“ reiht ein) und Bibliothek (Zuletzt, Playlists, Radio). Erscheint nur, wenn
  Music-Assistant-Player vorhanden sind, und einmalig automatisch im Dock.
- Zähler und Timer: Kurze Zahlen stehen mittig im Ring, auch wenn die Beschriftung darunter breiter ist.
- Energiefluss: Die Lichtteilchen laufen bei Live-Aktualisierungen weiter, statt alle 2 s kurz zu verschwinden und
  neu zu starten.

## 2026.10.5 – 2026-10-07

- Wettersymbole: Kein Sprung mehr in der Animation. Das Symbol links, die Vorschau und das Symbol in Wetter- und
  Warnkarten wurden bei fast jeder Zustandsänderung neu aufgebaut und starteten dabei von vorn. Jetzt wird ein
  Symbol nur ausgetauscht, wenn sich das Wetter tatsächlich ändert; Temperatur und Texte ändern sich an Ort und Stelle.
- Regen, Schnee und Hagel: Tropfen und Flocken haben leicht unterschiedliche Laufzeiten, damit kein gleichmäßiger
  Takt erkennbar ist.

## 2026.10.4 – 2026-10-07

- Zugang: Das Schloss öffnet nicht mehr direkt. Halten mit Ring um den Finger (1 s) öffnet den Schloss-Dialog mit
  Verriegeln, Entriegeln und Öffnen; Entriegeln und Öffnen verlangen dort erneut 2 s Halten. Halten bricht beim
  Wischen nicht mehr ab (kein Verschieben der Seite während des Haltens).
- Zugang: Neue Option `haustueroeffner` (Standard `button.haustur_tur_offnen`). Die Gruppe zeigt Schlösser und
  Haustür-Öffner, jede Entität nur einmal; ist `tueroeffner` das Schloss selbst, erscheint es nicht mehr doppelt.
- Energie: Der Energiefluss zeigt die Live-Leistung in Watt aus den Leistungssensoren des Energie-Dashboards und
  nur die Geräte, die gerade verbrauchen (über 1 W). Er aktualisiert sich bei jeder Änderung, höchstens alle 2 s.
- Feed: „Als Nächstes“ (Termin in den nächsten 24 h) steht immer zusätzlich zu den übrigen Karten, auch neben einem
  laufenden Timer. „Alles in Ordnung“ erscheint, wenn sonst nichts läuft, jetzt auch im Ruhemodus.

## 2026.10.3 – 2026-10-07

- Energie: Geräte und Kaskaden folgen dem Energie-Dashboard von Home Assistant ohne Neustart. Ist die Seite offen,
  prüft sie jede Minute, ob dort etwas geändert wurde (neues Gerät, anderes vorgelagertes Gerät), und baut sich dann
  neu auf; die Verbrauchswerte erneuert sie alle 5 Minuten.
- Energie: Der Energiefluss steht über die ganze Breite unter den drei Spalten; die Seite scrollt.
- Laufende Timer (Kohle, Duschmodus, Spa, Geräte) rollen wie ein Zählwerk herunter, immer auf dem kürzeren Weg
  (0 → 9 rollt einen Schritt zurück). Die Zahl pulsiert dabei nicht mehr; nur der Kopfpunkt glimmt im Sekundentakt.

## 2026.10.2 – 2026-10-07

Bewegungskonzept vollständig umgesetzt (Stufen 1–3), dazu Unwetterwarnung, neue Feed-Regeln und animierte
Wettersymbole. Alle Animationen nutzen gemeinsame Tokens (`static/bewegung.css`) und folgen dem Schalter
„Animationen“ sowie `prefers-reduced-motion`.

- Stufe 1: Komet-Ring für alle Ringe (Verlauf in der Ringfarbe, leuchtender Kopfpunkt). Zahlenwalze statt
  Hochzählen, auch über die Tausenderstelle (999 → 1.000 rollt die neue Stelle herein, der Punkt blendet ein).
  Kacheln geben beim Tippen nach, Licht blüht vom Finger aus, beim Einschalten streicht ein Glanz darüber.
- Laufende Timer atmen im Sekundentakt: Die Zahl hebt und senkt sich, Ring und Kopfpunkt glimmen mit.
- Stufe 2: Kartenwechsel „Schichtwechsel“ (alte Karte tritt unscharf in die Tiefe, neue wird aufgedeckt; Kopf,
  Ring, Überschrift und Zeile folgen im Abstand von 80 ms). Halten mit Ring um den Finger und Federimpuls zur
  Bestätigung. Meldungen mit Priorität hoch fallen mit Feder herein und lassen den Bildschirmrand dreimal glühen.
- Stufe 3: Räume öffnen sich aus ihrer Kachel (View Transitions), Inhalte gestaffelt. Polarlicht im Ruhezustand
  (nachts aus), Weckstrahl beim Aufwachen. Lichtteilchen im Energiefluss, ihre Dichte folgt der aktuellen Leistung.
- Unwetterwarnung des DWD als eigene Feed-Karte vorn: Farbe nach Stufe (gelb, orange, rot, violett), Ring = Stufe
  von 4, im Ring das animierte Warnsymbol, ab Stufe 3 glüht der Kartenrand. Vorabinformationen folgen den aktiven
  Warnungen. Die knappe Warnzeile der Hinweisvorlage entfällt dafür.
- Feed-Regeln: Das Wetter erscheint nur noch vor einem Wechsel in den nächsten 3 Stunden („Regen ab 15 Uhr“,
  „Regen hört gegen 16 Uhr auf“). Ohne Hinweise bleibt der Feed im Ruhezustand leer; wach zeigt er „Alles in
  Ordnung“ und, falls vorhanden, den nächsten Termin der kommenden 24 Stunden.
- Wettersymbole links animiert: Regen fällt, Sonne pulsiert, Wolken ziehen, Nebelstriche wandern, Blitz schlägt ein.

## 2026.10.1 – 2026-10-07

Erste stabile Version (nicht mehr als experimentell gekennzeichnet). Versionen folgen ab jetzt dem Schema
Jahr.Monat.Nummer.

- Eigenes App-Symbol und Logo (Wandpanel mit Ringtimer) statt der Bilder von Klima Studio.
- Energie: neuer Energiefluss wie im Energie-Dashboard von Home Assistant. Gesamtverbrauch → Geräte → enthaltene
  Geräte, je Ebene mit „Nicht erfasst“; mit Netz, Solar oder Batterie im Energie-Dashboard zählt der Hausverbrauch.
  Grundlage sind allein die Energie-Einstellungen von Home Assistant; neue Zähler und Kaskaden („Vorgelagertes Gerät“)
  erscheinen ohne Änderung am Panel.
- PM Klima Studio als eigene Seite (Modulleiste und Knopf auf der Seite Klima). Die App reicht Klima Studio über das
  interne App-Netz durch; nötig ist derselbe Schlüssel in beiden Apps (`klima_studio_schluessel` hier,
  `panel_schluessel` in Klima Studio ab 1.2.2).
- Shisha: Shishas und Kohlezähler stehen jetzt beide als waagerechte Reihe rechts neben der Kohle.
- Behoben: Bei Halte-Knöpfen (z. B. Schloss auf der Startseite) öffnete ein langes Drücken auf dem Touchscreen nach
  etwa 0,6 s den Dialog, bevor der Balken voll war. Halten löst jetzt erst mit vollem Balken aus; kurzes Antippen
  öffnet die Mehr-Infos.
- Behoben: Aufnahmen der Reolink-Kamera ließen sich nicht abspielen. Die App lädt die Aufnahme jetzt vollständig
  und liefert sie selbst mit Länge und Spulen (Range) aus; die letzten vier bleiben im Speicher.
- Editor: Speichern prüft das Ergebnis durch erneutes Lesen und meldet Fehler sichtbar; das Protokoll der App nennt
  bei jedem Speichern die geänderten Felder.

## 0.1.14 – 2026-10-02

- Neue Seite „Shisha“ (Dock und Modulband, vor „Wartung“; bestehende Einstellungen nehmen sie einmalig auf):
  - Kohle: Ring mit sekundengenauer Restzeit des Kohle-Timers, Knopf „Kohle einschalten/ausschalten“, Kohle stumm.
  - Shishas: Zähler „Diese Woche“ und „Dieses Jahr“ als sich füllende Ringe; gedachte Marke 20 bzw. 1000 nur für
    den Füllstand, die Zähler laufen darüber hinaus weiter.
  - Kohlezähler: Vorrat (Marke = Zähler-Maximum 54, Farbe wird bei wenig Vorrat gelb bzw. rot, Zurücksetzen =
    neue Packung) und Kohle gesamt (Ring bis zur nächsten 500er-Marke).
  - Je Zähler Minus, Plus (Schrittweite des Zählers, z. B. ±3 bei Kohle) und Zurücksetzen (2 s halten).

## 0.1.13 – 2026-10-02

- Raumansicht: Die Raumreiter unter dem Modulband entfallen; Räume wählen Sie über die Übersicht „Räume“.
- Raumansicht: neue Box „Luftqualität“ unter dem Licht. Oben das Urteil von PM Klima (gut, mittel, schlecht) mit
  den Gründen und dem Taupunkt, darunter je Messwert eine Skala mit Eskalationsfarben von Grün bis Rot und
  Einstufung: CO₂ (ppm), Feinstaub PM2,5 und PM10, VOC, AQI, Allergen-Index und Luftfeuchte. Antippen zeigt den
  Verlauf. Die Luftwerte stehen nicht mehr unter „Zustand“.

## 0.1.12 – 2026-10-02

- Karussell: Kohle, Duschmodus und Spa zählen wie an den Panels Bad und Büro sekundengenau („7:12 min“); Geräte mit
  geschätzter Restzeit (Waschmaschine, Spüler) bleiben bei Minuten.

## 0.1.11 – 2026-10-02

- Büro: Server-Hauptschalter (`switch.buro_buro`, in HA jetzt „Main Switch Server“ mit Symbol Server) nur mit
  Freigabe schaltbar. Antippen öffnet den Dialog: erst „Freigabe erteilen“ (2 s halten, setzt
  `input_boolean.burostrom_schaltfreigabe`), dann Ein- bzw. Ausschalten (2 s halten). Das Backend weist Schaltbefehle
  ohne Freigabe ab. Der Freigabe-Helfer erscheint nicht mehr als eigene Kachel. Zuordnung im Editor-Feld `freigaben`.
- Büro: Wake on LAN („Main PC starten“, `button.buro_wol_main_pc`) als erste Kachel unter „Geräte“.
- Thermostat-Dialog: Heizphasen (hvac_action „heizt“) als Bänder im 24-h-Verlauf, darunter Gesamtdauer und Zeiten.
  Ohne Raumsensor zeigt der Verlauf die Isttemperatur des Thermostats.

## 0.1.10 – 2026-10-02

- Pollen-Karte mit Ring: Stufe 0–4 des Österreichischen Pollenwarndienstes („3 von 4“ bei „hoch“).
- Der Feed (Karussell): leichter Halo um den Ring, sonst unverändert.
- Begrüßung unten links, höchstens zwei Sätze: nach dem Heimkommen („Willkommen zuhause, Sir.“, „Willkommen daheim,
  Person B.“), morgens 6–10 Uhr mit Termin oder Wetter, nachts 0–1:30 Uhr mit kurzem Abschluss (offene Fenster, Müll,
  Alarmanlage). Abschaltbar im Editor.
- Modulband auch auf der Seite Räume; die Raumreiter stehen als eigene Zeile darunter.
- Klima → Luft: ein einziger Außenwert (lokale Wetterstation, DWD als Rückfall), innen ein Wert je Raum.
- Sicherheit → Aufnahmen der Reolink-Kamera: die letzten fünf von heute und gestern, „Alle Aufnahmen“ mit
  Tagesauswahl (14 Tage). Antippen spielt die Aufnahme im Dialog ab, Spulen eingeschlossen.
- Wartung → Systemzustand ohne Jarvis-Liste: geprüft werden automatisch alle Geräte; eines gilt als nicht
  erreichbar, wenn alle seine Entitäten „nicht verfügbar“ sind. Ausnahmen im Editor.
- Wartung → Verbrauchsmaterial: nur echtes Material (Filter des Luftreinigers, Bürsten, Filter und Sensoren des
  Roborock) mit Restanteil; Roborock-Stunden gemessen an den Herstellerwerten (Hauptbürste 300 h, Seitenbürste 200 h,
  Filter 150 h, Sensoren 30 h). Im Editor umschaltbar zwischen automatischer Auswahl und festen Einträgen.

## 0.1.9 – 2026-10-01

- Karussell 1:1 nach dem Konzept: Kopf mit Punkt und Kategorie, Ring mit Zahl und Einheit (Stärke, Größe und
  Schrift wie im Konzept), Überschrift und eine Textzeile, Einblendung mit leichter Drehung, Zahl zählt hoch.
- Ringe mit Bedeutung je Karte: Müll (Stunden bis zur Abholung), Termin (Minuten bis), Fahrt (Minuten), Wetter
  (Regenwahrscheinlichkeit bzw. Höchsttemperatur), Offen (Anzahl), Lüften (Luftfeuchte), Geräte (Restzeit mit
  „fertig gegen …“), Musik (Restzeit des Titels).

## 0.1.8 – 2026-10-01

- Lüften-Karte wie im Konzept: Ring mit der Luftfeuchte („71 % rF“), Überschrift „Bad lüften“, darunter
  „Luftfeuchte 71 % · Fenster 10 Minuten öffnen“. Der Wert stammt aus der Hinweiszeile (Bad-Regel); Hinweise ohne
  Feuchtewert (Büro-Regel) behalten die bisherige Darstellung.

## 0.1.7 – 2026-10-01

- Modulseiten Klima, Licht, Sicherheit, Energie, Medien, Listen und Wartung im Drei-Spalten-Muster der Raumansicht,
  mit Reitern oben; die bisherigen Listen bleiben unter „Alle …“.
- Energie nach dem eingebauten Energie-Dashboard: Geräte und Wasser aus `energy/get_prefs`, Verbrauch aus der
  Statistik (Heute, Gestern, Woche, Monat), gestapeltes Diagramm, enthaltene Geräte eingerückt, Leistung live.
- Wartung: Systemzustand mit derselben Entitätenliste wie das Jarvis-Dashboard.
- Modi je Raum: Helfer wie „Person B lernt“, „Kohle stumm“, Duschmodus, Spa-Modus und Bewegungsmelder Bad erscheinen in
  der Raumansicht (Zuordnung in der App, im Editor änderbar, nicht in der HA-Registry).
- Kompakte Thermostat-Karte: Ringe immer kreisrund, Sollwert mit Plus und Minus vollständig in der Karte.

## 0.1.6 – 2026-10-01

- Glocke oben rechts; sie zählt und listet nur echte Meldungen (Panel-Meldungen, Popups, HA-Benachrichtigungen).
  Hinweise und Status (Offen, Scharf …) bleiben im Karussell und in der Statuszeile.
- Hinweiston bei Meldungen mit Priorität hoch über die Lautsprecher des Panels (dreistimmiger Gong, höchstens
  dreimal im Abstand von 20 s, endet mit OK, Bestätigen oder Später). Stumm bei „Alles stumm“, außer bei
  Sicherheitsmeldungen. Ton und Lautstärke im Editor. Kiosk-Parameter siehe Dokumentation.

## 0.1.5 – 2026-10-01

- Neue Raumansicht auf einem Bildschirm in drei Spalten: links PM-Klima kompakt und Lieblingsszenen, Mitte Licht
  („Alle Lichter“ mit Helligkeitsregler, Lampen nebeneinander), rechts Medien, Zustand und Geräte. Der Rest unter
  „Alle Geräte im Raum“. Raumwechsel über Reiter in der Kopfzeile.
- Lieblingsszenen: die sechs häufigsten der letzten 30 Tage, gewichtet nach Tageszeit; im Editor anheften oder
  ausblenden. Farben aus den Lichtfarben der Szene (nur in HA angelegte Szenen), sonst neutral.
- Namen ohne Raumnamen am Ende („Deckenlampe Wohnzimmer“ → „Deckenlampe“).

## 0.1.4 – 2026-10-01

- Kamera-Livestream (HLS, hls.js lokal eingebunden) beim Antippen einer Kamera und im Tür-Overlay; zuerst das
  letzte Standbild, dann das Video, sobald die Kamera wach ist. Ohne Stream Rückfall auf Einzelbilder.
- Kamerakacheln zeigen nur noch ein Standbild, alle 30 s erneuert (schont Akkukameras).
- Kamera-Popups (z. B. „Wohnungstür Personenerkennung Popup“) öffnen das Vollbild-Overlay wie früher das Popup;
  `browser_mod.close_popup` derselben Kennung schließt es.

## 0.1.3 – 2026-10-01

- Meldungen gegliedert wie an den Panels Büro und Bad: Die App hört `script.panel_meldung` und
  `script.panel_meldung_schliessen` mit (Kennung, Titel, Text, Symbol, Priorität, Bestätigen-Knopf, Laufzeit).
  Ein Browser-Mod-Popup mit gleicher Kennung ergänzt die Meldung um den ausführlichen Text und ggf. eine Kamera.
- Priorität wie am Panel: niedrig nur Glocke, normal Karte und sofort offen, wenn jemand am Panel ist,
  hoch weckt das Panel und öffnet sofort. Knöpfe „Bestätigen“ und „Später“ bzw. „OK“.
- Automationen bleiben unverändert; der Flur zeigt alle Panel-Meldungen.

## 0.1.2 – 2026-10-01

- Browser-Mod-Popups erscheinen im Panel: Die App hört `browser_mod.popup` und `browser_mod.close_popup` mit.
  Jedes Popup wird zur Karte vorn im Karussell und zum Eintrag unter der Glocke; antippen zeigt Text (Markdown),
  Kamera und die Knöpfe des Popups. Ist das Panel wach, öffnet es sich sofort. Ablauf über `timeout`, spätestens
  nach 4 Stunden. Abwählbar im Editor („Popups (Browser Mod)“).

## 0.1.1 – 2026-10-01

- Klima: nur noch PM-Klima-Thermostate (`klima_praefix`); Thermostate ohne Bereich werden über den Namen zugeordnet.
  Schalter von PM Klima im Klima-Modul.
- Licht: Lichtgruppen-Helfer erscheinen in Räumen und im Licht-Modul („Alle Lichter“ je Raum, Untergruppen statt
  Einzellampen); Einzellampen im Dialog der Gruppe.
- Karussell: leichteres Design (dünnere Ringe, kleinere Symbole), Wiedergabe von Music Assistant als Karte.
- Glocke auf der Startseite: HA-Benachrichtigungen (verwerfbar) und aktuelle Hinweise.
- Kamera: Livebild (MJPEG) über die App, Rückfall auf Einzelbilder ohne Überlappung. Behebt das leere Bild.
- Räume: kein Neuaufbau alle paar Sekunden mehr; große Karten aktualisieren sich an Ort und Stelle.
- Szenen ohne bisherige Aktivierung gelten nicht mehr als nicht erreichbar. Rubrik „Ohne Bereich“ entfernt.

## 0.1.0 – 2026-10-01

Erste Ausgabe (Stufen 1 bis 3 des Konzepts).

- Startseite: Uhr, Wetter mit Dreitagesvorschau, Anwesenheit, Statuszeile (Alarm, offene Türen und Schlösser),
  Schnellzugriff, Kurzübersicht Räume, Modulleiste.
- Karussell mit rotierenden Karten wie an den Panels Bad und Büro: Hinweise aus `sensor.panel_*_hinweise`,
  Aktivitäten mit Ringtimer (Duschmodus/Spa, Kohle, Waschmaschine, Spülmaschine, Roborock), lokales Herunterzählen.
- Ruhe und Annäherung über die Bewegungsmelder im Flur, Abdunklung tagsüber und nachts.
- Ereignis-Overlay mit Kamerabild bei Person an der Tür, Türöffner nur nach 2 Sekunden Halten.
- Module: Räume, Klima (inkl. PM Klima Overlay/Boost), Licht, Sicherheit, Medien, Listen (To-dos, Kalender, Angebote),
  Energie, Wartung (Updates, Batterien, nicht erreichbar, Protokoll, Automationen), Suche über alle Entitäten.
- Bediendialog je Gerätetyp mit Verlauf und Attributen.
- Editor in der Seitenleiste (Ingress), Panel-Port 8098 mit Zugangsschlüssel.
