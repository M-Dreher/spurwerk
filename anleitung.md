# Spurwerk Schritt für Schritt

Diese Anleitung zeigt, wie du Spurwerk im Traktor einrichtest und benutzt, zuerst ohne Zusatzgerät und dann mit RTK-Empfänger für zentimetergenaue Spurführung.

Die Bilder zeigen erfundene Beispieldaten, teils vom Tablet, teils von Spurwerk PC. In der App steht an ihrer Stelle ein Link, die Bilder siehst du in der [Online-Anleitung](https://m-dreher.github.io/spurwerk/anleitung.html).

## Überblick {#ueberblick}

Spurwerk macht aus einem Android-Tablet eine Spurführung für den Traktor. Es gibt zwei Wege:

- **Ohne Zusatzgerät:** Spurwerk nutzt das GPS des Tablets. Die Genauigkeit liegt bei etwa 2 bis 5 m. Das reicht für Felder, Markierungen, Fahrtenbuch und grobe Orientierung, aber nicht für Anschlussfahrten auf wenige Zentimeter.
- **Mit RTK-Empfänger:** Ein Empfänger mit Antenne und Korrekturdaten (SAPOS) liefert 1 bis 3 cm. Das brauchst du für Anschlussfahrten beim Säen, Düngen und Spritzen.

Die Kapitel 1 bis 5 gelten für beide Wege. Ab dem Kapitel "Mit RTK" geht es um die Zusatzhardware.

## Das brauchst du {#brauchst}

Für beide Wege:

- Android-Tablet oder Smartphone mit Android 10 oder neuer. Getestet ist ein Samsung Galaxy Tab A 10.5.
- Halterung im Traktor und eine Stromversorgung (siehe Kapitel "Stromversorgung im Traktor").

Zusätzlich für RTK:

- RTK-GNSS-Empfänger mit Mehrfrequenz-Antenne, zum Beispiel das ArduSimple simpleRTK2B Basic Starter Kit IP65 mit u-blox ZED-F9P. Bezug: [ArduSimple simpleRTK2B Basic Starter Kit](https://www.ardusimple.de/product/simplertk2b-basic-starter-kit-ip65/?attribute_pa_header-options=without-headers)
- Mobile Daten auf dem Tablet (SIM oder Handy-Hotspot) für die Korrekturdaten, etwa 20 bis 50 MB pro Arbeitstag.
- Zugang zu einem Korrekturdienst (NTRIP), in Deutschland SAPOS. Die Registrierung steht im Kapitel "Korrekturdaten SAPOS".

**Meine Ausrüstung als Beispiel**

Mit diesen Teilen läuft Spurwerk bei mir im Traktor. Die Kosten sind ungefähre Preise inklusive MwSt. ohne Versand (Stand November 2026) und ändern sich. Gleichwertige Teile funktionieren auch.

| Teil | Beschreibung | ca. Kosten | Link |
|---|---|---|---|
| Tablet Samsung Galaxy Tab A 10.5 | Anzeige im Traktor, Android, ein USB-C-Anschluss | schon vorhanden | – |
| ArduSimple simpleRTK2B Basic Starter Kit IP65 | RTK-Empfänger (u-blox ZED-F9P) mit Mehrfrequenz-Antenne und Magnetfuß, Genauigkeit 1–3 cm | 210–260 € | [ArduSimple](https://www.ardusimple.de/product/simplertk2b-basic-starter-kit-ip65/?attribute_pa_header-options=without-headers) |
| MOSWAG KFZ-Ladegerät | Für die 12-V-Steckdose, USB-C und USB-A, QC 3.0 | 5–10 € | [Amazon](https://www.amazon.de/dp/B0DG2TQ4R9) |
| 2-in-1 USB-C-OTG-Adapter mit Ladeanschluss | Empfänger und Ladekabel gleichzeitig am einzigen USB-C-Anschluss des Tablets, PD bis 100 W | ca. 10 € | [Amazon](https://www.amazon.de/dp/B0FBWPHMVX) |
| Baseus USB-C-Kabel 1 m mit 90°-Stecker | Vom Ladegerät zum Adapter, der Winkelstecker steht nicht ab | 8–20 € | [Amazon](https://www.amazon.de/dp/B0DLWF6JPG) |
| SAPOS-Zugang Baden-Württemberg (HEPS) | Korrekturdaten für RTK, Nutzung entgeltfrei, einmaliges Verwaltungsentgelt | 150 € einmalig | [SAPOS BW](https://gpps-web.sapos-bw.de/heps.php) |

Ohne Tablet kommst du für RTK auf etwa 380 bis 450 €. Ohne RTK brauchst du nur Tablet, Halterung und Ladegerät.

## Erste Schritte {#erste-schritte}

Alles in diesem Kapitel funktioniert mit dem GPS des Tablets.

**So ist das Menü aufgebaut:** Die Startseite zeigt oben den Block **Anstehend** mit den nächsten Aufgaben. Darunter stehen die Gruppen **Karte & Flächen**, **Planung**, **Daten**, **Bibliothek** und **Einstellungen**. Ein Tipp auf eine Gruppe öffnet die zweite Stufe mit den einzelnen Seiten. Zurück geht es mit dem Pfeil oben links. In Spurwerk PC stehen dieselben Gruppen in der linken Spalte.

![Startseite auf dem Tablet mit dem Block Anstehend und den Menügruppen](anleitung/tablet_startseite.png)

![Spurwerk PC: Übersicht mit Seitenleiste](anleitung/pc_startseite.png)

![Zweite Menüstufe Karte & Flächen auf dem Tablet](anleitung/tablet_menue_karte.png)

1. **Standort erlauben.** Beim ersten Start fragt Android nach der Standortfreigabe. Wähle "Beim Verwenden der App" oder "Immer".
2. **Traktor anlegen.** Menü **Einstellungen**, **Traktoren & Geräte**, neuen Traktor anlegen. Trage die Bezeichnung ein, die Spurweite und die Position der GPS-Antenne. Die Antennenposition misst du ab Mitte Hinterachse auf Bodenhöhe, nach vorn oder hinten und seitlich zur Mitte. Unter "Spurführung auf" wählst du, ob die Hinterachse oder ein Rad geführt wird. Ohne RTK ist die Antenne das Tablet selbst, die Angaben sind dann nur grob.
3. **Gerät anlegen.** Ebenfalls unter **Traktoren & Geräte**: Arbeitsbreite und, falls vorhanden, Fahrgassen für die Sämaschine.
4. **Feld anlegen.** Menü **Karte & Flächen**, **Felder**. Es gibt drei Wege:
   - **Import (FIONA, KML):** Datei wählen (KML, KMZ, ZIP oder Shapefile-Teile) und Felder übernehmen. Wie du die Flurstücke aus FIONA exportierst, steht im nächsten Kapitel "Flurstücke aus FIONA exportieren".
   - **Neues Feld:** Feld von Hand anlegen.
   - **Karte:** Auf der Karte ein Flurstück antippen und mit **Als Feld anlegen** übernehmen.
5. **Karte ansehen.** Menü **Karte & Flächen**, **Karte**. Du siehst Karte, Luftbild oder Satellitenbild und die Flurstücke (Baden-Württemberg, amtliche Daten des LGL). Wie du die Ebenen umschaltest, steht im Kapitel "Kartenebenen". Tippen auf ein Flurstück zeigt Nummer, Gemarkung und amtliche Fläche. Langes Drücken legt ein Hindernis an.

![Traktoren und Geräte auf dem Tablet](anleitung/tablet_traktoren_geraete.png)

![Traktor bearbeiten mit Spurweite und Antennenposition](anleitung/tablet_traktor_bearbeiten.png)

![Feldliste auf dem Tablet](anleitung/tablet_felder.png)

![Feld bearbeiten mit Anbau, Erosion und Feldgrenze](anleitung/tablet_feld_bearbeiten.png)

![Karte mit Feldern, Markierungen und Hindernissen](anleitung/tablet_karte.png)

## Kartenebenen {#ebenen}

Der Ebenen-Knopf oben rechts auf jeder Karte hat zwei Schalter:

- **Grundkarte:** Jedes Tippen wechselt der Reihe nach zwischen **Karte**, **Luftbild** und **Sentinel**. Unter **Sentinel** steht der Aufnahmemonat des Bildes, zum Beispiel 04/2026.
- **Flurstücke:** blendet die Flurstücksgrenzen und -nummern ein oder aus. Sie erscheinen erst, wenn du weit genug hineinzoomst.

Spurwerk merkt sich die Auswahl. Alle drei Grundkarten brauchen Internet.

| Grundkarte | Quelle | Auflösung | Gut für |
|---|---|---|---|
| Karte | OpenStreetMap | Straßen, Wege, Orte | Orientierung, Anfahrt zum Feld |
| Luftbild | LGL Baden-Württemberg, Orthophotos DOP20 | 20 cm pro Bildpunkt | Feldränder, Fahrgassen, Hindernisse, Felder anlegen |
| Sentinel | LGL Baden-Württemberg, Sentinel-2-Monatsmosaik | 10 m pro Bildpunkt | Überblick über den Bestand |

Kann das Luftbild nicht geladen werden, zeigt der Knopf "Luftbild derzeit nicht verfügbar". Das liegt dann meist am Dienst des LGL oder am Mobilfunk. Die Meldung verschwindet von selbst, sobald wieder Bilder kommen.

**Wofür das Satellitenbild taugt**

Das Satellitenbild stammt von den europäischen Sentinel-2-Satelliten. Das LGL setzt aus den Aufnahmen eines Monats ein Gesamtbild von ganz Baden-Württemberg zusammen. Spurwerk zeigt das neueste Monatsbild. Ein Bildpunkt ist 10 × 10 m groß, also so breit wie drei bis vier Spuren. Dafür ist das Bild aktuell, das Luftbild wird dagegen nur alle zwei Jahre neu beflogen.

**Legende zum Satellitenbild**

Ist **Sentinel** gewählt, erscheint im Ebenen-Knopf darunter **Legende**. Sie zeigt den Aufnahmemonat (MM/JJJJ), die Auflösung und die Quelle. Das Satellitenbild ist ein Echtfarbenbild, wie ein Foto von oben. Es hat keine festen Farbklassen. Die Tabelle ist deshalb eine Lesehilfe für typische Farben:

| Farbe im Bild | Bedeutet meist |
|---|---|
| Kräftig grün | Dichter, wachsender Bestand: Getreide im Frühjahr, Mais im Sommer, Grünland |
| Hellgrün, gelblich | Junger oder lückiger Bestand, reifes Getreide kurz vor der Ernte |
| Braun, ocker | Offener Boden: gepflügt, gesät, noch nicht aufgelaufen oder abgeerntet |
| Dunkelgrün | Wald, Hecken |
| Grau, weiß | Siedlungen, Straßen, Folien, Gewächshäuser |
| Dunkel, fast schwarz | Wasser oder Schatten |

Flecken innerhalb eines Schlags zeigen Unterschiede im Bestand, etwa Nässe, Trockenheit oder schwächere Bereiche. Sichtbar ist das erst ab etwa 20 × 20 m. Ist das Tablet offline, fehlt der Aufnahmemonat unter **Sentinel**, und die Legende zeigt "Monat nicht abrufbar".

Sinnvoll ist das Satellitenbild für:

- **Bestand im Blick:** Wie weit ist der Bestand entwickelt, wo ist er lückig oder heller? Grüne Flächen zeigen wachsende Kulturen, braune Flächen offenen Boden oder abgeerntete Felder.
- **Problemstellen finden:** Nassstellen, Staunässe, Trockenschäden, Wildschäden oder Lager werden als Flecken sichtbar, wenn sie einige Meter groß sind. Fahre hin und setze in der Spurführung eine **Markierung**.
- **Ernte und Bearbeitung nachvollziehen:** Welche Schläge in der Umgebung sind schon abgeerntet oder bearbeitet?
- **Teilflächen grob einschätzen:** Unterschiede innerhalb eines Schlags, etwa bessere und schwächere Bereiche, als Hinweis für die Düngung. Für eine genaue teilflächenspezifische Ausbringung reicht die Auflösung nicht.
- **Neue Feldgrenzen prüfen:** Hat sich ein Feldumriss geändert, seit das Luftbild aufgenommen wurde?

Nicht geeignet ist das Satellitenbild für:

- Spurführung, Anschlussfahrten und Fahrgassen: Einzelne Spuren sind nicht zu erkennen.
- Feldgrenzen genau einzeichnen oder Hindernisse wie Masten und Schächte finden: Dafür das Luftbild oder die Flurstücke nehmen.
- Tagesaktuelle Lage: Ein Monatsbild setzt sich aus mehreren Aufnahmen zusammen und zeigt nicht den heutigen Tag.

Beim Hineinzoomen wird das Satellitenbild nur noch vergrößert und unscharf. Das ist bei 10 m Auflösung normal.

## Flurstücke aus FIONA exportieren {#fiona-export}

FIONA ist das Antragsportal des Landes Baden-Württemberg für den Gemeinsamen Antrag. Hast du dort deine Schläge im Geoinformationssystem (GIS) eingetragen, kannst du sie als Datei herunterladen und in Spurwerk übernehmen. Die Menünamen können sich von Jahr zu Jahr leicht ändern.

**Export in FIONA**

1. Im Browser [fiona.landbw.de](https://fiona.landbw.de/fiona/pages/) öffnen und mit Registrierungsnummer und Kennwort anmelden.
2. Links im Menü **Geoinformationssystem** wählen. Die Karte zeigt deine Schläge.
3. Rechts neben der Karte auf **Menü öffnen** tippen. Im Bereich **Schläge / Teilschläge** steht **Export**.
4. Als Koordinatensystem **ETRS89** wählen und auf **Exportieren** klicken.
5. Die heruntergeladene ZIP-Datei speichern, meist liegt sie im Ordner Downloads. Sie enthält die Schlaggrenzen als Shapefile, zum Beispiel `fiona_…_ETRS89_32N.zip`.

Sind deine Schläge noch nicht im GIS eingetragen, fehlt der Menüpunkt **Export** oder die Datei bleibt leer. Verknüpfe dann in FIONA unter **Flurstücksverzeichnis** jeden Schlag mit der Funktion **Mit Schlag / Teilschlag im GIS verknüpfen** und lege ihn in der Karte an. Das geht nur Schlag für Schlag.

**Datei aufs Tablet bringen**

Kopiere die ZIP-Datei per USB-Kabel, Cloud-Ordner, E-Mail oder Messenger aufs Tablet. Du musst sie nicht entpacken.

**In Spurwerk übernehmen**

1. Menü **Karte & Flächen**, **Felder**, **Import (FIONA, KML)**.
2. **Datei wählen** und die ZIP-Datei auswählen. Hast du sie entpackt, wählst du die Shapefile-Teile `.shp`, `.dbf` und `.prj` (und `.cpg`, falls vorhanden) gemeinsam aus.
3. Die Liste zeigt die gefundenen Schläge mit Fläche in ha. Hake die gewünschten an, **Alle** und **Keine** helfen dabei. Bei **Name aus** wählst du die Spalte für den Feldnamen, **automatisch** nimmt in FIONA-Dateien die Spalte `bez`.
4. Mit **Importieren** übernehmen.

Ein Schlag aus FIONA behält seine FIONA-Kennung. Importierst du die Datei später erneut, erkennt Spurwerk den Schlag und bietet an, das vorhandene Feld zu ersetzen, statt ein zweites anzulegen. Das ist nützlich, wenn sich die Grenzen im neuen Antragsjahr geändert haben.

Exportierst du in FIONA statt ETRS89 das alte Gauß-Krüger-System, lehnt Spurwerk die Datei ab. Exportiere dann noch einmal mit ETRS89.

## Spurführung {#spurfuehrung}

Öffne ein Feld mit **Navigation starten** in der Feldliste. Oben siehst du die Lichtleiste. Sie zeigt, wie weit du neben der Spur fährst.

![Spurführung mit Lichtleiste, AB-Linie und bearbeiteter Fläche](anleitung/tablet_spurfuehrung.png)

**AB-Linie setzen**

1. Fahre an den Anfang der ersten Spur und tippe **A setzen**.
2. Fahre die Spur entlang und tippe am Ende **B setzen**. Die Spuren links und rechts der Linie sind jetzt fest.
3. Alternativ rechnet **Vorschlag** die Spuren mit den wenigsten Wendungen. Dazu muss das Feld eine Grenze haben. Du wählst Startseite und Winkel, die App plant den Rest.

**Spurführung benutzen**

- **◄ Spur** und **Spur ►** springen auf die nächste Spur links oder rechts.
- **Arbeit** schaltet zwischen Arbeit und Pause. Fläche und Arbeitsstrecke zählen nur bei Arbeit. Eine neue Fahrt beginnt in Pause. **A setzen** schaltet auf Arbeit.
- **Folgen** lässt die Karte mit dem Traktor mitlaufen.
- **Großanzeige** zeigt die Abweichung ohne Karte, gut lesbar aus dem Augenwinkel.
- **Neue AB** verwirft die aktuelle Linie, die Fahrt läuft weiter.
- **Beenden** schließt die Spurführung.

**AB-Kurve**

Der Umschalter neben **A setzen** zeigt **Gerade** oder **Kurve**. Stelle ihn auf **Kurve**, tippe **A setzen**, fahre die Strecke entlang und tippe am Ende **B setzen**. Spurwerk zeichnet die gefahrene Spur auf. Die Kurve muss mindestens 5 m lang sein. Die weiteren Spuren laufen parallel zur Kurve.

**Fahrgassen**

Für Sämaschinen zählt Spurwerk die Fahrgassen mit und zeigt sie an, symmetrisch oder halbseitig. Die Einstellung steht im Gerät.

**Sprachbefehle**

Arbeit und Pause lassen sich mit Sprachbefehlen schalten. Beim Pflug sind es "ab" und "auf", beim Streuer "auf" und "zu", immer gelten "stop" und "weiter" oder "los". Die Erkennung läuft ohne Internet auf dem Tablet. Die Wörter stellst du in den Einstellungen ein.

Ein erkannter Befehl erscheint für 3 Sekunden oben links auf der Karte, zum Beispiel "Pause" und darunter "Verstanden: aus". Das Mikrofon oben in der Leiste schaltet die Sprachbefehle für die laufende Fahrt ein oder aus. Durchgestrichen heißt aus. Die nächste Fahrt richtet sich wieder nach den Einstellungen.

## Fahrten, Markierungen, Hindernisse {#fahrten}

- **Fahrt starten:** Beim Start wählst du Feld, Traktor, Gerät und Arbeitsgang, dazu Sorte oder Mittel und Menge. Jede Fahrt landet in **Arbeitsgänge**. Dort trägst du Arbeitsgänge auch nachträglich ein und bearbeitest sie.
- **Markieren:** In der Spurführung hält **Markieren** eine Stelle fest, zum Beispiel Stein, Nässe oder Wildschaden. Alle Markierungen findest du in der Markierungsliste, dort auch mit "Auf Karte".
- **Hindernisse:** Feste Hindernisse wie Mast, Schacht oder Baum legst du unter **Hindernisse** an, als Kreis oder Rechteck. Beim Annähern warnt ein Ton. Die Abstände stellst du in den Einstellungen ein. Strommasten lassen sich aus OpenStreetMap übernehmen.
- **Hilfsformeln:** Menü **Bibliothek**, **Hilfsformeln**, zum Beispiel für Düngermenge und Saatmenge.
- **Grenzpunkte:** Auf der Karte zeigt ein Flurstück die amtlichen Grenzpunkte. **Hinführen** leitet dich mit Pfeil zum Punkt. Eigene Positionen misst du mit **Eigene Position** ein. Spurwerk speichert dabei die Genauigkeit des Empfängers und die Abweichung zum Sollpunkt nach Ost und Nord. Auf Android schreibt der Schalter im Einmess-Dialog die GNSS-Diagnose mit. Die Wahl merkt sich Spurwerk. Beim Speichern oder Verwerfen entsteht ein ZIP mit Bericht und CSV-Dateien zum Senden. Die Werte sind nicht rechtsverbindlich.
- **Feldgrenze ändern:** Öffne das Feld, tippe **Feldgrenzen bearbeiten** und ziehe die Punkte auf der Karte. Punkte lassen sich neu setzen oder einzeln löschen, die Reihenfolge ändert die Liste mit dem Ziehgriff. Mit **Bearbeiten beenden** sperrst du die Grenze wieder. Ein neues Feld ist sofort im Bearbeitungsmodus.

![Liste der Markierungen auf dem Tablet](anleitung/tablet_markierungen.png)

![Liste der Hindernisse auf dem Tablet](anleitung/tablet_hindernisse.png)

![Aufgezeichnete Arbeitsgänge in Spurwerk PC](anleitung/pc_arbeitsgaenge.png)

## Einmessungen und Flurstücks-Notizen {#listen}

Unter **Karte & Flächen** stehen zwei Listen mit allem, was du zu Flurstücken gespeichert hast:

- **Einmessungen:** jede Einmessung eines Grenzpunkts mit Datum, Flurstück, Feld, Punkt, Ampel, Abstand zum Sollpunkt, Streuung, Zahl der Messwerte, Dauer und Notiz.
- **Flurstücks-Notizen:** jedes Flurstück mit Notiz, Besitzer oder Pächter, dazu Feld und EMZ.

So arbeitest du mit den Listen:

- **Sortieren:** Tippe auf eine Spaltenüberschrift. Ein zweiter Tipp dreht die Reihenfolge um. Leere Werte stehen immer unten.
- **Suchen:** Das Suchfeld über der Liste filtert über alle Spalten, zum Beispiel nach einem Pächter oder einer Gemarkung.
- **Hinspringen:** Tippe auf eine Zeile. Die Karte öffnet sich. Bei einer Einmessung zoomt sie auf die gemessene Stelle, markiert sie mit einem roten Ring, öffnet das Flurstück und wählt den Grenzpunkt aus. Bei einer Notiz zeigt sie das ganze Flurstück mit seinen Angaben.

Das Flurstück lädt Spurwerk dabei aus dem Internet (ALKIS). Ohne Netz bleibt die Karte bei einer Einmessung an der Stelle stehen, das Flurstück fehlt dann.

![Einmessungen als sortierbare Liste in Spurwerk PC](anleitung/pc_einmessungen.png)

![Flurstücks-Notizen als sortierbare Liste in Spurwerk PC](anleitung/pc_flurstuecksnotizen.png)

![Einmessungen auf dem Tablet](anleitung/tablet_einmessungen.png)

## Anstehende Aufgaben {#anstehend}
Der Block **Anstehend** auf der Startseite sammelt alles, was bald dran ist: Arbeiten aus dem Aufgabenplan, eigene Aufgaben und Wartung von Traktoren und Geräten. Die ganze Liste öffnest du unter **Planung**, **Anstehende Aufgaben**. Rot ist überfällig, orange bald fällig.
- **Eigene Aufgabe:** **Aufgabe hinzufügen**, Text eintragen, Datum wählen oder **Ohne Termin** und speichern. Ein Tipp auf die Aufgabe öffnet sie zum Ändern oder Löschen.
- **Regeltermin:** Im selben Dialog stellst du unter **Wiederholen** ein, wie oft die Aufgabe wiederkommt: **Täglich**, **Wöchentlich**, **Monatlich** oder **Jährlich**, jeweils alle 1, 2, 3 … Einheiten. Wöchentlich wählst du die Wochentage. Monatlich und jährlich wählst du entweder einen Tag im Monat (auch **letzter Tag**) oder einen Wochentag mit Reihenfolge, zum Beispiel **am ersten Samstag**. Jährlich kommt der Monat dazu. Optional setzt du ein Ende. Darunter zeigt der Dialog die nächsten Termine zur Kontrolle. Ein Regeltermin braucht einen ersten Termin.
- **Beispiel jedes Quartal:** **Monatlich**, alle **3** Monate, **Am ersten Samstag**. Ist der erste Termin der 2. Januar, folgen 3. April, 3. Juli und 2. Oktober.
- **Regeltermin erledigen:** Beim Abhaken legt Spurwerk den nächsten Termin an und nennt ihn im Hinweis. Hakst du zu spät ab, liegt der nächste Termin trotzdem nach heute. **Rückgängig** löscht den neuen Termin wieder. In der Liste erkennst du Regeltermine am Zeichen ↻ mit der Regel.
- **Erledigen:** Der Haken am Eintrag markiert ihn als erledigt. Im Hinweis unten kannst du das mit **Rückgängig** zurücknehmen. Bei Aufgaben aus dem Aufgabenplan trägt Spurwerk die Arbeit unter **Arbeitsgänge** ein.
- **Erledigte ansehen:** Der Knopf blendet die Erledigten der letzten 90 Tage ein und aus. Aufgaben öffnest du dort mit **Wieder öffnen** erneut. Eine erledigte Wartung bleibt erledigt.
**Wartung:** Unter **Einstellungen**, **Traktoren & Geräte** hat jeder Traktor und jedes Gerät einen Knopf **Wartung**. Mit **Wartung anlegen** trägst du zum Beispiel den Ölwechsel ein, mit einem Intervall in Tagen, in Betriebsstunden oder beidem, dazu wann du es zuletzt gemacht hast. Die Betriebsstunden rechnet Spurwerk aus der Dauer der Arbeitsgänge mit dieser Maschine. Den Stand am Zähler trägst du mit **Stand eintragen** nach. Eine Wartung gilt 14 Tage oder 10 Betriebsstunden vor der Fälligkeit als bald fällig. Mit **Heute erledigt** rechnet Spurwerk die nächste Fälligkeit neu.

![Anstehende Aufgaben auf dem Tablet: überfällig, demnächst und später](anleitung/tablet_anstehend.png)

![Aufgabe mit Regeltermin jedes Quartal am ersten Samstag (Spurwerk PC)](anleitung/pc_aufgabe_regeltermin.png)

![Wartung eines Traktors auf dem Tablet](anleitung/tablet_wartung.png)
## Aufgabenplan {#plan}

Im Aufgabenplan planst du Arbeiten für alle Äcker mit gleichem Anbau auf einmal. Spurwerk prüft dabei, ob die Arbeit zum Datum erlaubt ist.

1. **Anbau planen:** Menü **Planung**, **Anbauplanung**. Oben stellst du mit den Pfeilen das Jahr ein. Mit **Anbau planen** wählst du den Anbau, zum Beispiel "Brache mit Blühmischung (ÖR 1b)", und hakst die Felder an, auf denen er in diesem Jahr steht. So legst du für jedes Jahr fest, was wo wächst. Ein Feld hat je Jahr einen Anbau. Wählst du ein Feld, das schon einen anderen Anbau hat, wechselt es dorthin. Nur eine Zwischenfrucht darf neben einem anderen Anbau auf demselben Feld stehen. Beim Import aus FIONA oder KML trägt Spurwerk den erkannten Anbau für das laufende Jahr ein, wenn die Datei eine Spalte wie "Kultur" oder "Nutzung" enthält. Den Anbau wählst du in zwei Stufen: erst den Oberbegriff, zum Beispiel Getreide oder Brache (ÖR 1), dann die Art, zum Beispiel Sommerweizen oder Brache mit Blühmischung. Mit dem Stift an einem Eintrag änderst du den Anbau später. Offene Aufgaben des Jahres ziehen mit. Der Haken am Eintrag markiert den Anbau als abgeschlossen, dann erscheint er nicht mehr im Aufgabenplan.
2. **Erosion und Bundesland:** Öffne ein Feld und trag unter **Erosion und Lage** die Erosionsklasse nach GLÖZ 5 ein (KWasser1, KWasser2, KWind). Die Klasse steht im Flächenverzeichnis deines Agrarantrags. Das Bundesland erkennt Spurwerk aus der Lage der Feldgrenze. Liegt ein Feld direkt an der Landesgrenze, stellst du es von Hand ein.
3. **Aufgabe planen:** Menü **Planung**, **Aufgabenplanung**, **Aufgabe planen**. Der Aufgabenplan zeigt das Jahr, das du zuletzt in der Anbauplanung oder oben im Aufgabenplan gewählt hast, und nimmt den Anbau aus dieser Planung. Wähle den Anbau. Die Auswahl zeigt Anzahl und Namen der Felder, etwa "Mais (3, Nord, Süd, Hang)". Alle Felder mit diesem Anbau sind schon angehakt. In der Zeile **Felder** wählst du einzelne Felder an oder ab, mit **Alle** und **Keine** geht es schneller. Die Zeile zeigt immer die aktuelle Auswahl, bei vielen Feldern endet sie mit "...". Dann wählst du Arbeitsgang und Datum.
4. **Prüfung:** Verstößt die Arbeit gegen eine Regel, erscheint eine orange Warnung mit der Rechtsgrundlage. Ein Beispiel: Mulchen einer Blühfläche im ersten Jahr. Blaue Karten sind Hinweise auf Auflagen, die Spurwerk nicht selbst prüfen kann, etwa Abstände zu Gewässern.
5. **Maßnahmen bestätigen:** Gibt es eine Ausnahme, stehen unter der Warnung Checkboxen. Ein Beispiel: Pflügen vor Mais im Dezember auf einer KWasser2-Fläche in Baden-Württemberg. Hake "Bewirtschaftung quer zum Hang" an und dazu mindestens eine Maßnahme, etwa "Erosionsschutzstreifen angelegt". Die Karte wird dann grün. Die Aufgabe zeigt ein grünes Zeichen und "mit Maßnahmen zulässig". Die bestätigten Maßnahmen siehst du beim Aufklappen der Aufgabe. Maßnahmen, die nur in bestimmten Zeiten gelten, etwa "zweites Jahr" bei einer Blühfläche ab 1. September, lassen sich außerhalb dieser Zeit nicht anhaken.
6. **Überschreiben:** Bleibt ein Verstoß, speicherst du mit **Trotzdem speichern**. Die Aufgabe trägt dann ein Warnzeichen.
7. **Abhaken:** Hake jedes Feld ab, sobald es erledigt ist. Spurwerk trägt die Arbeit dann unter **Arbeitsgänge** ein.

![Anbauplanung eines Jahres auf dem Tablet](anleitung/tablet_anbauplanung.png)

![Aufgabenplanung auf dem Tablet](anleitung/tablet_aufgabenplanung.png)

![Anbauplanung in Spurwerk PC](anleitung/pc_anbauplanung.png)

Geprüft werden unter anderem:

- **Brache (ÖR 1a):** kein Mähen und Mulchen vom 1. April bis 15. August, keine Bodenbearbeitung bis 31. August, kein Dünger und kein Pflanzenschutz.
- **Blühfläche (ÖR 1b):** im ersten Jahr kein Mähen, Mulchen und Umbruch, Einsaat bis 15. Mai. Spurwerk unterscheidet ein- und zweijährige Blühmischungen. Nach dem Aussaatjahr gilt die Fläche als zweites Jahr, das erkennt Spurwerk aus der Anbauplanung des Vorjahres.
- **Düngeverordnung:** Sperrfristen für Ackerland, Grünland und Feldfutter.
- **GLÖZ 1, 4, 5 und 6:** Dauergrünland, Abstand zu Gewässern, Pflugverbote je Erosionsklasse und Mindestbodenbedeckung.
- **Baden-Württemberg:** Gewässerrandstreifen und Ausnahmen der Erosionsschutzverordnung. **Bayern:** verschobene Sperrfristen.

Bestätigen lassen sich unter anderem: gleichwertige Maßnahmen auf KWasser2-Flächen in Baden-Württemberg (quer zum Hang plus Erosionsschutzstreifen, raue Winterfurche, rasenbildende Vorfrucht, Abdecken oder schwerer Boden), Ausnahmen bei Winderosion, das zweite Jahr einer Blühfläche, die Aussaat von Wintergerste oder Winterraps auf einer Brache ab 15. August, eine vom Land verschobene Sperrfrist und die Genehmigung beim Dauergrünland. Für KWasser1-Flächen und andere Bundesländer sind noch keine Ausnahmen hinterlegt. Dort bleibt die Warnung, die du überschreiben kannst.

**Hinweis ohne Rechtsgewähr:** Die Regeln haben den Stand Dezember 2026 und gelten für 2027 nur vorläufig. Maßgeblich sind die aktuellen Vorschriften und die Auskunft deiner Bewilligungsstelle.

**Fehler gefunden?** Wenn eine Regel falsch ist oder fehlt, schreib mir über den Link "E-Mail an …" im Aufgabenplan. Die E-Mail enthält dann schon Programmstand, Anbau, Arbeitsgang, Datum und die angezeigten Regeln. So kann ich dem nachgehen und mit einem Update oder mit Hilfe antworten. Verweise auf Rechtstexte wie "§ 16 GAPKondV" sind im Aufgabenplan Links zum Nachlesen.

## Bibliothek {#bibliothek}
Die Gruppe **Bibliothek** enthält Nachschlagewerke und deine Nachweise:
- **Hilfsformeln:** Rechner, zum Beispiel für Düngermenge und Saatmenge.
- **Integrierter Pflanzenschutz:** Das PDF der LEL öffnet sich im PDF-Programm des Geräts.
- **GLÖZ-Merkblätter:** Wähle das Bundesland, dann erscheinen die Merkblätter des Landes zur Konditionalität. Mit **Neu laden** holst du ein Merkblatt, danach liegt es offline auf dem Gerät. **Im Browser** öffnet die Internetseite, **Lokal löschen** entfernt die gespeicherte Datei.
- **Dokumentenablage:** Hier legst du Nachweise ab, zum Beispiel den Sachkundenachweis Pflanzenschutz oder den Motorsägenschein. Mit **Hinzufügen** machst du ein Foto oder hängst eine PDF- oder Bilddatei an. Spurwerk berechnet beim Ablegen eine SHA-256-Prüfsumme und vergleicht sie beim Öffnen der Seite und vor jedem Öffnen. Hat sich die Datei verändert, warnt Spurwerk. Unter **Prüfsumme und Details** steht die Prüfsumme zum Kopieren.
Die Merkblätter und der Pflanzenschutz-Leitfaden stammen von Dritten. Maßgeblich sind immer die aktuellen Fassungen der Herausgeber.

![Hilfsformeln auf dem Tablet](anleitung/tablet_hilfsformeln.png)

![GLÖZ-Merkblätter in Spurwerk PC](anleitung/pc_gloez.png)

![Dokumentenablage in Spurwerk PC](anleitung/pc_dokumente.png)
## Daten sichern {#sichern}

Alles bleibt nur auf dem Gerät. Es gibt keine automatische Online-Sicherung. Sichere deshalb selbst, sonst gehen die Daten bei Defekt, Verlust oder Neuinstallation verloren.

1. Menü **Daten**, **Export / Import**.
2. **Sicherung erstellen** speichert alle Daten in einer JSON-Datei. Teile sie per E-Mail oder Messenger oder lege sie auf dem PC ab.
3. **Arbeitsgänge als CSV speichern** erzeugt eine Tabelle für Excel oder LibreOffice.
4. **Sicherung öffnen …** spielt eine Sicherung wieder ein. "Ergänzen" lässt Vorhandenes stehen, "Ersetzen" löscht die gewählten Bereiche zuerst. Vor jedem Einspielen legt Spurwerk selbst eine Sicherung an (die letzten 10 bleiben).

![Export / Import auf dem Tablet](anleitung/tablet_sicherung.png)

**Abgleich mit dem PC**

Das Windows-Programm Spurwerk PC gleicht Daten im eigenen WLAN mit dem Tablet ab, verschlüsselt per QR-Code:

1. Am PC in Spurwerk links **Abgleich** und **Abgleich starten**.
2. Am Tablet unter **Daten**, **Export / Import** auf **Mit PC abgleichen …** und den QR-Code scannen.
3. Mit **Abgleichen** bestätigen.

![Abgleich in Spurwerk PC](anleitung/pc_abgleich.png)

Unter **Einstellungen**, **Datenbank** zeigt Spurwerk PC, wo die Datenbank liegt. Dort verschiebst du sie in einen anderen Ordner, zum Beispiel auf ein Laufwerk, das gesichert wird.

![Ort der Datenbank in Spurwerk PC](anleitung/pc_datenbank.png)

**Spurwerk PC installieren und freischalten**

Spurwerk PC kommt als eine Setup-Datei, zum Beispiel Spurwerk-PC-Setup-1.0.0-build4.exe. Die Installation braucht keine Administratorrechte, das Programm landet in deinem Benutzerordner. Windows zeigt bei unbekannten Programmen manchmal "Der Computer wurde durch Windows geschützt". Dann auf **Weitere Informationen** und **Trotzdem ausführen** klicken.

Das Programm läuft nur mit einem Lizenzschlüssel, der zu deinem PC passt:

1. Spurwerk PC starten. Es zeigt einen **Rechnercode**, zum Beispiel K7QM-2XVD-9HTR-4PNC.
2. Auf **E-Mail schreiben** klicken. Der Rechnercode steht schon in der E-Mail. Ohne Mailprogramm den Code mit dem Kopier-Knopf kopieren und an info.mdreher@gmx.de schicken.
3. Den Lizenzschlüssel aus der Antwort vollständig in das Feld kopieren und auf **Freischalten** klicken.

Der Schlüssel gilt nur auf diesem PC und bis zu dem Datum, das in der Antwort steht. Die Prüfung läuft ohne Internet. 14 Tage vor dem Ablauf weist das Programm beim Start darauf hin. Auf der Übersicht steht, bis wann die Lizenz gilt. Über **Lizenz verlängern** gibst du einen neuen Schlüssel ein. Für einen neuen PC oder nach einer Neuinstallation von Windows brauchst du einen neuen Schlüssel.

## Mit RTK: Empfänger anschließen {#rtk}

Dieses Kapitel gilt nur, wenn du einen RTK-Empfänger nutzt.

1. **Antenne aufs Kabinendach**, möglichst mittig und mit freier Sicht zum Himmel. Die Antenne des Kits hat einen Magnetfuß. Eine Metallfläche darunter (Dach oder Blech, mindestens 10 cm) verbessert den Empfang.
2. **Antennenkabel** zum Empfänger in der Kabine führen, durch Tür- oder Fensterdichtung und ohne Knick.
3. **Empfänger per USB ans Tablet** anschließen. Die Stromversorgung dazu steht im nächsten Kapitel. Android fragt "Spurwerk für dieses USB-Gerät öffnen?", antworte mit **Immer** und **OK**. Wenn die Zusatz-App GNSS Master auf dem Tablet läuft, beende sie vorher, sie belegt sonst den USB-Port.
4. **In Spurwerk:** Menü **Einstellungen**, **GNSS**, **USB**, beim Empfänger auf **Verbinden**. Die Baudrate spielt beim F9P über USB keine Rolle. Das Fragezeichen oben auf der GNSS-Seite öffnet diese Anleitung.
5. **Antennenposition eintragen:** Menü **Einstellungen**, **Traktoren & Geräte**, Traktor öffnen, Abstand der Antenne zur Hinterachse und seitlich zur Mitte messen und eintragen, dazu die Spurweite. Erst damit führt die Spurführung auf Hinterachse oder Rad statt auf die Antenne.

![GNSS-Seite mit Empfänger und RTK-Korrekturen](anleitung/tablet_gnss.png)

Ab Werk gibt der simpleRTK2B die Position einmal pro Sekunde aus. Für eine flüssigere Anzeige kannst du am PC mit dem kostenlosen Programm *u-center* von u-blox die Rate auf 5 Hz stellen. ArduSimple beschreibt das auf seiner Webseite. Nötig ist das nicht.

## Stromversorgung im Traktor {#strom}

Das Tablet muss im Traktor am Ladegerät hängen, denn der Empfänger bekommt seinen Strom über das USB-Kabel vom Tablet. Das Galaxy Tab A 10.5 hat nur einen USB-C-Anschluss. Dort hängt der Empfänger. Zum Laden brauchst du einen Adapter, der beides gleichzeitig zulässt.

**Aufbau, der mit dem Galaxy Tab A 10.5 funktioniert**

Diese Teile sind ein getestetes Beispiel. Sie sind keine Empfehlung im Sinne einer Garantie, und gleichwertige Teile gehen auch. Ungefähre Preise stehen in der Tabelle im Kapitel "Das brauchst du".

- **Ladegerät für die 12-V-Steckdose:** MOSWAG KFZ-Ladegerät mit USB-C und USB-A, QC 3.0. [Beispiel bei Amazon](https://www.amazon.de/dp/B0DG2TQ4R9)
- **Adapter mit Ladeanschluss:** 2-in-1 USB-C-auf-USB-3.2-OTG-Adapter mit PD-100-W-Ladeanschluss. Er steckt am Tablet, der Empfänger kommt an den OTG-Anschluss, das Ladekabel an den Ladeanschluss. [Beispiel bei Amazon](https://www.amazon.de/dp/B0FBWPHMVX)
- **USB-C-Kabel mit Winkelstecker:** Baseus USB-C auf USB-C, 100 W, 1 m, 90°-Stecker. Der Winkelstecker steht nicht vom Tablet ab. [Beispiel bei Amazon](https://www.amazon.de/dp/B0DLWF6JPG)

So steckst du es zusammen: Ladegerät in die 12-V-Steckdose, Kabel vom Ladegerät zum Ladeanschluss des Adapters, Adapter ans Tablet, Empfänger an den OTG-Anschluss des Adapters.

**Hinweise**

- Nimm ein Ladegerät mit mindestens 2 A.
- Besser als die Steckdose ist ein fest verlegter Anschluss an Zündungsplus mit Sicherung. Dann entlädt sich die Batterie nicht.
- Die meisten Traktoren haben 12 V. Bei einem 24-V-Bordnetz brauchst du einen 24-auf-5-V-Wandler.
- Billige Ladegeräte stören den GNSS-Empfang. Lege Ladegerät und Kabel weit weg von der Antenne.
- Ein Tablet in der prallen Sonne wird heiß und hört auf zu laden. Eine schattige Halterung oder eine Sonnenblende hilft.
- Nicht jedes Tablet lädt über einen Adapter, während es ein USB-Gerät versorgt. Teste den Aufbau mit deinem Tablet zu Hause, bevor du aufs Feld fährst.
- Nicht jedes Micro-USB-Kabel geht. Viele Ladekabel haben keine Datenadern. Der Empfänger leuchtet dann, aber das Tablet findet ihn nicht. Nimm ein Datenkabel und teste es vorher an PC oder Handy: Erscheint dort ein Gerät, hat das Kabel Datenadern. Kurze Kabel (unter 1 m) sind sicherer, weil lange oder dünne Kabel die Spannung einbrechen lassen.
- Ein Empfänger mit Bluetooth-Modul macht den Adapter überflüssig, weil der USB-C-Anschluss dann zum Laden frei bleibt. Bluetooth-Empfänger verbindest du auf der GNSS-Seite unter **Bluetooth**.

## Korrekturdaten SAPOS Baden-Württemberg {#sapos}

SAPOS ist der Korrekturdienst der Landesvermessung. In Baden-Württemberg ist er seit Dezember 2024 entgeltfrei ("Open SAPOS"). Für die Registrierung erhebt das LGL einmalig 150 € Verwaltungsentgelt je Nutzerkennung (Stand: Webseite gpps-web.sapos-bw.de).

**Registrieren**

1. Im Browser öffnen: [SAPOS BW, Registrierung HEPS](https://gpps-web.sapos-bw.de/heps.php)
2. Den Dienst **HEPS** (hochpräziser Echtzeit-Positionierungsdienst, RTK) auswählen und das Formular ausfüllen.
3. Nach der Freischaltung kommen die **HEPS-Kennung** (Benutzername) und das **Passwort** per Post oder E-Mail.

**In Spurwerk eintragen**

Menü **Einstellungen**, **GNSS**, Bereich **RTK-Korrekturen (NTRIP)**:

- **Server:** `www.sapos-bw-ntrip.de`
- **Port:** `2101`
- **Benutzer:** deine HEPS-Kennung
- **Passwort:** dein HEPS-Passwort
- **Mountpoint:** auf **Liste** tippen und einen VRS-Eintrag wählen, zum Beispiel `VRS_3_4G_BW` (GPS, GLONASS, Galileo, BeiDou)
- **NMEA GGA an Basisstation senden:** an (für VRS nötig)

Dann **Speichern & verbinden** und den Schalter oben rechts einschalten. Das Passwort liegt verschlüsselt im Android-Keystore.

**Prüfen**

- Die Statuszeile zeigt "Empfange: … kB" und zählt hoch.
- Nach 30 Sekunden bis wenigen Minuten wechselt die Fix-Anzeige von "GPS" über **RTK Float** (gelb) auf **RTK Fix** (grün).
- Die Genauigkeit liegt dann bei etwa 0,010 bis 0,030 m.

## Andere Bundesländer und Länder {#andere}

Jedes Bundesland betreibt SAPOS selbst, mit eigener Registrierung, eigenem Server und eigenen Mountpoint-Namen. Gebühren und Bedingungen unterscheiden sich. Viele Länder bieten SAPOS inzwischen kostenfrei an.

1. Auf [www.sapos.de](https://www.sapos.de) das eigene Bundesland wählen und dort den Dienst **HEPS** registrieren.
2. Aus der Zugangsmail Server, Port, Benutzer und Passwort übernehmen.
3. In Spurwerk wie oben eintragen. Beim Mountpoint über **Liste** einen Eintrag mit **VRS** nehmen und "GGA senden" einschalten.

An Landesgrenzen nimmst du den Dienst des Landes, in dem du arbeitest. VRS-Mountpoints funktionieren meist auch einige Kilometer über die Grenze.

Spurwerk arbeitet mit jedem Dienst, der **NTRIP** mit RTCM 3 anbietet. Du brauchst immer dieselben vier Angaben: Server, Port, Benutzer mit Passwort und Mountpoint. Beispiele:

- Österreich: APOS (BEV) und Anbieter mit eigenem RTK-Netz
- Schweiz: swipos (swisstopo)
- Niederlande: NETPOS (Kadaster), 06-GPS
- Frankreich und Europa: Centipede, ein kostenloses Gemeinschaftsnetz mit Basisstation in der Nähe
- Weltweit: kommerzielle Netze, zum Beispiel HxGN SmartNet und Trimble VRS Now

Bei Netzen mit einzelnen Basisstationen (zum Beispiel Centipede, RTK2go) wählst du den Mountpoint der nächstgelegenen Station. Über etwa 30 km Abstand nimmt die Genauigkeit spürbar ab.

## Ohne Mobilfunk: eigene Basisstation {#basis}

Wer auf dem Feld kein Netz hat, kann eine zweite simpleRTK2B als feste Basisstation am Hof betreiben. Die Korrekturen gehen per Funk, zum Beispiel mit einem LoRa- oder XBee-Modul, an den Empfänger im Traktor. Spurwerk braucht dann keinen NTRIP-Zugang, der Empfänger meldet selbst "RTK Fix". ArduSimple beschreibt den Aufbau auf seiner Webseite.

## Fehlersuche {#fehler}

- **Es bleibt bei "RTK Float":** Prüfe die freie Sicht zum Himmel und den Mobilfunk und warte einige Minuten. Bei starker Sonnenaktivität (Ionosphäre) dauert das Fixen länger. SAPOS BW meldet das auf seiner Startseite.
- **"Kein GPS-Fix" oder "GPS ausgefallen":** Spurwerk meldet das nach 3 Sekunden ohne Position. Prüfe Kabel, Antenne und Standortfreigabe.
- **Der Empfänger wird nicht gefunden:** Prüfe das USB-Kabel und den Adapter. Leuchtet der Empfänger, wird aber nicht gefunden, hat das Kabel meist keine Datenadern. Probiere ein anderes, kurzes Datenkabel. Beende GNSS Master. Tippe auf der GNSS-Seite unter **USB** neu auf **Verbinden**.
- **Das Tablet lädt nicht:** Prüfe Ladegerät, Kabel und Adapter nacheinander einzeln. Siehe die Hinweise im Kapitel "Stromversorgung im Traktor".
- **Der interne Empfänger bleibt ungenau:** Unter Einstellungen zeigt **GNSS-Diagnose**, ob er Rohmessungen und Trägerphase liefert.

## Wichtig {#wichtig}

- Spurwerk ist eine Lenkhilfe zum Anzeigen, keine automatische Lenkung. Du bleibst verantwortlich für die Fahrt.
- Grenzpunkte und eigene Einmessungen sind nicht rechtsverbindlich. Maßgeblich sind das Vermessungsamt und öffentlich bestellte Vermessungsingenieure.
- Kartendaten: © OpenStreetMap-Mitwirkende, LGL Baden-Württemberg (dl-de/by-2-0). Das Satellitenbild beruht auf Copernicus-Sentinel-2-Daten, aufbereitet vom LGL.
- Fragen und Fehler: info.mdreher@gmx.de
