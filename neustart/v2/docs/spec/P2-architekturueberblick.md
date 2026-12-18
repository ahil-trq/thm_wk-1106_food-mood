# P2 — Architekturüberblick

Dieser Baustein gibt den groben Rahmen vor, in dem die übrige Spezifikation gelesen wird. Die ausgearbeitete Architektur mit Bausteinen, Abläufen und Entscheidungen steht unter [`docs/arch/`](../arch/).

![P2 Systemkontext](diagrams-png/p2-systemkontext.png)

Quelle: [diagrams/p2-systemkontext.puml](diagrams/p2-systemkontext.puml)

## P2.1 Grobe Gliederung

| Teil | Aufgabe | Bezug |
|---|---|---|
| **Benutzeroberfläche** | läuft im Browser des Anwenders; zeigt die Masken, prüft Eingaben vorab, fragt den Standort an, merkt sich die UserID auf dem Gerät | [B1](B1-dialogspezifikation.md), [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) |
| **Anwendungskern** | läuft auf einem Server; prüft Eingaben verbindlich, ruft Restaurantdaten ab, berechnet Empfehlungen, verwaltet Profile, Favoriten und Bewertungen | [F3](F3-anwendungsfunktionen.md), [N2.3](N2-querschnittskonzepte.md#n23-validierung) |
| **Datenhaltung** | speichert die persistenten Entitäten aus D1 dauerhaft | [D1](D1-datenmodell.md) |

## P2.2 Festlegungen mit Auswirkung auf die Spezifikation

- **Restaurantdaten werden vom Server abgerufen, nicht vom Browser.** Nur so lassen sich die Nutzungsbedingungen von OpenStreetMap einhalten (dasselbe Gebiet höchstens einmal in 24 h, [S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)), und der Browser spricht mit keinem Dritten ([NFA-14](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)).
- **Der Standort verlässt den Browser nur als Teil einer Suchanfrage** und wird nicht gespeichert ([NFA-10](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)).
- **Es gibt kein Benutzerkonto.** Die UserID ersetzt Anmeldung und Passwort ([N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login)).
