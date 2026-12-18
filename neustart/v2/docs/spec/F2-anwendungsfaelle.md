# F2 — Anwendungsfälle

Ein Anwendungsfall beschreibt ein Ziel, das der Anwender mit Food-Mood erreicht. Berechnungen ohne Entscheidungspunkt für den Anwender stehen in [F3](F3-anwendungsfunktionen.md), die Masken in [B1](B1-dialogspezifikation.md).

## F2.1 Übersicht

![F2 Anwendungsfalldiagramm](diagrams-png/f2-anwendungsfaelle.png)

Quelle: [diagrams/f2-anwendungsfaelle.puml](diagrams/f2-anwendungsfaelle.puml)

| ID | Name | Bereich | Aktivität (F1) | Maske (B1) |
|---|---|---|---|---|
| [UC-01](#uc-01--profil-anlegen) | Profil anlegen | Profil | – | M-01, M-02 |
| [UC-02](#uc-02--profil-laden) | Profil laden | Profil | – | M-01 |
| [UC-03](#uc-03--standort-festlegen) | Standort festlegen | Suche | A3 | M-03 |
| [UC-04](#uc-04--empfehlungen-anfordern) | Empfehlungen anfordern | Suche | A2, A4 | M-03, M-04 |
| [UC-05](#uc-05--restaurantdetails-ansehen) | Restaurantdetails ansehen | Suche | A5 | M-05 |
| [UC-06](#uc-06--favorit-umschalten) | Favorit umschalten | Eigene Erfahrungen | A7, A8 | M-04, M-05 |
| [UC-07](#uc-07--restaurant-bewerten) | Restaurant bewerten | Eigene Erfahrungen | A7, A8 | M-05 |
| [UC-08](#uc-08--meine-restaurants-ansehen) | Meine Restaurants ansehen | Eigene Erfahrungen | – | M-06 |

Einziger menschlicher Akteur ist der **Anwender**. Nachbarsysteme ([S1](S1-nachbarsysteme.md)) treten als sekundäre Akteure auf.

Die **Akzeptanzkriterien** sind als *Gegeben – Wenn – Dann* formuliert und werden vor der Abgabe am laufenden System geprüft.

---

## F2.2 Profil

### UC-01 — Profil anlegen

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender legt ein Profil an und erhält eine UserID, mit der er seine Daten später wieder abrufen kann. |
| **Auslöser** | Der Anwender öffnet Food-Mood zum ersten Mal. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Auf dem Gerät ist kein Profil gemerkt. |
| **Nachbedingungen** | Ein `UserProfile` ([D1](D1-datenmodell.md#userprofile)) existiert; das Gerät merkt sich die UserID. |
| **Hauptszenario** | 1. Der Anwender gibt in M-01 einen Anzeigenamen ein und wählt „Profil anlegen“.<br>2. Das System prüft den Namen gegen [D2.2](D2-datentypen.md#d22-displayname).<br>3. Das System erzeugt eine UserID ([AF-01](F3-anwendungsfunktionen.md#af-01--userid-erzeugen)) und speichert das Profil.<br>4. Das System zeigt die UserID in M-02 mit dem Hinweis, sie zu notieren, da sie nicht wiederhergestellt werden kann.<br>5. Der Anwender bestätigt den Hinweis; das System zeigt die Suchmaske M-03.<br><br>![UC-01 Ablauf](diagrams-png/f2-uc01-profil-anlegen.png) |
| **Ausnahmen** | *Name ungültig (leer oder zu lang):* Das Feld wird markiert, Meldung MSG-03 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)); kein Profil wird angelegt.<br>*Server nicht erreichbar:* Meldung MSG-01 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)); kein Profil wird angelegt. |
| **Qualitäten** | [NFA-11](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz) keine personenbezogenen Pflichtangaben |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-01.1 | kein Profil auf dem Gerät | der Anwender „Mia“ eingibt und „Profil anlegen“ wählt | wird eine 12-stellige UserID im Format `XXXX-XXXX-XXXX` angezeigt |
| AC-01.2 | M-01 | der Anwender ein leeres Namensfeld absendet | erscheint MSG-03 am Feld und es wird kein Profil angelegt |
| AC-01.3 | Profil gerade angelegt | der Anwender die App schließt und wieder öffnet | erscheint direkt die Suchmaske mit „Hallo Mia“ |

### UC-02 — Profil laden

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender lädt ein bestehendes Profil mit seiner UserID, z. B. auf einem neuen Gerät. |
| **Auslöser** | Der Anwender möchte seine Favoriten und Bewertungen auf einem Gerät nutzen, das sein Profil noch nicht kennt. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Das Profil wurde mit UC-01 angelegt. |
| **Nachbedingungen** | Das Gerät merkt sich die UserID; Favoriten und Bewertungen des Profils sind verfügbar. |
| **Hauptszenario** | 1. Der Anwender gibt in M-01 seine UserID ein und wählt „Profil laden“.<br>2. Das System normalisiert die Eingabe ([D2.1](D2-datentypen.md#d21-userid)) und sucht das Profil.<br>3. Das System merkt sich die UserID auf dem Gerät und zeigt die Suchmaske M-03 mit Begrüßung. |
| **Alternativen** | *Gerät kennt bereits ein Profil:* Beim Öffnen der App lädt das System dieses Profil automatisch (Schritte 2–3 ohne Eingabe). |
| **Ausnahmen** | *Format ungültig:* Meldung MSG-04 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)), es wird nicht gesucht.<br>*Kein Profil gefunden:* Meldung MSG-05. |
| **Qualitäten** | [NFA-12](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz) UserID nie im Klartext gespeichert |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-02.1 | Profil mit 2 Favoriten auf Gerät A | der Anwender auf Gerät B die UserID eingibt | zeigt M-06 auf Gerät B dieselben 2 Favoriten |
| AC-02.2 | UserID `7KQ4-M2XD-9HTA` existiert | der Anwender `7kq4 m2xd 9hta` eingibt | wird das Profil geladen |
| AC-02.3 | M-01 | der Anwender eine nicht vergebene, gültig aufgebaute UserID eingibt | erscheint MSG-05 |

---

## F2.3 Suche

### UC-03 — Standort festlegen

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender legt fest, in wessen Umgebung gesucht wird: am aktuellen Gerätestandort oder in einer Stadt der Städteliste. |
| **Auslöser** | Der Anwender möchte eine Suche vorbereiten. |
| **Akteure** | Anwender; Standortdienst des Browsers ([S1.3](S1-nachbarsysteme.md#s13-nb-02--standortdienst-des-browsers)) |
| **Vorbedingungen** | Ein Profil ist geladen. |
| **Nachbedingungen** | Für die aktuelle Sitzung ist ein `GeoPoint` als Suchstandort gesetzt. Er wird nicht gespeichert. |
| **Hauptszenario** | 1. Der Anwender wählt in M-03 „Mein Standort“.<br>2. Das System fragt den Standort beim Browser an; der Browser holt ggf. die Zustimmung des Anwenders ein.<br>3. Das System übernimmt die Position und zeigt „Aktueller Standort“ als gewählt an. |
| **Alternativen** | *Der Anwender wählt eine Stadt:* Das System übernimmt den Bezugspunkt aus [D2.6](D2-datentypen.md#d26-city). |
| **Ausnahmen** | *Zustimmung verweigert, kein Signal oder keine Antwort nach 10 s:* Meldung MSG-06 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)); die Städteliste bleibt nutzbar. |
| **Qualitäten** | [NFA-10](N1-nichtfunktionale-anforderungen.md#n14-sicherheit-und-datenschutz) Standort wird nicht gespeichert |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-03.1 | Browser erlaubt den Standort | der Anwender „Mein Standort“ wählt | ist der aktuelle Standort als Suchstandort gesetzt |
| AC-03.2 | Browser verweigert den Standort | der Anwender „Mein Standort“ wählt | erscheint MSG-06 und eine Stadt kann gewählt werden |
| AC-03.3 | M-03 | der Anwender „Marburg“ wählt | wird mit dem Bezugspunkt 50.8021, 8.7667 gesucht |

### UC-04 — Empfehlungen anfordern

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender wählt Stimmung und/oder Anlass und optional Filter und erhält eine nach Passung sortierte Liste mit Begründungen. |
| **Auslöser** | Der Anwender möchte wissen, wo er essen gehen kann. |
| **Akteure** | Anwender; OpenStreetMap ([S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api)) |
| **Vorbedingungen** | Ein Profil ist geladen; ein Suchstandort ist gesetzt (UC-03). |
| **Nachbedingungen** | Eine Liste von höchstens 20 `Recommendation` ([D2.9](D2-datentypen.md#d29-recommendation)) wird angezeigt; alle angezeigten Restaurants sind gespeichert ([DR-04](D1-datenmodell.md#d13-regeln)). |
| **Hauptszenario** | 1. Der Anwender wählt in M-03 eine Stimmung und/oder einen Anlass.<br>2. Optional ändert er Radius, Küchen und „nur geöffnet“.<br>3. Der Anwender startet die Suche.<br>4. Das System prüft die Eingaben gegen [D2.10](D2-datentypen.md#d210-searchrequest).<br>5. Das System ruft die Lokale im Umkreis bei OpenStreetMap ab.<br>6. Das System filtert die Kandidaten ([AF-05](F3-anwendungsfunktionen.md#af-05--kandidaten-filtern)) und berechnet für jeden Score und Gründe ([AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen)) unter Berücksichtigung der eigenen Favoriten und Bewertungen.<br>7. Das System zeigt die 20 besten Einträge sortiert in M-04.<br><br>![UC-04 Ablauf](diagrams-png/f2-uc04-empfehlungen.png) |
| **Alternativen** | *Keine Treffer:* M-04 zeigt Meldung MSG-07 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)).<br>*Der Anwender ändert Kriterien:* Er kehrt zu M-03 zurück; seine bisherigen Eingaben sind vorausgefüllt. |
| **Ausnahmen** | *Weder Stimmung noch Anlass gewählt:* „Restaurants finden“ ist nicht auswählbar.<br>*OpenStreetMap nicht erreichbar oder antwortet nicht rechtzeitig:* Meldung MSG-02 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)), die Eingaben bleiben erhalten. |
| **Qualitäten** | [NFA-01](N1-nichtfunktionale-anforderungen.md#n11-leistung) Antwortzeit; [NFA-07](N1-nichtfunktionale-anforderungen.md#n13-zuverlässigkeit) Umgang mit Ausfall |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-04.1 | Standort Gießen, Stimmung `SCHNELL`, Radius 2 km | der Anwender sucht | zeigt jeder Eintrag der Kategorie `FAST_FOOD` oder `CAFE` den Grund „Passt zu *Schnell*“ |
| AC-04.2 | eine beliebige Suche mit Treffern | die Liste erscheint | zeigt jeder Eintrag Name, Kategorie, Entfernung und mindestens einen Grund |
| AC-04.3 | Filter „nur geöffnet“ aktiv | die Liste erscheint | hat jeder Eintrag den Öffnungsstatus `OPEN` |
| AC-04.4 | Filter Küche `PIZZA` | die Liste erscheint | gehört jeder Eintrag der Gruppe `PIZZA` an |
| AC-04.5 | OpenStreetMap ist nicht erreichbar | der Anwender sucht | erscheint MSG-02 und die Auswahl in M-03 bleibt erhalten |

### UC-05 — Restaurantdetails ansehen

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender sieht alle verfügbaren Informationen zu einem Restaurant, um sich zu entscheiden. |
| **Auslöser** | Der Anwender wählt einen Eintrag in M-04 oder M-06. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Das Restaurant ist gespeichert ([DR-04](D1-datenmodell.md#d13-regeln)). |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Der Anwender wählt ein Restaurant.<br>2. Das System zeigt M-05 mit Name, Kategorie, Küchen, Adresse, Öffnungszeiten und Öffnungsstatus ([AF-04](F3-anwendungsfunktionen.md#af-04--öffnungsstatus-bestimmen)), Entfernung ([AF-03](F3-anwendungsfunktionen.md#af-03--entfernung-berechnen)), Favoritenstatus und eigener Bewertung.<br>3. Der Anwender kehrt zur vorherigen Liste zurück; deren Inhalt und Position sind unverändert. |
| **Alternativen** | *Der Anwender wählt „In OpenStreetMap öffnen“:* Die Seite des Restaurants auf openstreetmap.org öffnet sich in einem neuen Tab ([S1.4](S1-nachbarsysteme.md#s14-nb-03--openstreetmaporg)).<br>*Kein Suchstandort gesetzt (Aufruf aus M-06):* Die Entfernung entfällt.<br>*Der Anwender markiert oder bewertet:* weiter mit UC-06 bzw. UC-07. |
| **Qualitäten** | – |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-05.1 | Restaurant ohne Öffnungszeiten in OSM | M-05 wird geöffnet | steht dort „Öffnungszeiten unbekannt“ |
| AC-05.2 | M-05 aus M-04 geöffnet | der Anwender „Zurück“ wählt | zeigt M-04 dieselbe Liste ohne neue Suche |

---

## F2.4 Eigene Erfahrungen

### UC-06 — Favorit umschalten

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender markiert ein Restaurant als Favorit oder hebt die Markierung auf. |
| **Auslöser** | Der Anwender möchte sich ein Restaurant merken oder es nicht mehr bevorzugen. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Ein Profil ist geladen; das Restaurant ist gespeichert. |
| **Nachbedingungen** | Ein `Favorite` ([D1](D1-datenmodell.md#favorite)) existiert bzw. existiert nicht mehr ([DR-01](D1-datenmodell.md#d13-regeln)). |
| **Hauptszenario** | 1. Der Anwender wählt das Herz-Symbol in M-04 oder M-05.<br>2. Das System speichert die Markierung bzw. entfernt sie.<br>3. Das Symbol zeigt den neuen Zustand (gefüllt = Favorit). |
| **Ausnahmen** | *Speichern schlägt fehl:* Das Symbol behält seinen alten Zustand, Meldung MSG-08 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)). |
| **Qualitäten** | [NFA-02](N1-nichtfunktionale-anforderungen.md#n11-leistung) Rückmeldung ≤ 1 s |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-06.1 | Restaurant ist kein Favorit | der Anwender das Herz wählt | ist das Herz gefüllt und das Restaurant erscheint in M-06 unter „Favoriten“ |
| AC-06.2 | Restaurant ist Favorit | der Anwender das Herz wählt | ist das Herz leer und das Restaurant fehlt in M-06 unter „Favoriten“ |
| AC-06.3 | Restaurant als Favorit markiert | dieselbe Suche erneut ausgeführt wird | gilt [AK-04](P1-ziele-und-rahmenbedingungen.md#p17-abnahmekriterien) und der Grund „Einer deiner Favoriten“ erscheint |

### UC-07 — Restaurant bewerten

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender hält fest, wie ihm ein Restaurant gefallen hat. |
| **Auslöser** | Der Anwender war im Restaurant. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Ein Profil ist geladen; M-05 des Restaurants ist geöffnet. |
| **Nachbedingungen** | Genau ein `Review` ([D1](D1-datenmodell.md#review)) des Anwenders für dieses Restaurant existiert ([DR-02](D1-datenmodell.md#d13-regeln)). |
| **Hauptszenario** | 1. Der Anwender wählt 1 bis 5 Sterne.<br>2. Optional schreibt er einen Kommentar ([D2.13](D2-datentypen.md#d213-reviewcomment)).<br>3. Der Anwender wählt „Bewertung speichern“.<br>4. Das System speichert die Bewertung und bestätigt „Bewertung gespeichert“. |
| **Alternativen** | *Es gibt bereits eine Bewertung:* M-05 zeigt sie vorausgefüllt; das Speichern ersetzt sie. |
| **Ausnahmen** | *Keine Sterne gewählt:* „Bewertung speichern“ ist nicht auswählbar.<br>*Kommentar zu lang:* Das Eingabefeld nimmt höchstens 280 Zeichen an und zeigt die verbleibenden Zeichen.<br>*Speichern schlägt fehl:* Meldung MSG-08 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)), die Eingaben bleiben erhalten. |
| **Qualitäten** | [NFA-02](N1-nichtfunktionale-anforderungen.md#n11-leistung) Rückmeldung ≤ 1 s |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-07.1 | keine Bewertung | der Anwender 4 Sterne wählt und speichert | zeigt M-05 4 Sterne und das Restaurant erscheint in M-06 unter „Bewertet“ |
| AC-07.2 | Bewertung mit 4 Sternen | der Anwender 2 Sterne speichert | gibt es weiterhin genau eine Bewertung, jetzt mit 2 Sternen |
| AC-07.3 | Bewertung mit 2 Sternen | dieselbe Suche erneut ausgeführt wird | steht das Restaurant am Ende der Liste mit dem Grund „Von dir mit 2 Sternen bewertet“ |

### UC-08 — Meine Restaurants ansehen

| Abschnitt | Inhalt |
|---|---|
| **Beschreibung** | Der Anwender sieht seine Favoriten und die von ihm bewerteten Restaurants unabhängig von einer Suche. |
| **Auslöser** | Der Anwender möchte ein bekanntes Restaurant wiederfinden. |
| **Akteure** | Anwender |
| **Vorbedingungen** | Ein Profil ist geladen. |
| **Nachbedingungen** | Keine Zustandsänderung. |
| **Hauptszenario** | 1. Der Anwender öffnet „Meine Restaurants“ (M-06).<br>2. Das System zeigt den Reiter „Favoriten“, neueste Markierung zuerst.<br>3. Der Anwender wechselt optional zum Reiter „Bewertet“, zuletzt geänderte Bewertung zuerst, jeweils mit Sternen.<br>4. Der Anwender wählt ein Restaurant: weiter mit UC-05. |
| **Alternativen** | *Liste leer:* Der Reiter zeigt einen Hinweis, wie man Favoriten bzw. Bewertungen anlegt. |
| **Qualitäten** | – |

**Akzeptanzkriterien**

| ID | Gegeben | Wenn | Dann |
|---|---|---|---|
| AC-08.1 | Favoriten A (gestern), B (heute) | M-06 geöffnet wird | steht B vor A |
| AC-08.2 | keine Bewertungen | der Reiter „Bewertet“ gewählt wird | erscheint der Hinweis auf leere Liste |

---

## F2.5 Außerhalb des Umfangs von F2

- **Abmelden auf einem Gerät.** Das Gerät vergisst die gemerkte UserID ([B1](B1-dialogspezifikation.md), Kopfzeile). Das ist kein eigenes Ziel des Anwenders, sondern bereitet UC-01 oder UC-02 vor; am gespeicherten Profil ändert sich nichts.
- **Score-Berechnung, Entfernung, Öffnungsstatus, Filterung.** Berechnungen ohne Entscheidungspunkt — siehe [F3](F3-anwendungsfunktionen.md).
- **Abruf der Restaurantdaten.** Aufruf eines Nachbarsystems innerhalb von UC-04 — siehe [S1](S1-nachbarsysteme.md).

## F2.6 Querverweise

| Baustein | Bezug |
|---|---|
| [F1](F1-geschaeftsprozesse.md) | Spalte „Aktivität“ in F2.1 |
| [F3](F3-anwendungsfunktionen.md) | AF-01 in UC-01; AF-02 bis AF-05 in UC-04 und UC-05 |
| [D1](D1-datenmodell.md) | Regeln DR-01 bis DR-04 in UC-04, UC-06, UC-07 |
| [B1](B1-dialogspezifikation.md) | Spalte „Maske“ in F2.1 |
| [N1](N1-nichtfunktionale-anforderungen.md) | Zeile „Qualitäten“ jedes Anwendungsfalls |
| [N2](N2-querschnittskonzepte.md) | Fehlermeldungen (N2.2) in UC-01, UC-04, UC-06, UC-07 |
