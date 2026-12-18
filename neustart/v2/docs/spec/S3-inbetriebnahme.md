# S3 — Inbetriebnahme

Dieser Baustein legt fest, *was* für den Betrieb von Food-Mood vorhanden sein muss und *wann* das System als in Betrieb genommen gilt. Die konkreten Befehle stehen in der Installationsanleitung `INSTALL.md` im Wurzelverzeichnis, der technische Aufbau in der Architektur (Kapitel 7).

## S3.1 Umgebungen

| Umgebung | Zweck | Wer nutzt sie |
|---|---|---|
| **Entwicklung** | Entwickeln und Testen auf dem eigenen Rechner | Projektteam |
| **Produktion** | öffentlich erreichbar unter `https://foodmood-thm.de` | Anwender, Betreuer, Präsentation |

Beide Umgebungen enthalten dieselbe Anwendung. Sie unterscheiden sich nur in Adresse, Datenbank und Zugangsdaten. Zugangsdaten werden nur in der jeweiligen Umgebung hinterlegt, nie im Repository ([RB-05](P1-ziele-und-rahmenbedingungen.md#p16-rahmenbedingungen)).

## S3.2 Voraussetzungen

| Umgebung | Voraussetzung |
|---|---|
| Entwicklung | Git, Docker Desktop (unter Windows mit WSL 2), Internetzugang zu OpenStreetMap |
| Produktion | kostenlose Konten bei den Hosting-Anbietern, Zugang zur DNS-Verwaltung der Domain `foodmood-thm.de` |

Für keine Umgebung ist ein kostenpflichtiger Dienst oder ein API-Schlüssel nötig ([RB-02](P1-ziele-und-rahmenbedingungen.md#p16-rahmenbedingungen)).

## S3.3 Erstinbetriebnahme

1. **Leerer Datenbestand.** Food-Mood startet ohne Daten. Es gibt kein Vorgängersystem und keine Altdaten (S2 *Datenmigration* ist nicht anwendbar, siehe [README](README.md#nicht-anwendbare-bausteine)).
2. **Datenbankstruktur anlegen.** Die Struktur wird beim ersten Start automatisch angelegt.
3. **Anwendung starten** und Erreichbarkeit prüfen.
4. **Abnahme:** Die Inbetriebnahme gilt als erfolgreich, wenn in der Zielumgebung folgende Prüfungen bestanden sind:

| Prüfung | Kriterium |
|---|---|
| Erreichbarkeit | M-01 erscheint; in Produktion über HTTPS ([NFA-13](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)) |
| Profil | [AC-01.1](F2-anwendungsfaelle.md#uc-01--profil-anlegen) und [AC-02.1](F2-anwendungsfaelle.md#uc-02--profil-laden) bestanden |
| Suche | [AK-02](P1-ziele-und-rahmenbedingungen.md#p17-abnahmekriterien) bestanden (mindestens 5 Empfehlungen in Gießen) |
| Eigene Erfahrungen | [AC-06.1](F2-anwendungsfaelle.md#uc-06--favorit-umschalten) und [AC-07.1](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten) bestanden |

## S3.4 Betrieb

| Thema | Festlegung |
|---|---|
| Betriebszeitraum | ab Abnahme bis zur Präsentation (M4) |
| Kaltstart | Der kostenlose Server-Tarif legt den Server nach einiger Zeit ohne Anfragen schlafen. Die erste Anfrage danach kann bis zu etwa einer Minute dauern; das wird für das Studienprojekt akzeptiert. Vor einer Vorführung wird die App einmal aufgerufen. Die Antwortzeiten aus [N1.1](N1-nichtfunktionale-anforderungen.md#n11-leistung) gelten ohne Kaltstart. |
| Datensicherung | Keine eigene Sicherung im MVP. Verloren gehen könnten höchstens Testprofile; das Risiko wird akzeptiert. |
| Aktualisierung | Eine neue Version wird aus dem Hauptzweig des Repositorys bereitgestellt; gespeicherte Daten bleiben erhalten ([NFA-09](N1-nichtfunktionale-anforderungen.md#n13-zuverlässigkeit)). |
