Es soll ein übersichtliches Dashboard geliefert werden, dass eine konsistente Geschichte erzählt.

Lead: Stefan

## Ideensammlung

Anstatt die zigste Check-Box hinzuzufügen, eher Zeit in Infografiken investieren. Designer hier miteinbinden, um eine gute Geschichte zu erzählen.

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

**Zielgruppe**

**Daten zum Verknüpfen**
- Wikipedia
- Wikidata ([GitHub Repo Offene Wahlen - Wikidata](https://github.com/OKFNat/offenewahlen-wikidata))
- Sozio-ökonomische Daten (Open Data): Statistik Austria?, data.gv.at
- Wahlen: letzte NRWs, andere Bundesweite Wahlen, BMI, Kandidatinnen-Listen mit Personen-Informationen → Wikidata rein spielen
- Twitter-Collection: Bitte zu sammelnde Hashtags hier rein: [#nrw17, #wahl17]

## Mögliche Visualisierungen

**Karte zu Auszählungsgrad**

**Karte Stimmen**
- Parteien
- Wahlbeteiligung
- Wahlberrechtigt: junge Menschen

**Karte Ergebnisse gemorpht**
- Nach Wahlberechtigten
- Hex-Maps?

**Mandate nach aktuellem Stand**

Ideal wäre ein Parlament zu zeichnen und 

**Regionen vergleichen**
Gemeinden, Wahlregionen, Bezirke, Länder, Listen an den genannten Kreisen.

**Suche am Frontend**
- Gemeinde-Ergebnisse schnell anzeigen, Bezirke auch
- Vergleichen: Gemeinden, Bezirke, Länder, 

**Vergleich mit anderen Wahlen**

Mit NRW13, BPW16, Ausland

**Karte Koalitionen**
Mögliche Koalitionen durch schraffierte Flächen

**Wählerströme**
Orte mit großer Abweichung von der Prognose

**Sonstiges**
- Karte Korrelation zw. Wahlbeteiligung und Parteien
- Fraud Detection Ergebnis

**Allererste Entwürfe und Anmerkungen von Flooh**
Ein ganz grobes Beispiel, in welche Richtung es gehen könnte: [Beispiel](http://drawingdata.net/offwahlen_basics2017_test/)

**Weitere Elemente, die vorhanden sind und verwendbar wären**

- Hextiles zu Bezirken (verzerrt nach Wahlberechtigten): ![hextiles bezirke](http://www.drawingdata.net/offwahlen_basics2017_test/hextiles_bezirke.png)
- verzerrte Gemeinden: ![gemeinden](http://www.drawingdata.net/offwahlen_basics2017_test/gemeinden.png)
- Parlaments-Ansicht: ![parlament](http://www.drawingdata.net/offwahlen_basics2017_test/parlament.png)
- Scatterplot in dieser Form: [Scatterplot](http://drawingdata.net/scattermap/)

## Anforderungen

- mobile friendly, responsive
- einfaches Teilen der Page und der einzelnen Inhalte für die User. Sollte in Tweets und Facebook sauber als Vorschaubild eingebettet sein.
- Web-Analytics mittels Piwik integrieren
- manuelles aktivieren des Launches. Möglicherweise eine kurze Animation (Rakete startet oder so).
- Frage: Korrekturen von daten explizit anzeigen bzw. erforschbar machen? mut zum fehler!
- konsistente und gut kommunizierte Story die mit den Visualiserung und dem dazugehörendem Text erzählt wird
- Reihenfolge der Visualisierungen je nach Auszählungsgrad machen. Wenn unter X% und Wien noch nicht fertig, dann als erste Grafik die Karte des Auszählungs-Standes rendern.
- Embedding-Funktion der Karten und Bilder die erzeugt werden. 
- Basis-Visualsierungen
  - Karte zu Auszählungs-Stand
  - Karte zu aktuellem Ergebnis
  - Balkendiagramm zu aktuellem Ergebnis
  - Mandate?? => Die Mandate können ohne Bezirksergebnisse (und damit ohne Wahlkarten) nicht korrekt berechnet werden - trotzdem darstellen? Gerade die Parlamentssicht ist nicht trivial, da die Leute "richtig" gesetzt werden müssten
- Die visuelle Darstellung muss top sein. Wow Effekt ist die untere Messlatte.
- die Geschichte muss einfach zu verstehen sein und sich selbst erzählen.
- Frage: Minderheiten als Zielgruppe definieren. Fokus auf deren Themen und Mehrsprachige Aufbereitung. Wieviele gibt es von welcher Sprache? Vielleicht gar nicht speziell auf Minderheiten eingehen, eine Aufbereitung in deren Sprache alleine würde vermutlich schon gut sein.
- CSS mittels LESS
- Optional: Mehrsprachigkeit -> Minderheitensprachen (Serbisch, Türkisch, Slowenisch, Kroatisch,...) und Englisch, crowdsourcen der übersetzungen. Einbinden in Navigation.
- alle Grafiken müssen mit unvollständigen Daten funktionieren (Achtung auch auf Wahlkarten, v.a. bei Vergleichen)
- die BMI-Daten werden am Sonntag klar von den Hochrechnungen abweichen (da nur running total) - sollte man erklären bzw. ausweisen
- an Offene Wahlen CI anpassen
- Link zu GitHub Repo
- Logo und Link zu Offene Wahlen AT
- Logo und Link zu Open Knowledge AT
- Libaries via CDN laden

## Umsetzung

**Technik**
- HTML5
- JavaScript
  - d3.js für die Visualisierungen
  - bootstrap js für responsive layout
  - jQuery

**Design und Layout**
- an OW-AT Design angelehnte grafische Elemente (Buttons, Menü, Infografiken, Farben, etc.)
- Frage: wo setzen wir die Grenzen für Browser-Kompatibilität?

## Validierung

