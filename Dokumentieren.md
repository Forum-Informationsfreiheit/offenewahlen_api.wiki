## Anforderungen

- Doku zu Setup Prozess: Wie bringt man App selber zum Laufen?
- Doku zu Datenmodellen
- Doku zum Repository: Mitmachen, Projekt, 
- Nennen der relevanten Ressourcen
- Kommentieren des Codes: Funktionen, Code-Abschnitte
- Wiki als Wissensammlung: Design, Ressourcen, Projekt-Management,
- Issues für Tasks nutzen

## Validieren

## Datenmodelle

### Basisdaten

#### municipalities_20170101

#NRW17 Visualisierung: `data/setup/municipalities_20170101.json`

- raw: CSV file `municipalities_regional-electoral-districts_20170101_1.csv`
- v1: angereichert mit Daten aus `municipalities_regional-electoral-districts_20170101_1.csv`
- v2: angereichert mit Bezirken und Bundesländern aus `states2districts_20170101`

Liste mit allen Gemeinden Österreichs am Stichtag 1. Januar 2017. Diese Datei wird zum Setup von #NRW17 verwendet.

Attribute:
- district: Bezirk
- municipality_code: Gemeinde-Code
- municipality_id: Gemeindekennzahl
- name: Name der Gemeinde
- regional_electoral_district: Kurzbezeichnung des Regionalwahlkreises, in dem die Gemeinde liegt
- state: Bundesland, in dem die Gemeinde liegt.

```json
[
  {
    "district": "Eisenstadt",
    "municipality_code": "10101",
    "municipality_id": "10101",
    "name": "Eisenstadt",
    "regional_electoral_district": "1A",
    "state": "Burgenland"
  },
  .
  .
  .
]
```

#### parties

#NRW17 Visualisierung: `data/setup/parties.json`

Liste mit allen bekannten Parteien.

Attribute:
- full_name: Vollständiger Name der Partei
- short_name: Kürzel der Partei
- family: Zugehörigkeit zur Partei-Familie (EU)
- wikidata_id: ID des zugehörigen Wikidata Items
- website: url zur offiziellen Website
- description: kurze Beschreibung der Partei

```json
{
	[
		{
			"full_name": "Kommunistische Partei Österreichs",
			"short_name": "kpoe",
			"family": "Europäische Linke (Q202649)",
			"wikidata_id": "Q161118",
			"website": "http://kpoe.at/",
			"description": ""
		},
		.
		.
		.
	]
}
```

#### elections

#NRW17 Visualisierung: `data/setup/elections.json`

Liste an Wahlen

Attribute:
- full_name: Vollständige Bezeichnung der Wahl
- short_name: Kurzbezeichnung / Akronym der Wahl, zb. NRW17
- election_type: Art der Wahl, zB Präsidentenwahl, Nationalratswahl
- election_day: Wahltag, als `yyyy-mm-dd`
- administrative_level: federal, state, district oder municipal
- wikidata_id: Wikidate ID des dazugehörigen Items

```json
{
	[
		{
			"full_name": "Nationalratswahl in Österreich 2013",
			"short_name": "nrw13",
			"election_type": "Nationalratswahl",
			"election_day": "2013-09-29",
			"administrative_level": "national",
			"wikidata_id": "Q1386143"
		}
	]
}
```

#### states2districts_20170101

#NRW17 Visualisierung: `data/setup/states2districts_20170101.json`

Mapping von allen Bezirken mit den zugehörigen Bundesländern.

Attribute:
- NAME_DISTRICT: Bezirksname
- ID_DISTRICT: Ziffer für Bezirk (2+3 Stelle des Gemeinde-Codes, zB 91582 = 15)
- ID_STATE: Ziffer für Bundesland (erste Stelle des Gemeinde-Codes, zB 91582 = 9)
- NAME_STATE: Name Bundesland

```json
{
  "ID_STATE": {
    "name": "NAME_STATE
    "districts": {
        "ID_DISTRICT": "NAME_DISTRICT",
        .
        .
        .
    }
  },
  .
  .
  .
}
```

Beispiel:
```json
{
  "1": {
    "name": "Burgenland",
    "districts": {
        "1": "Eisenstadt",
        "2": "Rust",
        "3": "Eisenstadt-Umgebung",
        "4": "Güssing",
        "5": "Jennersdorf",
        "6": "Mattersburg",
        "7": "Neusiedl am See",
        "8": "Oberpullendorf",
        "9": "Oberwart"
    }
  }
}
```

#### regional-electoral-district2municipalities_20170101

#NRW17 Visualisierung: `data/setup/regional-electoral-district2municipalities_20170101.json`

Mapping aller Regionalwahlkreise mit den darin enthaltenen Gemeinden.

Attribute:
- MUNICIPALITY_CODE: Gemeinde-Code
- SHORT_NAME: Kürzel für Regionalwahlkreis
- REGIONAL_ELECTORAL_DISTRICT_NAME: Bezeichnung des Regionalwahlkreises

```json
{
  "SHORT_NAME": {
    "municipalities": [
      "MUNICIPALITY_CODE",
      .
      .
      .
    ],
    "name": "REGIONAL_ELECTORAL_DISTRICT_NAME"
  },
}
```

Beispiel:
```json
{
  "2B": {
    "municipalities": [
      "20201",
      "20701",
      "20702",
      "20703",
      "20705",
      "20707",
      "20708",
      "20710",
      "20711",
      "20712",
      "20713",
      "20719",
      "20720",
      "20721",
      "20722",
      "20723",
      "20724",
      "20725",
      "20726",
      "20727"
    ],
    "name": "Villach"
  }
}
```

### postgreSQL

In postgresql wird mittels ORM für jede Klasse in `viz.models.py` ein Table angelegt. Am besten direkt in der Datei nachlesen, welche Daten gespeichert werden.

Aktuell sind folgende Tables vorhaden:
- Election: Wahlen
- RegionalElectoralDistrict: Regionalwahlkreise
- Party: Parteien
- Municipality: Gemeinden
- MunicipalityResult: Ergebnisse auf Gemeindeebene (ohne Partei-Ergebnisse)
- PartyResult: Partei-Ergebnisse auf Gemeindeebene
- RawData: Rohdaten

### Test-Daten

#### NRW2013

#NRW17 Visualisierung: `data/test/nrw_2013_1.json`

Ergebisse der NRW13 auf Gemeindeebene.

- raw: Rohdaten von Flooh Perlot
- v1: 
  - löschen folgender Attribute: m 
  - ausbessern der Parteikürzel von: Piraten, Der Wandel, Team Stronach, 
  - Bei der Gemeindekennzahl das "G" entfernt

Attribute:
- MUNICIPALITY_CODE: Gemeindecode
- SHORT_PARTY_NAME: Kürzel der Partei
- VOTES: Zahl der Stimmen

```json
{
  "MUNICIPALITY_CODE": {
    "SHORT_PARTY_NAME": "VOTES",
    "spoe": "303",
    "team stronach": "59",
    "oevp": "32",
    "fpoe": "133",
    "gruene": "31",
    "euaus": "None",
    "cpoe": "None",
    "pirat": "9",
    "der wandel": "None",
    "slp": "None",
    "bzoe": "26",
    "neos": "2"
  },
  .
  .
  .
```

Beispiel:
```json
{
  "61118": {
    "kpoe": "26",
    "spoe": "303",
    "team stronach": "59",
    "oevp": "32",
    "fpoe": "133",
    "gruene": "31",
    "euaus": "None",
    "votes": "627",
    "cpoe": "None",
    "valid": "621",
    "pirat": "9",
    "der wandel": "None",
    "id": "1808",
    "slp": "None",
    "bzoe": "26",
    "invalid": "6",
    "neos": "2"
  }
}
```
 
#### Ergebnis XML

#NRW17 Visualisierung: `data/test/example.xml`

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

#### Ergebnis TXT 

### Frontend JSON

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
			'party_votes': [
				'spoe': '',
				'oevp': '',
				.
				.
				.
			],
			'is_final': ''
		},
		.
		.
		.
	]
}
```
