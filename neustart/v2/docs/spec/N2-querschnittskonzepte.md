# N2 — Querschnittskonzepte

Querschnittskonzepte legen fachliche Regeln fest, die in mehreren Anwendungsfällen gleich gelten. Wie sie technisch umgesetzt werden, beschreibt die Architektur (Kapitel 8).

## N2.1 Identität ohne Login

Food-Mood kennt keine Konten. Ein Profil wird allein durch seine **UserID** ([D2.1](D2-datentypen.md#d21-userid)) identifiziert.

| Regel | Festlegung |
|---|---|
| Entstehung | Die UserID wird in [UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen) vom System erzeugt und genau einmal groß angezeigt. |
| Merken auf dem Gerät | Das Gerät merkt sich die UserID, bis der Anwender sich abmeldet. Beim nächsten Öffnen wird das Profil automatisch geladen ([UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden)). |
| Wechsel des Geräts | Der Anwender gibt die UserID auf dem neuen Gerät ein ([UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden)). Mehrere Geräte können gleichzeitig dasselbe Profil nutzen. |
| Abmelden | Das Gerät vergisst die UserID. Das Profil selbst bleibt bestehen. Vor dem Abmelden zeigt die App die UserID noch einmal an. |
| Verlust | Eine verlorene UserID kann nicht wiederhergestellt werden. Das Profil ist dann nicht mehr erreichbar. |
| Wer die UserID kennt, … | … hat vollen Zugriff auf das Profil. Die UserID ist deshalb wie ein Passwort zu behandeln. Der Hinweis in M-02 sagt das ausdrücklich. |

Diese Lösung ist bewusst einfach und hat Grenzen (kein zweiter Faktor, keine Wiederherstellung). Die Abwägung gegenüber einem klassischen Login dokumentiert die Architektur als Architekturentscheidung.

## N2.2 Fehlermeldungen

Meldungen erscheinen in der Maske, in der der Fehler auftritt, direkt über dem betroffenen Bereich. Eingaben des Anwenders bleiben immer erhalten. Es gibt einen festen Katalog; andere Texte werden nicht angezeigt.

| ID | Situation | Text |
|---|---|---|
| MSG-01 | Server nicht erreichbar oder unerwarteter Fehler | „Food-Mood ist gerade nicht erreichbar. Bitte versuche es gleich noch einmal.“ |
| MSG-02 | OpenStreetMap nicht erreichbar oder zu langsam ([UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern)) | „Restaurantdaten sind gerade nicht verfügbar. Bitte versuche es gleich noch einmal.“ |
| MSG-03 | Anzeigename ungültig ([UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen)) | „Bitte gib einen Namen mit 1 bis 40 Zeichen ein.“ |
| MSG-04 | UserID falsch aufgebaut ([UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden)) | „Eine UserID hat 12 Zeichen, z. B. 7KQ4-M2XD-9HTA.“ |
| MSG-05 | UserID unbekannt ([UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden)) | „Zu dieser UserID gibt es kein Profil.“ |
| MSG-06 | Standort nicht verfügbar ([UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen)) | „Standort nicht verfügbar – bitte wähle eine Stadt.“ |
| MSG-07 | Keine Treffer ([UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern)) | „Keine passenden Restaurants gefunden. Vergrößere den Radius oder entferne Filter.“ |
| MSG-08 | Speichern von Favorit oder Bewertung fehlgeschlagen ([UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten), [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten)) | „Das hat nicht geklappt. Bitte versuche es noch einmal.“ |

MSG-07 ist streng genommen kein Fehler, wird aber an derselben Stelle angezeigt.

## N2.3 Validierung

- **Zweimal prüfen:** Eingaben werden schon bei der Eingabe geprüft (z. B. Schaltfläche nicht auswählbar, Zeichenzähler) und vom System vor dem Speichern **erneut** gegen [D2](D2-datentypen.md) geprüft. Die erste Prüfung dient dem Komfort, die zweite der Datenqualität.
- **Maßstab ist D2:** Es gibt keine Regeln außerhalb von D2. Ändert sich ein Wertebereich, ändert sich nur D2.
- **Keine stillen Korrekturen** außer den in D2 genannten (Leerzeichen am Rand des Anzeigenamens, Schreibweise der UserID).

## N2.4 Datenschutz

Food-Mood folgt dem Grundsatz der Datensparsamkeit (Art. 5 Abs. 1 lit. c DSGVO).

| Information | gespeichert? | Begründung |
|---|---|---|
| Anzeigename | ja | Begrüßung; frei wählbar, muss kein echter Name sein |
| UserID | nur als nicht umkehrbarer Prüfwert | ein Datenbankauszug verrät keine UserID ([NFA-12](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)) |
| Favoriten, Bewertungen | ja | Kernfunktion |
| Standort des Anwenders | **nein** | nur für die laufende Suche nötig ([NFA-10](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)) |
| Suchanfragen (Stimmung, Anlass, Filter) | **nein** | nicht nötig |
| E-Mail, Telefonnummer, Passwort | **nein** | werden nicht erhoben |

Der Browser lädt keine Inhalte von Dritten ([NFA-14](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz)). Die einzige Anfrage an ein fremdes System, die vom Browser des Anwenders ausgeht, ist das freiwillige Öffnen von openstreetmap.org ([S1.4](S1-nachbarsysteme.md#s14-nb-03--openstreetmaporg)).

## N2.5 Sprache und Darstellung

| Thema | Regel |
|---|---|
| Sprache | Deutsch, Anrede mit „du“ |
| Entfernung | nach [AF-03](F3-anwendungsfunktionen.md#af-03--entfernung-berechnen): „350 m“, „1,4 km“ |
| Datum | `TT.MM.JJJJ` |
| Sterne | ★ gefüllt / ☆ leer, immer fünf Symbole |
| Quellenangabe | In jeder Maske, die Restaurantdaten zeigt, steht „Daten © OpenStreetMap-Mitwirkende“ mit Link auf die Lizenzseite ([S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)). |
