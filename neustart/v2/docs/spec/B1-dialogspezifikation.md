# B1 — Dialogspezifikation

Food-Mood hat sechs Masken. Sie sind für Smartphones entworfen (Breite ab 360 px, [NFA-04](N1-nichtfunktionale-anforderungen.md#n12-benutzbarkeit)) und werden auf dem Desktop mittig mit derselben Breite dargestellt.

Die Abbildungen sind **Wireframes**: Sie legen Inhalt, Anordnung und Verhalten fest, nicht Farben und Schriften. Quelle jeder Abbildung ist eine HTML-Datei unter [mockups/](mockups/).

## B1.1 Navigation

![B1 Navigation](diagrams-png/b1-navigation.png)

Quelle: [diagrams/b1-navigation.puml](diagrams/b1-navigation.puml)

**Kopfzeile (ab M-03):** Begrüßung „Hallo *Anzeigename*“ und die Einträge *Suche* (→ M-03), *Meine Restaurants* (→ M-06), *Abmelden*. „Abmelden“ zeigt zuerst die UserID mit der Frage „Hast du deine UserID notiert?“ und kehrt nach Bestätigung zu M-01 zurück ([N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login)).

**Fußzeile** jeder Maske mit Restaurantdaten: „Daten © OpenStreetMap-Mitwirkende“ ([N2.5](N2-querschnittskonzepte.md#n25-sprache-und-darstellung)).

**Gemeinsame Regeln:** Meldungen nach [N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen) erscheinen über dem betroffenen Bereich. Während eine Anfrage läuft, zeigt die auslösende Schaltfläche „…“ und ist nicht erneut auswählbar.

---

## B1.2 Masken

### M-01 — Start

<img src="mockups-png/m01-start.png" width="300" alt="M-01 Start">

| Element | Verhalten | Bezug |
|---|---|---|
| Anzeigename | Texteingabe, max. 40 Zeichen | [D2.2](D2-datentypen.md#d22-displayname) |
| „Profil anlegen“ | legt Profil an → M-02; bei ungültigem Namen MSG-03 | [UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen) |
| UserID | Texteingabe; Groß-/Kleinschreibung, Leerzeichen und Bindestriche egal | [D2.1](D2-datentypen.md#d21-userid) |
| „Profil laden“ | lädt Profil → M-03; sonst MSG-04 oder MSG-05 | [UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden) |

### M-02 — UserID-Hinweis

<img src="mockups-png/m02-userid.png" width="300" alt="M-02 UserID-Hinweis">

| Element | Verhalten | Bezug |
|---|---|---|
| UserID | groß, in Vierergruppen | [D2.1](D2-datentypen.md#d21-userid) |
| „In Zwischenablage kopieren“ | kopiert die UserID, kurze Bestätigung „Kopiert“ | – |
| Hinweis | Text wie abgebildet (wie Passwort behandeln, nicht wiederherstellbar) | [N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login) |
| „Ich habe sie notiert“ | → M-03 | [UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen) |

### M-03 — Suche

<img src="mockups-png/m03-suche.png" width="300" alt="M-03 Suche">

| Element | Verhalten | Bezug |
|---|---|---|
| „Mein Standort“ | fragt den Standort an; bei Erfolg hervorgehoben, sonst MSG-06 | [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) |
| Stadt wählen | Auswahlliste der fünf Städte; Auswahl hebt „Mein Standort“ auf und umgekehrt | [D2.6](D2-datentypen.md#d26-city) |
| Stimmung | Einfachauswahl; erneutes Antippen hebt die Auswahl auf | [D2.4](D2-datentypen.md#d24-mood) |
| Anlass | Einfachauswahl; erneutes Antippen hebt die Auswahl auf | [D2.5](D2-datentypen.md#d25-occasion) |
| Umkreis | Auswahlliste 500 m / 1 km / 2 km / 5 km, Vorgabe 2 km | [D2.11](D2-datentypen.md#d211-searchradius) |
| Küche | Mehrfachauswahl der Küchengruppen; keine Auswahl = „alle“ | [D2.8](D2-datentypen.md#d28-cuisinegroup) |
| „Nur jetzt geöffnet“ | Schalter, Vorgabe aus | [AF-05](F3-anwendungsfunktionen.md#af-05--kandidaten-filtern) |
| „Restaurants finden“ | erst auswählbar, wenn Standort **und** (Stimmung **oder** Anlass) gesetzt sind; → M-04 oder MSG-02 | [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern) |

Beim Zurückkehren aus M-04 sind alle Eingaben vorausgefüllt.

### M-04 — Empfehlungsliste

<img src="mockups-png/m04-ergebnisse.png" width="300" alt="M-04 Empfehlungsliste">

| Element | Verhalten | Bezug |
|---|---|---|
| Zusammenfassung | gewählte Stimmung, Anlass, Ort, Umkreis; „Ändern“ → M-03 | [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern) |
| Eintrag | Name, Kategorie, Küchengruppen, Entfernung, Öffnungsstatus (geöffnet / geschlossen / unbekannt), Gründe; Antippen → M-05 | [D2.9](D2-datentypen.md#d29-recommendation), [D2.15](D2-datentypen.md#d215-recommendationreason), [D2.16](D2-datentypen.md#d216-openingstate) |
| Herz | gefüllt = Favorit; Antippen schaltet um, ohne M-05 zu öffnen | [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten) |
| Leere Liste | MSG-07 mit Schaltfläche „Suche ändern“ → M-03 | [N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen) |

Höchstens 20 Einträge, sortiert nach [AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen). Der Score selbst wird nicht angezeigt; die Gründe erklären die Reihenfolge.

### M-05 — Restaurantdetails

<img src="mockups-png/m05-details.png" width="300" alt="M-05 Restaurantdetails">

| Element | Verhalten | Bezug |
|---|---|---|
| „‹ Zurück“ | zur aufrufenden Liste (M-04 oder M-06), ohne neue Suche | [UC-05](F2-anwendungsfaelle.md#uc-05--restaurantdetails-ansehen) |
| Herz | wie in M-04 | [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten) |
| Kopfdaten | Kategorie, Küchengruppen, Entfernung (entfällt ohne Suchstandort) | [AF-03](F3-anwendungsfunktionen.md#af-03--entfernung-berechnen) |
| Adresse | entfällt, wenn nicht vorhanden | [D1](D1-datenmodell.md#restaurant) |
| Öffnungszeiten | Status und Originalangabe aus OSM; ohne Angabe „Öffnungszeiten unbekannt“ | [AF-04](F3-anwendungsfunktionen.md#af-04--öffnungsstatus-bestimmen) |
| „In OpenStreetMap öffnen“ | öffnet openstreetmap.org in neuem Tab | [S1.4](S1-nachbarsysteme.md#s14-nb-03--openstreetmaporg) |
| Sterne | fünf Symbole, Antippen setzt 1–5; vorhandene Bewertung vorausgefüllt | [D2.12](D2-datentypen.md#d212-stars) |
| Kommentar | mehrzeilig, max. 280 Zeichen, Zähler „n Zeichen übrig“ | [D2.13](D2-datentypen.md#d213-reviewcomment) |
| „Bewertung speichern“ | erst auswählbar, wenn Sterne gesetzt sind; Bestätigung „Bewertung gespeichert“ oder MSG-08 | [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten) |

### M-06 — Meine Restaurants

<img src="mockups-png/m06-meine.png" width="300" alt="M-06 Meine Restaurants">

| Element | Verhalten | Bezug |
|---|---|---|
| Reiter „Favoriten (n)“ | neueste Markierung zuerst; Herz zum Entfernen | [UC-08](F2-anwendungsfaelle.md#uc-08--meine-restaurants-ansehen), [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten) |
| Reiter „Bewertet (n)“ | zuletzt geänderte Bewertung zuerst, mit Sternen | [UC-08](F2-anwendungsfaelle.md#uc-08--meine-restaurants-ansehen) |
| Eintrag | Name, Kategorie, Küchengruppen, Ort; Antippen → M-05 | [UC-05](F2-anwendungsfaelle.md#uc-05--restaurantdetails-ansehen) |
| Leerer Zustand | erklärt, wie man Favoriten bzw. Bewertungen anlegt (unten in der Abbildung) | – |
