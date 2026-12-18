# D2 — Datentypenverzeichnis

Dieses Verzeichnis legt Wertebereiche und Formate fest. Die Namen der Datentypen (z. B. `Mood`, `Recommendation`) werden **unverändert** in Architektur und Code verwendet. Die Entitäten, die diese Typen nutzen, stehen in [D1](D1-datenmodell.md).

Schreibweise: `Liste<X>` = geordnete Liste; `?` = optional.

---

## D2.1 UserId

Persönlicher Zugangscode, der ein Konto ersetzt ([N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login)).

| Eigenschaft | Festlegung |
|---|---|
| Länge | 12 Zeichen |
| Zeichenvorrat | `0–9` und `A–Z` **ohne** `I`, `L`, `O`, `U` (32 Zeichen; verwechselbare Zeichen entfallen) |
| Anzahl möglicher Werte | 32¹² ≈ 1,15 · 10¹⁸ |
| Anzeige | drei Vierergruppen mit Bindestrich, z. B. `7KQ4-M2XD-9HTA` |
| Eingabe | Groß-/Kleinschreibung egal; Bindestriche und Leerzeichen werden ignoriert |
| Erzeugung | ausschließlich durch das System, zufällig ([AF-01](F3-anwendungsfunktionen.md#af-01--userid-erzeugen)) |
| Speicherung | nie im Klartext, nur als nicht umkehrbarer Prüfwert ([N2.4](N2-querschnittskonzepte.md#n24-datenschutz)) |

## D2.2 DisplayName

Frei gewählter Anzeigename für die persönliche Begrüßung. Muss kein echter Name sein.

| Eigenschaft | Festlegung |
|---|---|
| Länge | 1–40 Zeichen nach Entfernen führender/abschließender Leerzeichen |
| Zeichen | beliebige druckbare Zeichen, keine Zeilenumbrüche |

## D2.3 GeoPoint

Geografische Position.

| Feld | Typ | Wertebereich |
|---|---|---|
| `latitude` | Dezimalzahl | −90 … 90, mindestens 4 Nachkommastellen |
| `longitude` | Dezimalzahl | −180 … 180, mindestens 4 Nachkommastellen |

## D2.4 Mood

Stimmung des Anwenders.

| Wert | Anzeige | Bedeutung |
|---|---|---|
| `GEMUETLICH` | Gemütlich | entspannt, Zeit haben |
| `ROMANTISCH` | Romantisch | besonderer Abend zu zweit |
| `SCHNELL` | Schnell | wenig Zeit |
| `GESELLIG` | Gesellig | mit mehreren Leuten, locker |
| `NEUES` | Etwas Neues | Lust, etwas Unbekanntes auszuprobieren |

## D2.5 Occasion

Anlass des Restaurantbesuchs.

| Wert | Anzeige |
|---|---|
| `DATE` | Date |
| `FAMILIE` | Familie |
| `FREUNDE` | Freunde |
| `MITTAGSPAUSE` | Mittagspause |
| `UNI` | Uni / Lerngruppe |

## D2.6 City

Feste Auswahl für die manuelle Standortwahl ([UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen)). Der Bezugspunkt ist jeweils die Stadtmitte.

| Wert | Anzeige | `GeoPoint` |
|---|---|---|
| `GIESSEN` | Gießen | 50.5841, 8.6784 |
| `FRIEDBERG` | Friedberg (Hessen) | 50.3355, 8.7550 |
| `WETZLAR` | Wetzlar | 50.5558, 8.5049 |
| `MARBURG` | Marburg | 50.8021, 8.7667 |
| `FRANKFURT` | Frankfurt am Main | 50.1109, 8.6821 |

## D2.7 PlaceCategory

Art des Lokals. Entspricht dem OpenStreetMap-Merkmal `amenity` ([S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)). Lokale mit anderen Werten werden nicht berücksichtigt.

| Wert | Anzeige | OSM `amenity` |
|---|---|---|
| `RESTAURANT` | Restaurant | `restaurant` |
| `CAFE` | Café | `cafe` |
| `FAST_FOOD` | Imbiss | `fast_food` |
| `PUB` | Kneipe | `pub` |

## D2.8 CuisineGroup

Zusammenfassung der OSM-Küchenangaben (`cuisine`, mehrere Werte durch `;` getrennt) zu wenigen Gruppen für Filter und Regeln. Ein Restaurant kann mehreren Gruppen angehören.

| Wert | Anzeige | OSM `cuisine`-Werte |
|---|---|---|
| `ITALIENISCH` | Italienisch | `italian` |
| `PIZZA` | Pizza | `pizza` |
| `ASIATISCH` | Asiatisch | `asian`, `chinese`, `japanese`, `sushi`, `thai`, `vietnamese`, `korean` |
| `INDISCH` | Indisch | `indian`, `nepalese` |
| `DEUTSCH` | Deutsch / regional | `german`, `regional` |
| `MEDITERRAN` | Mediterran | `greek`, `mediterranean`, `spanish`, `french`, `turkish` |
| `DOENER` | Döner | `kebab` |
| `BURGER` | Burger | `burger` |
| `SONSTIGE` | Sonstige | jeder andere Wert sowie fehlende Angabe |

## D2.9 Recommendation

Ein Eintrag der Empfehlungsliste. Wird bei jeder Suche neu berechnet und nicht gespeichert.

| Feld | Typ | Beschreibung |
|---|---|---|
| `restaurant` | Restaurant ([D1](D1-datenmodell.md#restaurant)) | das empfohlene Lokal |
| `score` | Ganzzahl 0–100 | Passung laut [AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen) |
| `distanceMeters` | Ganzzahl ≥ 0 | Luftlinie zum Suchstandort ([AF-03](F3-anwendungsfunktionen.md#af-03--entfernung-berechnen)) |
| `reasons` | `Liste<RecommendationReason>` | mindestens ein Eintrag |
| `isFavorite` | Wahrheitswert | Restaurant ist Favorit des Anwenders |
| `ownStars` | `Stars?` | eigene Bewertung, falls vorhanden |

## D2.10 SearchRequest

Eingaben einer Suche ([UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern)).

| Feld | Typ | Pflicht | Regel |
|---|---|---|---|
| `location` | `GeoPoint` | ja | aus Gerätestandort oder `City` |
| `mood` | `Mood?` | – | `mood` **oder** `occasion` muss gesetzt sein |
| `occasion` | `Occasion?` | – | siehe `mood` |
| `radius` | `SearchRadius` | ja | Vorgabe `2000` |
| `cuisineGroups` | `Liste<CuisineGroup>` | nein | leer = alle Küchen |
| `onlyOpenNow` | Wahrheitswert | ja | Vorgabe `false` |

## D2.11 SearchRadius

Suchradius in Metern. Erlaubte Werte: `500`, `1000`, `2000`, `5000`. Vorgabe: `2000`.

## D2.12 Stars

Eigene Bewertung. Ganzzahl **1–5**; 1 = schlecht, 5 = sehr gut.

## D2.13 ReviewComment

Optionaler Freitext zu einer Bewertung. 0–280 Zeichen; leere Eingabe wird als „kein Kommentar“ gespeichert.

## D2.14 MatchRule

Regeltabellen, die festlegen, welche Lokale zu einer Stimmung bzw. einem Anlass passen. Eine Regel besteht aus einer Menge `PlaceCategory` und einer Menge `CuisineGroup`. Die Auswertung beschreibt [AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen).

**Stimmungsregeln (`MOOD_RULES`)**

| Mood | passende `PlaceCategory` | passende `CuisineGroup` |
|---|---|---|
| `GEMUETLICH` | `CAFE`, `PUB` | `DEUTSCH`, `ITALIENISCH` |
| `ROMANTISCH` | `RESTAURANT` | `ITALIENISCH`, `MEDITERRAN`, `ASIATISCH` |
| `SCHNELL` | `FAST_FOOD`, `CAFE` | `BURGER`, `PIZZA`, `DOENER` |
| `GESELLIG` | `PUB`, `RESTAURANT` | `DEUTSCH`, `MEDITERRAN`, `BURGER`, `PIZZA` |
| `NEUES` | *Sonderregel:* passt, wenn das Restaurant weder Favorit ist noch vom Anwender bewertet wurde | – |

**Anlassregeln (`OCCASION_RULES`)**

| Occasion | passende `PlaceCategory` | passende `CuisineGroup` |
|---|---|---|
| `DATE` | `RESTAURANT` | `ITALIENISCH`, `MEDITERRAN`, `ASIATISCH` |
| `FAMILIE` | `RESTAURANT` | `DEUTSCH`, `ITALIENISCH`, `PIZZA` |
| `FREUNDE` | `PUB`, `RESTAURANT` | `BURGER`, `PIZZA`, `MEDITERRAN` |
| `MITTAGSPAUSE` | `FAST_FOOD`, `CAFE` | `DOENER`, `ASIATISCH`, `PIZZA` |
| `UNI` | `CAFE`, `FAST_FOOD` | `DOENER`, `BURGER`, `PIZZA` |

Die Tabellen sind bewusst einfach und vom Team festgelegt. Sie können ohne Änderung der übrigen Spezifikation angepasst werden.

## D2.15 RecommendationReason

Ein Grund, der zu einer Empfehlung angezeigt wird.

| Code | Bedingung | Anzeigetext (Beispiel) |
|---|---|---|
| `MOOD_MATCH` | Stimmungsanteil > 0 | „Passt zu *Gemütlich*“ |
| `OCCASION_MATCH` | Anlassanteil > 0 | „Passt zu *Date*“ |
| `NEARBY` | Entfernung ≤ 500 m | „Nur 350 m entfernt“ |
| `FAVORITE` | Restaurant ist Favorit | „Einer deiner Favoriten“ |
| `RATED_WELL` | eigene Bewertung ≥ 4 Sterne | „Von dir mit 4 Sternen bewertet“ |
| `RATED_POORLY` | eigene Bewertung ≤ 2 Sterne | „Von dir mit 2 Sternen bewertet“ |
| `IN_RADIUS` | keine der obigen Bedingungen trifft zu | „Im Umkreis von 2 km“ |

`IN_RADIUS` stellt sicher, dass jede Empfehlung mindestens einen Grund hat ([AK-03](P1-ziele-und-rahmenbedingungen.md#p17-abnahmekriterien)).

## D2.16 OpeningState

Öffnungsstatus eines Restaurants zum aktuellen Zeitpunkt ([AF-04](F3-anwendungsfunktionen.md#af-04--öffnungsstatus-bestimmen)).

| Wert | Anzeige |
|---|---|
| `OPEN` | Jetzt geöffnet |
| `CLOSED` | Jetzt geschlossen |
| `UNKNOWN` | Öffnungszeiten unbekannt |
