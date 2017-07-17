Willkommen zum Wiki zu offenewahlen-nrw17 - einer Web-Visualisierung für die Ergebnisse der Nationalratswahl 2017 am 15. Oktober.

**Technische Umsetzung**
- Heuristiken für Korrektheit und Komplettheit
- Frontend: vue.js oder jquery. Ajax zu datenupdates.
- Suche am Frontend: 
- Gemeinde-Ergebnisse schnell anzeigen, Bezirke auch
- Vergleichen: Gemeinden, Bezirke, Länder, 
- Optional: Load Test machen: Dauer für App
- Calls und Scheduling von Datendownload soll in App gemacht werden.
- JavaScript: Libraries via CDN holen.
- Testing: XML 2 Postgres, Postgres 2 JSON, visualler Test
- Anwendung der Fernerkundung (GIS und Fernerkundung im Landesdienst)
- Doku aktualisieren, dann Leute einbinden (Designer, Peter Grassberger, etc.)

## Kommunikation + PM
- Slack Channel
- GitHub Issues
- GitHub Wiki

## Deployment

- Releases planen und durchführen
- Pull Requests managen
- Milestones einverlangen von den Teil-Aktivitäten
- issues managen

## Daten importieren
Lead: Stefan

Runterladen der Ergebnisse ab 17h vom BMI. Daten (XML) via Web-Request und in die postgreSQL Datenbank speichern (Datenformat in DB wird angelehnt an [API](https://github.com/OKFNat/offenewahlen-api)). Beachten: Die Daten zu einem Wahlsprengel können aktualisiert werden, es sind also mehrere Eintragungen zu ein und der selben spatial_id möglich. Bei DB-Design bedenken!

**Backend**

Es braucht auch ein Backend, mit dem manuel die Daten runtergeladen und in die DB importiert werden können (via Button). Ob mit Anmeldung, über nur intern bekannte URL oder anderer Lösung muss geklärt werden. Weiters ist ein pre-scheduled Process nötig, wann versucht werden soll von der BMI-API die Daten runter zu laden.

**Anforderungen**
- Download der XML Datei aus dem Web
  - pre-scheduled: mittels Cron-Job, CSV-Datei oder hardcoded
  - via manuellen Aufruf (via Login in Backend, oder via Frontend URL Call)
- Konvertierung der Daten aus der XML Datei in die vorgebebene Datenstruktur der postgreSQL-Datenbank
- Datenbank Modell für die Wahldaten

**Technische Umsetzung**

Aktuell denken wir darüber nach eine Flask-App auf Heroku aufzusetzen. Django ist auch eine Überlegung.

## Daten aufbereiten
Lead: Stefan / Chris

Daten der postgreSQL Datenbank für das Dashboard aufbereiten (JSON) und ausliefern. Ist von den Visualisierungen abhängig, somit der letzte Schritt.

## Daten visualisieren (Dashboard)
Lead: Chris

Es soll ein übersichtliches Dashboard geliefert werden, dass eine konsistente Geschichte erzählt.

Die Seite muss mobile-friendly sein und gut aussehen (mindestens aha-Effekt).

Anstatt die zigste Check-Box hinzuzufügen, eher Zeit in Infografiken investieren. Designer hier miteinbinden, um eine gute Geschichte zu erzählen.

Idee: Reihenfolge der Visualisierungen je nach Auszählungsgrad machen. Wenn unter X% und Wien noch nicht fertig, dann als erste Grafik die Karte des Auszählungs-Standes rendern.

Einfaches Teilen der einzelnen Grafiken alleine und der Website. Sollte in Tweets und Facebook sauber als Vorschaubild eingebettet sein.

Embedding von Karten etc. schauen, ob das einfach geht.

Gute Geschichte erzählen. Dazu Wahl-ExpertIn und DesignerIn einbinden in der Entwicklung.

**Anforderungen**

- mobile friendly, responsive
- piwik integriert
- konsistente und gut kommunizierte Story
- Basis-Visualsierungen
  - Karte zu Auszählungs-Stand
  - Karte zu aktuellem Ergebnis
  - Balkendiagramm zu aktuellem Ergebnis
  - Mandate
- einfaches Teilen der Seite
- einfaches Teilen der Inhalte (Grafiken, eventuell Daten)

**Technische Umsetzung**
- HTML5 + JavaScript
  - d3.js für die Visualisierungen
  - bootstrap js für responsive layout
- an OW-AT Desig angelehnte grafische Elemente (Buttons, Menü, Infografiken, etc.)

### aktuelle, relevante Themen
- Land-Stadt-Disparität
- Rechtsruck
- Neue Parteien und Gesichter
- Modelle
- Abwanderung SPÖ 2 FPÖ
- Rolle Verschwörungstheorien und Fake-News
- Medien (/Social Media) Beeinflussung: Twitter Bots

### Daten zum Verknüpfen
- Wikipedia
- Wikidata ([GitHub Repo Offene Wahlen - Wikidata](https://github.com/OKFNat/offenewahlen-wikidata))
- Sozio-ökonomische Daten (Open Data): Statistik Austria?, data.gv.at
- Wahlen: letzte NRWs, andere Bundesweite Wahlen, BMI, Kandidatinnen-Listen mit Personen-Informationen → Wikidata rein spielen
- Twitter-Collection: Bitte zu sammelnde Hashtags hier rein: [#nrw17, #wahl17]

### Mögliche Visualisierungen
#### Karte zu Auszählungsgrad

#### Karte Stimmen
- Parteien
- Wahlbeteiligung
- Wahlberrechtigt: junge Menschen

#### Karte Ergebnisse gemorpht
- Nach Wahlberechtigten
- Hex-Maps?

#### Mandate nach aktuellem Stand
Ideal wäre ein Parlament zu zeichnen und 

#### Regionen vergleichen
Wahlregionen, Bezirke, Länder, Listen an den genannten Kreisen.

#### Vergleich Wahlen
Mit NRW13, BPW16, Ausland

#### Karte Koalitionen
Mögliche Koalitionen durch schraffierte Flächen

#### Wählerströme
Orte mit großer Abweichung von der Prognose

#### Ideen
- Karte Korrelation zw. Wahlbeteiligung und Parteien
- Fraud Detection Ergebnis

### allererste Entwürfe und Anmerkungen
Ein ganz grobes Beispiel, in welche Richtung es gehen könnte: [Beispiel](http://drawingdata.net/offwahlen_basics2017_test/)

#### Weitere Elemente, die vorhanden sind und verwendbar wären:
- Hextiles zu Bezirken (verzerrt nach Wahlberechtigten): ![hextiles bezirke](http://www.drawingdata.net/offwahlen_basics2017_test/hextiles_bezirke.png)
- verzerrte Gemeinden: ![gemeinden](http://www.drawingdata.net/offwahlen_basics2017_test/gemeinden.png)
- Parlaments-Ansicht: ![parlament](http://www.drawingdata.net/offwahlen_basics2017_test/parlament.png)
- Scatterplot in dieser Form: [Scatterplot](http://drawingdata.net/scattermap/)

## Launch
Überlegen, wie der Launch ablaufen soll. Es den Usern einfach ermöglichen, die Inhalte zu teilen.

Es braucht eine Launch Funktion, damit über die URL am Wahltag keine falschen Visualisierungen online sind.

Bei Team und UnterstützerInnen bedanken.

Eine wichtige Frage, die man sich dazu stellen sollte: Was könnte am Wahlabend alles passieren?
- Twitter Storm
- Ergebnisse werden nicht akzeptiert: Verschwörungs-Theorien
- Einflussnahme von Aussen: z. B. Russland

### Noch zu überlegen:
- alle Grafiken müssen mit unvollständigen Daten funktionieren (Achtung auch auf Wahlkarten, v.a. bei Vergleichen)
- die BMI-Daten werden am Sonntag klar von den Hochrechnungen abweichen (da nur running total) - sollte man erklären bzw. ausweisen
- Die Mandate können ohne Bezirksergebnisse (und damit ohne Wahlkarten) nicht korrekt berechnet werden - trotzdem darstellen? Gerade die Parlamentssicht ist nicht trivial, da die Leute "richtig" gesetzt werden müssten

