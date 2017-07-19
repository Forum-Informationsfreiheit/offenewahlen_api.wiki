## Anforderungen
- Doku zu Setup Prozess: Wie bringt man App selber zum Laufen?
- Doku zu Datenmodellen
- Doku zum Repository: Mitmachen, Projekt, 
- Nennen der relevanten Ressourcen
- Kommentieren des Codes: Funktionen, Code-Abschnitte
- Wiki als Wissensammlung: Design, Ressourcen, Projekt-Management,
- Issues für Tasks nutzen

## Umsetzung

## Evaluierung

## Datenmodelle

### XML

Das BMI liefert die Ergebnisse vermutlich bei der NRW17 zum ersten Mal als XML aus. Da wir noch nicht wissen, wie der Datenstandard aussieht, haben wir selber einen zum Testen erstellt. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<election_result>
	<municipality>
	    <spatial_id>41747</spatial_id>
	    <eligible_voters>3467</eligible_voters>
	    <votes>3579</votes>
	    <valid>3531</valid>
	    <invalid>48</invalid>
	    <spoe>758</spoe>
	    <fpoe>688</fpoe>
	    <oevp>1439</oevp>
	    <kpoe>13</kpoe>
	    <gruene>384</gruene>
	    <neos>249</neos>
	    <timestamp>+2017-10-15T15:23:38Z</timestamp>
	</municipality>
	.
	.
	.
</election_result>
```

Das Beispiel-XML `example.xml` ist für Testzwecke online unter [http://stefankasberger.at/wp-content/uploads/example.xml](http://stefankasberger.at/wp-content/uploads/example.xml) aufzufinden.

Folgende 4 Ergebnisse sind darin enthalten:

**41747: Vöcklamarkt**
- fehler: `eligible_voters` ist kleiner als `votes`

**80204: Bezau**
- fehler: summe der partei-stimmen ist nicht gleich `valid`

**70367: Wattens**
- alles korrekt
- `gruene` ist ausreisser
- `invalid` ist ausreisser

**30917: Hirschbach**
- alles korrekt
- `timestamp` nach 17h



### TXT 

### postgreSQL

In postgresql wird mittels ORM für jede Klasse in `viz.models.py` ein Table angelegt. 

**Election**

- id: interne ID für die Ergebnisse, läuft inkrementell mit.
- eligible_voter: Anzahl der Wahlberechtigten
- votes: abgegebene Stimmen
- valid: Stimmen die valide sind
- invalid: Stimmen die invalide sind
- spatial_id: Gemeindekennzahl
- ts_result: Timestamp vom BMI
- ts_storage: Timestamp, wann das Ergebnis in der Datenbank abgespeichert wurde.
- spoe: Stimmen der SPÖ
- fpoe: Stimmen der FPÖ
- oevp: Stimmen der ÖVP
- neos: Stimmen der NEOS
- gruene: Stimmen der Grünen
- kpoe: Stimmen der KPÖ
- is_final: true/false, stellt dar ob das jeweilige Ergebnis das finale ist

### JSON

Die Django-App liefert JSON an das Frontend.

```json
{
	[
		{
			'id' = '',
			'eligible_voter': '',
			'votes': '',
			'valid': '',
			'invalid': '',
			'spatial_id': '',
			'ts_result': '',
			'ts_storage': '',
			'spoe': '',
			'fpoe': '',
			'oevp': '',
			'neos': '',
			'gruene': '',
			'kpoe': '',
			'is_final': ''
		},
		.
		.
		.
	]
}
```



