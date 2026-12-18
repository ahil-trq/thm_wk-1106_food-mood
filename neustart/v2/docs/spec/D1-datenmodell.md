# D1 — Datenmodell

Das fachliche Datenmodell beschreibt, welche Informationen Food-Mood kennt und wie sie zusammenhängen. Wertebereiche der Attribute stehen in [D2](D2-datentypen.md). Wie die Daten technisch gespeichert werden, beschreibt die Architektur.

![D1 Informationsmodell](diagrams-png/d1-informationsmodell.png)

Quelle: [diagrams/d1-informationsmodell.puml](diagrams/d1-informationsmodell.puml)

---

## D1.1 Persistente Entitäten

### UserProfile

Ein Anwender von Food-Mood. Es gibt kein Konto; das Profil wird allein über die `UserId` ([D2.1](D2-datentypen.md#d21-userid)) gefunden.

| Attribut | Typ | Regel |
|---|---|---|
| `userId` | `UserId` | eindeutig; wird nicht im Klartext gespeichert ([N2.4](N2-querschnittskonzepte.md#n24-datenschutz)) |
| `displayName` | `DisplayName` | Pflicht |
| `createdAt` | Zeitpunkt | wird beim Anlegen gesetzt |

### Restaurant

Ein Lokal aus OpenStreetMap ([S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)). Food-Mood pflegt keine eigenen Restaurantdaten, sondern übernimmt sie.

| Attribut | Typ | Regel |
|---|---|---|
| `osmKey` | Text | eindeutiger Schlüssel aus OSM-Objekttyp und OSM-ID, z. B. `node/2481375029` |
| `name` | Text | Pflicht (Lokale ohne Namen werden verworfen, [AF-05](F3-anwendungsfunktionen.md#af-05--kandidaten-filtern)) |
| `category` | `PlaceCategory` | Pflicht |
| `cuisineGroups` | `Liste<CuisineGroup>` | mindestens ein Eintrag; ohne Küchenangabe `SONSTIGE` |
| `location` | `GeoPoint` | Pflicht |
| `openingHours` | Text? | Öffnungszeiten im OSM-Format, unverändert übernommen |
| `address` | Text? | Straße, Hausnummer, PLZ und Ort, soweit in OSM vorhanden |

### Favorite

Markierung „gefällt mir“ eines Anwenders für ein Restaurant.

| Attribut | Typ | Regel |
|---|---|---|
| `createdAt` | Zeitpunkt | wird beim Markieren gesetzt |

### Review

Eigene Bewertung eines Restaurants. Eine Bewertung bedeutet zugleich, dass der Anwender dort war.

| Attribut | Typ | Regel |
|---|---|---|
| `stars` | `Stars` | Pflicht |
| `comment` | `ReviewComment?` | optional |
| `updatedAt` | Zeitpunkt | wird bei jeder Änderung gesetzt |

## D1.2 Nicht gespeicherte Objekte

`SearchRequest` ([D2.10](D2-datentypen.md#d210-searchrequest)) und `Recommendation` ([D2.9](D2-datentypen.md#d29-recommendation)) existieren nur während einer Suche. Insbesondere wird **der Standort des Anwenders nicht gespeichert** ([NFA-10](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)).

## D1.3 Regeln

| ID | Regel |
|---|---|
| DR-01 | Ein Anwender hat für ein Restaurant **höchstens einen** Favoriten. Erneutes Markieren hebt die Markierung auf ([UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten)). |
| DR-02 | Ein Anwender hat für ein Restaurant **höchstens eine** Bewertung. Eine erneute Bewertung ersetzt die vorherige ([UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten)). |
| DR-03 | Favoriten und Bewertungen sind **privat**: Sie sind nur mit der UserID ihres Anwenders abrufbar. |
| DR-04 | Ein Restaurant wird dauerhaft gespeichert, sobald es in einer Empfehlungsliste erscheint. So bleiben Favoriten und Bewertungen anzeigbar, auch wenn OpenStreetMap das Lokal später nicht mehr liefert. |
| DR-05 | Ändern sich die OSM-Daten eines gespeicherten Restaurants, werden sie bei der nächsten Suche, in der es vorkommt, überschrieben. |
