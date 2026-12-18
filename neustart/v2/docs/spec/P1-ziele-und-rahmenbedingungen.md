# P1 — Ziele und Rahmenbedingungen

## P1.1 Ausgangslage

Wer spontan essen gehen möchte, steht oft vor derselben Frage: *Wohin, damit es zur Situation passt?* Ein schnelles Mittagessen zwischen zwei Vorlesungen verlangt etwas anderes als ein Abend zu zweit. Gängige Kartendienste listen zwar viele Lokale in der Nähe, sortieren aber nach Entfernung oder fremden Bewertungen. Die eigene Stimmung, der Anlass und die eigenen Erfahrungen („da war ich schon, war gut“) spielen keine Rolle.

## P1.2 Produktidee

**Food-Mood** ist eine Web-App, die Restaurants in der Nähe danach sortiert, wie gut sie zur gewählten **Stimmung** und zum **Anlass** passen. Eigene **Favoriten** und **Bewertungen** fließen in die Sortierung ein. Die App kommt ohne Registrierung aus: Statt eines Kontos erhält der Anwender eine **UserID**, mit der er seine Daten auf jedem Gerät wieder abrufen kann.

## P1.3 Ziele

| ID | Ziel | Messbar durch |
|---|---|---|
| Z-01 | Der Anwender erhält in wenigen Schritten eine Liste von Restaurants, die zu Stimmung und Anlass passt. | [AK-01](#p17-abnahmekriterien), [AK-02](#p17-abnahmekriterien) |
| Z-02 | Jede Empfehlung ist nachvollziehbar: Die App nennt, *warum* ein Restaurant vorgeschlagen wird. | [AK-03](#p17-abnahmekriterien) |
| Z-03 | Eigene Erfahrungen (Favoriten, Bewertungen) verändern spätere Empfehlungen. | [AK-04](#p17-abnahmekriterien) |
| Z-04 | Die Nutzung ist ohne Registrierung und ohne Angabe persönlicher Daten möglich. | [AK-05](#p17-abnahmekriterien) |

## P1.4 Stakeholder

| Stakeholder | Interesse |
|---|---|
| **Anwender** (Studierende, Berufstätige in Mittelhessen) | schnell ein passendes Lokal finden; eigene Lieblingsorte wiederfinden |
| **Projektteam** (4 Studierende) | ein überschaubares, vollständig verstandenes System bis zur Abgabe liefern |
| **Betreuer** (Prof. Dr. Lucke) | nachvollziehbare Verzahnung von Spezifikation, Architektur und Code |
| **OpenStreetMap-Community** (Datenlieferant) | faire Nutzung der öffentlichen Dienste, Namensnennung gemäß Lizenz ([S1](S1-nachbarsysteme.md)) |

## P1.5 Umfang

### Im Umfang

| Bereich | Anwendungsfälle |
|---|---|
| Profil ohne Login | [UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen) Profil anlegen, [UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden) Profil laden |
| Restaurantsuche | [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) Standort festlegen, [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern) Empfehlungen anfordern, [UC-05](F2-anwendungsfaelle.md#uc-05--restaurantdetails-ansehen) Restaurantdetails ansehen |
| Eigene Erfahrungen | [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten) Favorit umschalten, [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten) Restaurant bewerten, [UC-08](F2-anwendungsfaelle.md#uc-08--meine-restaurants-ansehen) Meine Restaurants ansehen |

### Nicht im Umfang

| Ausgeschlossen | Begründung |
|---|---|
| Benutzerkonto mit E-Mail und Passwort | widerspricht Z-04; Ersatz ist die UserID |
| Wiederherstellung einer verlorenen UserID | ohne Kontaktdaten technisch nicht möglich; der Anwender wird beim Anlegen darauf hingewiesen ([UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen)) |
| Freie Adresssuche | würde einen zusätzlichen Geocoding-Dienst erfordern; stattdessen feste Städteliste ([D2.6](D2-datentypen.md#d26-city)) |
| Bewertungen anderer Anwender anzeigen | Food-Mood ist eine persönliche App; Bewertungen sind privat |
| Reservierung, Bestellung, Lieferung | anderes Produkt |
| Pflege eigener Restaurantdaten | Restaurantdaten stammen ausschließlich aus OpenStreetMap |
| Löschen des Profils durch den Anwender | gespeichert wird nur ein frei gewählter Anzeigename ([N2.4](N2-querschnittskonzepte.md#n24-datenschutz)); für das MVP zurückgestellt |
| Native App für iOS/Android | Web-App im mobilen Browser genügt |

## P1.6 Rahmenbedingungen

| ID | Rahmenbedingung |
|---|---|
| RB-01 | Studienprojekt im Modul WK_1106 an der THM; Team aus 4 Personen; Abgabe am **Fr, 12. März 2027**. |
| RB-02 | Kein Budget. Es dürfen nur kostenlose Dienste und Tarife genutzt werden. |
| RB-03 | Die Anwendung ist eine Web-App für aktuelle Browser auf Smartphone und Desktop. |
| RB-04 | Restaurantdaten stammen aus OpenStreetMap. Die Nutzungsbedingungen des öffentlichen Overpass-Dienstes und die Lizenz ODbL (Namensnennung) sind einzuhalten. |
| RB-05 | Im Repository dürfen keine Zugangsdaten, Schlüssel oder Passwörter liegen. |
| RB-06 | Die Domain `foodmood-thm.de` steht für den Produktivbetrieb zur Verfügung. |

## P1.7 Abnahmekriterien

Die folgenden Kriterien prüfen die Ziele aus P1.3. Sie werden vor der Abgabe am laufenden System durchgespielt; die detaillierten Kriterien je Anwendungsfall stehen in [F2](F2-anwendungsfaelle.md).

| ID | Kriterium |
|---|---|
| AK-01 | Ein neuer Anwender gelangt vom Öffnen der App bis zur Empfehlungsliste in höchstens **6 Interaktionen** (Name eingeben, Profil anlegen, Standort wählen, Stimmung wählen, suchen; UserID-Hinweis bestätigen). |
| AK-02 | Für den Standort *Gießen* mit Radius 2 km liefert die Suche mindestens **5 Empfehlungen**. |
| AK-03 | Jede Empfehlung zeigt mindestens einen Grund ([D2.9](D2-datentypen.md#d29-recommendation)). |
| AK-04 | Wird ein Restaurant als Favorit markiert, ist sein Score bei identischer Suche danach um **10 Punkte höher** und es steht nicht weiter unten als vorher; ausgenommen ist die Stimmung *Etwas Neues*, die gerade unbekannte Restaurants bevorzugt ([AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen)). |
| AK-05 | Das Anlegen eines Profils verlangt außer einem Anzeigenamen keine weiteren Angaben. |
| AK-06 | Eine UserID, die auf Gerät A angelegt wurde, lädt auf Gerät B dieselben Favoriten und Bewertungen. |

## P1.8 Annahmen

- Der Anwender notiert sich seine UserID (der Hinweis in [UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen) fordert dazu auf).
- Für die Städte der Städteliste enthält OpenStreetMap ausreichend Restaurants mit Kategorie und Küche.
- Der öffentliche Overpass-Dienst ist im Normalbetrieb erreichbar; Ausfälle werden behandelt ([UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern), [N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)).
