
Lead: Stefan

Es soll ein übersichtliches Dashboard geliefert werden, dass eine konsistente Geschichte erzählt.

Die Seite muss mobile-friendly sein und gut aussehen (mindestens aha-Effekt).

Anstatt die zigste Check-Box hinzuzufügen, eher Zeit in Infografiken investieren. Designer hier miteinbinden, um eine gute Geschichte zu erzählen.

Idee: Reihenfolge der Visualisierungen je nach Auszählungsgrad machen. Wenn unter X% und Wien noch nicht fertig, dann als erste Grafik die Karte des Auszählungs-Standes rendern.

Einfaches Teilen der einzelnen Grafiken alleine und der Website. Sollte in Tweets und Facebook sauber als Vorschaubild eingebettet sein.

Embedding von Karten etc. schauen, ob das einfach geht.

Gute Geschichte erzählen. Dazu Wahl-ExpertIn und DesignerIn einbinden in der Entwicklung.

**aktuelle, relevante Themen**
- Land-Stadt-Disparität
- Rechtsruck
- Neue Parteien und Gesichter
- Modelle
- Abwanderung SPÖ 2 FPÖ
- Rolle Verschwörungstheorien und Fake-News
- Medien (/Social Media) Beeinflussung: Twitter Bots
- Minderheiten: aufbereiten der Wahlergebnis speziell mit Minderheiten bzw. Fremdsprachige als Zielgruppe
- Glaubwürigkeit: sind Wahlen, Demokratie überhaupt noch glaubwürdig?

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


- alle Grafiken müssen mit unvollständigen Daten funktionieren (Achtung auch auf Wahlkarten, v.a. bei Vergleichen)
- die BMI-Daten werden am Sonntag klar von den Hochrechnungen abweichen (da nur running total) - sollte man erklären bzw. ausweisen
- Die Mandate können ohne Bezirksergebnisse (und damit ohne Wahlkarten) nicht korrekt berechnet werden - trotzdem darstellen? Gerade die Parlamentssicht ist nicht trivial, da die Leute "richtig" gesetzt werden müssten


## Anforderungen

- mobile friendly, responsive
- Es den Usern einfach ermöglichen, die Inhalte zu teilen.
- piwik integriert
- manuelles aktivieren des Launches. Möglicherweise eine kurze Animation (Rakete startet oder so).
- optional: korrekturen von daten explizit anzeigen bzw. erforschbar machen. mut zum fehler!
- konsistente und gut kommunizierte Story
- Basis-Visualsierungen
  - Karte zu Auszählungs-Stand
  - Karte zu aktuellem Ergebnis
  - Balkendiagramm zu aktuellem Ergebnis
  - Mandate
- einfaches Teilen der Seite
- einfaches Teilen der Inhalte (Grafiken, eventuell Daten)
- wow effekt
- die geschichte muss einfach zu verstehen sein und sich selbst erzählen.
- LESS
- Optional: Mehrsprachigkeit -> Minderheitensprachen (Serbisch, Türkisch, Slowenisch, Kroatisch,...) und Englisch, crowdsourcen der übersetzungen
- stats view: eigene seite für das projekt team, um anhand von plots und metriken die korrektheit der importieren daten checken zu können. scatter plot, sum-checks, etc.

## Umsetzung

- HTML5 + JavaScript
  - d3.js für die Visualisierungen
  - bootstrap js für responsive layout
- an OW-AT Desig angelehnte grafische Elemente (Buttons, Menü, Infografiken, etc.)
- Frontend: vue.js oder jquery. Ajax zu datenupdates.
- Suche am Frontend: 
  - Gemeinde-Ergebnisse schnell anzeigen, Bezirke auch
  - Vergleichen: Gemeinden, Bezirke, Länder, 
- JavaScript: Libraries via CDN holen.


## Evaluierung


