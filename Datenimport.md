Lead: Stefan

Runterladen der Ergebnisse ab 17h vom BMI. Daten (XML) via Web-Request und in die postgreSQL Datenbank speichern (Datenformat in DB wird angelehnt an [API](https://github.com/OKFNat/offenewahlen-api)). Beachten: Die Daten zu einem Wahlsprengel können aktualisiert werden, es sind also mehrere Eintragungen zu ein und der selben spatial_id möglich. Bei DB-Design bedenken!

## Anforderungen

Es braucht auch ein Backend, mit dem manuel die Daten runtergeladen und in die DB importiert werden können (via Button). Ob mit Anmeldung, über nur intern bekannte URL oder anderer Lösung muss geklärt werden. Weiters ist ein pre-scheduled Process nötig, wann versucht werden soll von der BMI-API die Daten runter zu laden.

- Download der XML Datei aus dem Web
  - pre-scheduled: mittels Cron-Job, CSV-Datei oder hardcoded
  - via manuellen Aufruf (via Login in Backend, oder via Frontend URL Call)
- Konvertierung der Daten aus der XML Datei in die vorgebebene Datenstruktur der postgreSQL-Datenbank
- Datenbank Modell für die Wahldaten
- Import einer alten Wahl zum Testen
- Import des alten TXT-Fileformats als Fallback
- Import von Partei-Listen
- Import von Gemeinde-Listen

## Umsetzung

Aktuell denken wir darüber nach eine Flask-App auf Heroku aufzusetzen. Django ist auch eine Überlegung.

- Heuristiken für Korrektheit und Komplettheit
- Calls und Scheduling von Datendownload soll in App gemacht werden.

## Evaluierung
