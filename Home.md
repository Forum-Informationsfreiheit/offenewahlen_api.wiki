Willkommen zum Wiki zu offenewahlen-nrw17 - einer Web-Visualisierung für die Ergebnisse der Nationalratswahl 2017 am 15. Oktober.

## Daten importieren
Lead: Stefan

Runterladen der Ergebnisse ab 17h vom BMI. Daten (XML) via Web-Request und in die postgreSQL Datenbank speichern (Datenformat in DB wird angelehnt an [API](https://github.com/OKFNat/offenewahlen-api)). Beachten: Die Daten zu einem Wahlsprengel können aktualisiert werden, es sind also mehrere Eintragungen zu ein und der selben spatial_id möglich. Bei DB-Design bedenken!

## Backend
Es braucht auch ein Backend, mit dem manuel die Daten gefetcht werden können (Button). Weiters ist ein pre-scheduled Process nötig, wann versucht werden soll von der BMI-API die Daten runter zu laden.

## Daten aufbereiten
Lead: Stefan / Chris

Daten der postgreSQL Datenbank für das Dashboard aufbereiten (JSON). Ist von den Visualisierungen abhängig, somit der letzte Schritt.

## Daten visualisieren (Dashboard)
Lead: Chris

Es soll ein übersichtliches Dashboard geliefert werden, dass eine konsistente Geschichte erzählt.

Die Seite muss mobile-friendly sein und gut aussehen (mindestens aha-Effekt).

Anstatt die zigste Check-Box hinzuzufügen, eher Zeit in Infografiken investieren. Designer hier miteinbinden, um eine gute Geschichte zu erzählen.

Idee: Reihenfolge der Visualisierungen je nach Auszählungsgrad machen. Wenn unter X% und Wien noch nicht fertig, dann als erste Grafik die Karte des Auszählungs-Standes rendern.

Einfaches Teilen der einzelnen Grafiken alleine und der Website. Sollte in Tweets und Facebook sauber als Vorschaubild eingebettet sein.

Embedding von Karten etc. schauen, ob das einfach geht.

Gute Geschichte erzählen. Dazu Wahl-ExpertIn und DesignerIn einbinden in der Entwicklung.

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

## Launch
Überlegen, wie der Launch ablaufen soll. Es den Usern einfach ermöglichen, die Inhalte zu teilen.








