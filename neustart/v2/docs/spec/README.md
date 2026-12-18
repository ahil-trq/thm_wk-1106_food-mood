# Food-Mood — Spezifikation

Diese Spezifikation beschreibt, **was** Food-Mood leisten soll und **warum**. Sie ist nach den Bausteinen von Siedersleben gegliedert [1]. Wie das System technisch aufgebaut ist, beschreibt die Architektur unter [`docs/arch/`](../arch/).

## E1 — Leseanleitung

**Zielgruppen**

| Leser | Empfohlener Einstieg |
|---|---|
| Betreuer / Gutachter | P1 → F2 → D2 → B1 |
| Entwickler im Team | F2 → F3 → D1/D2 → N2, dann die Architektur |
| Neue Teammitglieder | P1 → F1 → F2 |

**Reihenfolge für das vollständige Lesen:** P1 (Ziele, Umfang) → P2 (grober Rahmen) → F1 (Prozess) → F2 (Anwendungsfälle) → F3 (Berechnungen) → D1/D2 (Daten) → B1 (Masken) → S1/S3 (Umfeld, Betrieb) → N1/N2 (Qualitäten, Querschnitt). E2 (Glossar) bei Bedarf.

**Konventionen**

- Ein Baustein = eine Datei, benannt `<Kürzel>-<thema>.md`.
- Jede Festlegung steht **genau einmal**; andere Stellen verweisen darauf.
- Kennungen: `UC-nn` Anwendungsfall, `AC-nn.m` Akzeptanzkriterium, `AF-nn` Anwendungsfunktion, `DR-nn` Datenregel, `NFA-nn` nichtfunktionale Anforderung, `NB-nn` Nachbarsystem, `M-nn` Maske, `MSG-nn` Meldung, `AK-nn` Abnahmekriterium, `RB-nn` Rahmenbedingung, `Z-nn` Ziel.
- Datentypen aus D2 stehen in `Code-Schrift` und heißen in Architektur und Code genauso.
- Diagramme liegen als PlantUML-Quelle in [`diagrams/`](diagrams/) und als Bild in [`diagrams-png/`](diagrams-png/); Wireframes als HTML in [`mockups/`](mockups/) und als Bild in [`mockups-png/`](mockups-png/). Maßgeblich ist jeweils die Quelle.

## Bausteinindex

| Block | Baustein | Datei |
|---|---|---|
| 1. Projektgrundlagen | P1 Ziele und Rahmenbedingungen | [P1-ziele-und-rahmenbedingungen.md](P1-ziele-und-rahmenbedingungen.md) |
| | P2 Architekturüberblick | [P2-architekturueberblick.md](P2-architekturueberblick.md) |
| 2. Abläufe und Funktionen | F1 Geschäftsprozesse | [F1-geschaeftsprozesse.md](F1-geschaeftsprozesse.md) |
| | F2 Anwendungsfälle | [F2-anwendungsfaelle.md](F2-anwendungsfaelle.md) |
| | F3 Anwendungsfunktionen | [F3-anwendungsfunktionen.md](F3-anwendungsfunktionen.md) |
| 3. Daten | D1 Datenmodell | [D1-datenmodell.md](D1-datenmodell.md) |
| | D2 Datentypenverzeichnis | [D2-datentypen.md](D2-datentypen.md) |
| 4. Benutzerschnittstelle | B1 Dialogspezifikation | [B1-dialogspezifikation.md](B1-dialogspezifikation.md) |
| | B2 Batch | nicht anwendbar |
| | B3 Druckausgaben | nicht anwendbar |
| 5. Schnittstellen | S1 Nachbarsysteme | [S1-nachbarsysteme.md](S1-nachbarsysteme.md) |
| | S2 Datenmigration | nicht anwendbar |
| | S3 Inbetriebnahme | [S3-inbetriebnahme.md](S3-inbetriebnahme.md) |
| 6. Übergreifendes | N1 Nichtfunktionale Anforderungen | [N1-nichtfunktionale-anforderungen.md](N1-nichtfunktionale-anforderungen.md) |
| | N2 Querschnittskonzepte | [N2-querschnittskonzepte.md](N2-querschnittskonzepte.md) |
| 7. Ergänzendes | E1 Leseanleitung | dieses Dokument |
| | E2 Glossar | [E2-glossar.md](E2-glossar.md) |

## Nicht anwendbare Bausteine

| Baustein | Begründung |
|---|---|
| B2 Batch | Food-Mood hat keine Verarbeitung ohne Anwenderinteraktion. Alle Berechnungen laufen innerhalb einer Anfrage des Anwenders. |
| B3 Druckausgaben | Food-Mood erzeugt keine Berichte, Listen oder Dokumente zum Drucken. |
| S2 Datenmigration | Es gibt kein Vorgängersystem mit Daten, die übernommen werden müssten. Die erste Version des Projekts (Sommersemester 2026) wird nicht weiterbetrieben; ihre Daten werden nicht übernommen. |

## Rückverfolgbarkeit

| Ziel (P1) | Anwendungsfälle (F2) | Funktionen (F3) | Daten (D1/D2) | Abnahme |
|---|---|---|---|---|
| Z-01 passende Liste | UC-03, UC-04 | AF-02, AF-03, AF-05 | `SearchRequest`, `Recommendation`, `MatchRule` | AK-01, AK-02 |
| Z-02 nachvollziehbar | UC-04, UC-05 | AF-02 | `RecommendationReason` | AK-03 |
| Z-03 eigene Erfahrungen | UC-06, UC-07, UC-08 | AF-02 | `Favorite`, `Review` | AK-04 |
| Z-04 ohne Registrierung | UC-01, UC-02 | AF-01 | `UserProfile`, `UserId` | AK-05, AK-06 |

## Eingesetzte KI-Werkzeuge

| Werkzeug | Wofür |
|---|---|
| Claude Code (Anthropic) | Entwurf der Bausteine nach den Vorgaben des Teams und dem Feedback zur ersten Projektversion; Entwurf der PlantUML-Diagramme und HTML-Wireframes |

**Prüfung der Ergebnisse:** Jeder Baustein wurde von dem Teammitglied, das ihn verantwortet, gelesen, mit den übrigen Bausteinen abgeglichen und überarbeitet, bevor er committet wurde. Querverweise, Kennungen und das Rechenbeispiel in AF-02 wurden von Hand nachgeprüft. Jedes Diagramm wurde gerendert und auf Lesbarkeit geprüft. Inhaltliche Entscheidungen (Umfang, Regeltabellen, Vereinfachungen gegenüber Version 1) hat das Team getroffen.

## Quellen

[1] Siedersleben, J. (Hrsg.): *Softwaretechnik — Praxiswissen für Softwareingenieure.* 2. Aufl., München: Hanser, 2003, Kap. 4.
[2] ISO/IEC 25010:2011: *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models.* (Gliederung von N1)
[3] OpenStreetMap Wiki: *Overpass API.* https://wiki.openstreetmap.org/wiki/Overpass_API (Nutzungsbedingungen des öffentlichen Dienstes, S1.2)
[4] OpenStreetMap Foundation: *Copyright and License.* https://www.openstreetmap.org/copyright (ODbL, Namensnennung, N2.5)
[5] OpenStreetMap Wiki: *Key:opening_hours* und *Key:cuisine.* https://wiki.openstreetmap.org/wiki/Key:opening_hours, https://wiki.openstreetmap.org/wiki/Key:cuisine (F3, D2.8)
[6] W3C: *Geolocation API.* https://www.w3.org/TR/geolocation/ (S1.3)
[7] Verordnung (EU) 2016/679 (DSGVO), Art. 5 Abs. 1 lit. c — Datenminimierung (N2.4)
[8] Lucke, C.: *Wirtschaftsinformatik-Projekt I (Softwaretechnik) — WK_1106.* https://github.com/carstenlucke/thm_wkb_wk-1106 (Vorgaben zu Struktur und Bewertung)
