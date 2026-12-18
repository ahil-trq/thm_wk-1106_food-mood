# F3 — Anwendungsfunktionen

Anwendungsfunktionen sind Berechnungen ohne eigenen Entscheidungspunkt für den Anwender. Sie laufen innerhalb der Anwendungsfälle aus [F2](F2-anwendungsfaelle.md) ab und sind einzeln testbar.

| ID | Funktion | genutzt in |
|---|---|---|
| [AF-01](#af-01--userid-erzeugen) | UserID erzeugen | UC-01 |
| [AF-02](#af-02--empfehlungsscore-berechnen) | Empfehlungsscore berechnen | UC-04 |
| [AF-03](#af-03--entfernung-berechnen) | Entfernung berechnen | UC-04, UC-05 |
| [AF-04](#af-04--öffnungsstatus-bestimmen) | Öffnungsstatus bestimmen | UC-04, UC-05 |
| [AF-05](#af-05--kandidaten-filtern) | Kandidaten filtern | UC-04 |

---

## AF-01 — UserID erzeugen

**Eingabe:** keine. **Ausgabe:** neue `UserId` ([D2.1](D2-datentypen.md#d21-userid)).

1. Ziehe 12 Zeichen gleichverteilt und kryptografisch zufällig aus dem Zeichenvorrat in D2.1.
2. Existiert bereits ein Profil mit dieser UserID, wiederhole Schritt 1 (bei 10¹⁸ möglichen Werten praktisch nie nötig).

## AF-02 — Empfehlungsscore berechnen

**Eingabe:** ein Restaurant `r`, der `SearchRequest` ([D2.10](D2-datentypen.md#d210-searchrequest)), die Entfernung aus AF-03, die Favoriten und Bewertungen des Anwenders.
**Ausgabe:** `score` (0–100) und die Liste der `RecommendationReason` ([D2.15](D2-datentypen.md#d215-recommendationreason)).

### Teilwerte (jeweils 0 bis 1)

| Teilwert | Berechnung | Gewicht |
|---|---|---|
| **Stimmung** `m` | Ist keine Stimmung gewählt: 0. Sonst mit der Regel aus `MOOD_RULES` ([D2.14](D2-datentypen.md#d214-matchrule)): 0,5 wenn die `PlaceCategory` von `r` passt, **plus** 0,5 wenn mindestens eine `CuisineGroup` von `r` passt. Für `NEUES`: 1, wenn `r` weder Favorit noch bewertet ist, sonst 0. | 40 |
| **Anlass** `o` | wie Stimmung, mit `OCCASION_RULES` | 25 |
| **Nähe** `d` | 1 − Entfernung / Radius | 20 |
| **Favorit** `f` | 1, wenn `r` Favorit ist, sonst 0 | 10 |
| **Eigene Bewertung** `s` | (Sterne − 1) / 4, wenn bewertet, sonst 0 | 5 |

```
score = runden(40·m + 25·o + 20·d + 10·f + 5·s)
```

**Sonderregel:** Hat der Anwender `r` mit 1 oder 2 Sternen bewertet, ist `score = 0`. Das Restaurant bleibt sichtbar, steht aber am Ende der Liste.

### Gründe

Für jeden Teilwert, der die Bedingung in [D2.15](D2-datentypen.md#d215-recommendationreason) erfüllt, wird ein Grund erzeugt, in der Reihenfolge der Tabelle in D2.15. Trifft keiner zu, wird `IN_RADIUS` erzeugt.

### Sortierung der Liste

1. `score` absteigend,
2. bei gleichem Score: Entfernung aufsteigend,
3. bei gleicher Entfernung: Name alphabetisch.

Angezeigt werden höchstens die **20** ersten Einträge.

### Rechenbeispiel

Suche: Stimmung `GEMUETLICH`, kein Anlass, Radius 2000 m. Restaurant „Café Zeitlos“: `CAFE`, Küche `german`, 400 m entfernt, Favorit, mit 4 Sternen bewertet.

| Teilwert | Wert | gewichtet |
|---|---|---|
| m | 0,5 (`CAFE` passt) + 0,5 (`DEUTSCH` passt) = 1 | 40 |
| o | 0 (kein Anlass) | 0 |
| d | 1 − 400/2000 = 0,8 | 16 |
| f | 1 | 10 |
| s | (4 − 1)/4 = 0,75 | 3,75 |
| **score** | | **70** |

Gründe: `MOOD_MATCH`, `NEARBY`, `FAVORITE`, `RATED_WELL`.

## AF-03 — Entfernung berechnen

**Eingabe:** zwei `GeoPoint`. **Ausgabe:** Entfernung in ganzen Metern.

Luftlinie auf der Erdkugel (Haversine-Formel, Erdradius 6 371 000 m), auf ganze Meter gerundet. Die tatsächliche Wegstrecke wird nicht berechnet.

Anzeige: unter 1000 m in Metern („350 m“), ab 1000 m in Kilometern mit einer Nachkommastelle („1,4 km“).

## AF-04 — Öffnungsstatus bestimmen

**Eingabe:** Öffnungszeiten eines Restaurants im OSM-Format `opening_hours` ([S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)), aktueller Zeitpunkt (Zeitzone Europe/Berlin).
**Ausgabe:** `OpeningState` ([D2.16](D2-datentypen.md#d216-openingstate)).

- `OPEN`, wenn die Öffnungszeiten den aktuellen Zeitpunkt einschließen,
- `CLOSED`, wenn sie ihn ausschließen,
- `UNKNOWN`, wenn keine Öffnungszeiten vorliegen oder sie nicht auswertbar sind.

Feiertage werden nicht gesondert berücksichtigt.

## AF-05 — Kandidaten filtern

**Eingabe:** von OpenStreetMap gelieferte Lokale, `SearchRequest`. **Ausgabe:** Liste der Restaurants, für die ein Score berechnet wird.

Ein Lokal wird verworfen, wenn mindestens eine der folgenden Bedingungen gilt:

1. es hat keinen Namen,
2. seine Kategorie ist keine `PlaceCategory` ([D2.7](D2-datentypen.md#d27-placecategory)),
3. seine Entfernung (AF-03) ist größer als der Radius,
4. `cuisineGroups` ist nicht leer und das Lokal gehört keiner der gewählten Gruppen an,
5. `onlyOpenNow` ist gesetzt und der Öffnungsstatus (AF-04) ist nicht `OPEN`.

Lokale mit unbekannten Öffnungszeiten werden also bei aktivem Filter „nur geöffnet“ **nicht** angezeigt.
