# S1 — Nachbarsysteme

## S1.1 Übersicht

| ID | Nachbarsystem | Zweck | genutzt in | Richtung |
|---|---|---|---|---|
| NB-01 | OpenStreetMap – Overpass API | Restaurantdaten im Umkreis | [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern) | Food-Mood fragt an, Overpass liefert |
| NB-02 | Standortdienst des Browsers | aktuelle Position des Anwenders | [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) | Food-Mood fragt an, Browser liefert |
| NB-03 | openstreetmap.org | Kartenansicht eines Restaurants | [UC-05](F2-anwendungsfaelle.md#uc-05--restaurantdetails-ansehen) | nur Verweis, kein Datenaustausch |

Weitere Systeme werden bewusst **nicht** angebunden, insbesondere keine Adresssuche (Geocoding), keine eingebetteten Karten und keine kommerziellen Restaurantdienste ([P1.5](P1-ziele-und-rahmenbedingungen.md#nicht-im-umfang)).

---

## S1.2 NB-01 — OpenStreetMap Overpass API

**Was es ist:** OpenStreetMap (OSM) ist eine frei nutzbare, von Freiwilligen gepflegte Weltkarte. Die Overpass API ist ein öffentlicher, kostenloser Lesedienst, der OSM-Objekte nach Merkmalen und Gebiet liefert.

**Was Food-Mood anfragt:** alle Objekte mit `amenity` = `restaurant`, `cafe`, `fast_food` oder `pub` im Umkreis `radius` um den Suchstandort ([D2.10](D2-datentypen.md#d210-searchrequest)).

**Welche Daten übernommen werden:**

| OSM-Merkmal | Attribut in [D1](D1-datenmodell.md#restaurant) | Bemerkung |
|---|---|---|
| Objekttyp + ID (z. B. `node` 2481375029) | `osmKey` | `node/2481375029` |
| `name` | `name` | fehlt er, wird das Objekt verworfen |
| `amenity` | `category` | Zuordnung nach [D2.7](D2-datentypen.md#d27-placecategory) |
| `cuisine` | `cuisineGroups` | Zuordnung nach [D2.8](D2-datentypen.md#d28-cuisinegroup) |
| Koordinaten (bei Flächen: Mittelpunkt) | `location` | |
| `opening_hours` | `openingHours` | unverändert, Auswertung durch [AF-04](F3-anwendungsfunktionen.md#af-04--öffnungsstatus-bestimmen) |
| `addr:street`, `addr:housenumber`, `addr:postcode`, `addr:city` | `address` | zusammengesetzt, soweit vorhanden |

**Erwartungen und Pflichten:**

| Thema | Festlegung |
|---|---|
| Zugang | ohne Anmeldung und ohne Schlüssel |
| Nutzungsbedingungen | Der öffentliche Dienst bittet um weniger als 10 000 Anfragen und 1 GB Daten pro Tag. Food-Mood fragt dasselbe Gebiet höchstens einmal in 24 h ab ([NFA-08](N1-nichtfunktionale-anforderungen.md#n13-zuverlässigkeit)) und gibt sich bei jeder Anfrage mit seinem Namen zu erkennen. |
| Lizenz | Open Database License (ODbL). Pflicht zur Namensnennung „© OpenStreetMap-Mitwirkende“ ([N2.5](N2-querschnittskonzepte.md#n25-sprache-und-darstellung)). |
| Verfügbarkeit | nicht garantiert; Überlastung und Ausfälle kommen vor. Verhalten: [NFA-07](N1-nichtfunktionale-anforderungen.md#n13-zuverlässigkeit), Meldung MSG-02 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)). |
| Datenqualität | Angaben zu Küche, Öffnungszeiten und Adresse fehlen bei manchen Lokalen. Das wird angezeigt, nicht ergänzt (`SONSTIGE`, „Öffnungszeiten unbekannt“). |

## S1.3 NB-02 — Standortdienst des Browsers

**Was es ist:** Moderne Browser stellen Webseiten auf Nachfrage die Position des Geräts bereit (W3C Geolocation API).

| Thema | Festlegung |
|---|---|
| Zustimmung | Der Browser fragt den Anwender selbst; Food-Mood fragt erst, wenn der Anwender „Mein Standort“ wählt. |
| Voraussetzung | Funktioniert nur, wenn die App über HTTPS (oder lokal über `localhost`) aufgerufen wird. |
| Wartezeit | höchstens 10 s, danach MSG-06 ([UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen)) |
| Genauigkeit | wird übernommen, wie geliefert; für einen Suchradius ab 500 m genügt die übliche Genauigkeit |

## S1.4 NB-03 — openstreetmap.org

In M-05 führt der Verweis „In OpenStreetMap öffnen“ auf die Seite des Objekts, z. B. `https://www.openstreetmap.org/node/2481375029`. Food-Mood tauscht dabei keine Daten aus; der Verweis öffnet sich in einem neuen Tab.
