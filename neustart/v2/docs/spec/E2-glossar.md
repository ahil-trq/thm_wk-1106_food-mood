# E2 — Glossar

Alphabetisch sortiert. Datentypen sind in `Code-Schrift` gesetzt und in [D2](D2-datentypen.md) definiert; hier steht nur ihre Bedeutung.

| Begriff | Bedeutung | Siehe |
|---|---|---|
| **Abmelden** | Das Gerät vergisst die gemerkte UserID. Das Profil bleibt bestehen. | [N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login) |
| **Anlass** (`Occasion`) | Die Situation, für die ein Restaurant gesucht wird, z. B. Date oder Mittagspause. | [D2.5](D2-datentypen.md#d25-occasion) |
| **Anwender** | Die Person, die Food-Mood im Browser nutzt. Einziger menschlicher Akteur. | [F2](F2-anwendungsfaelle.md) |
| **Anzeigename** (`DisplayName`) | Frei gewählter Name für die Begrüßung; muss kein echter Name sein. | [D2.2](D2-datentypen.md#d22-displayname) |
| **Bewertung** (`Review`) | Eigene Einschätzung eines Restaurants mit 1–5 Sternen und optionalem Kommentar. Bedeutet zugleich, dass der Anwender dort war. Nur für ihn selbst sichtbar. | [D1](D1-datenmodell.md#review) |
| **Empfehlung** (`Recommendation`) | Ein Eintrag der Ergebnisliste: Restaurant mit Score, Entfernung und Gründen. | [D2.9](D2-datentypen.md#d29-recommendation) |
| **Favorit** (`Favorite`) | Vom Anwender gemerktes Restaurant; hebt es in späteren Empfehlungen an. | [D1](D1-datenmodell.md#favorite) |
| **Grund** (`RecommendationReason`) | Kurze Erklärung, warum ein Restaurant empfohlen wird, z. B. „Passt zu Gemütlich“. | [D2.15](D2-datentypen.md#d215-recommendationreason) |
| **Kategorie** (`PlaceCategory`) | Art des Lokals: Restaurant, Café, Imbiss oder Kneipe. | [D2.7](D2-datentypen.md#d27-placecategory) |
| **Küchengruppe** (`CuisineGroup`) | Zusammenfassung der OSM-Küchenangaben, z. B. Asiatisch. | [D2.8](D2-datentypen.md#d28-cuisinegroup) |
| **Maske** | Ein Bildschirm der App (M-01 bis M-06). | [B1](B1-dialogspezifikation.md) |
| **ODbL** | Open Database License; Lizenz der OpenStreetMap-Daten. Verlangt Namensnennung. | [S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api) |
| **Öffnungsstatus** (`OpeningState`) | Ob ein Restaurant jetzt geöffnet, geschlossen oder unbekannt ist. | [D2.16](D2-datentypen.md#d216-openingstate) |
| **OpenStreetMap (OSM)** | Freie, von Freiwilligen gepflegte Weltkarte; einzige Quelle der Restaurantdaten. | [S1](S1-nachbarsysteme.md) |
| **OSM-Schlüssel** (`osmKey`) | Eindeutige Kennung eines Lokals aus OSM-Objekttyp und -ID, z. B. `node/2481375029`. | [D1](D1-datenmodell.md#restaurant) |
| **Overpass API** | Öffentlicher Lesedienst für OpenStreetMap-Daten. | [S1.2](S1-nachbarsysteme.md#s12-nb-01--openstreetmap-overpass-api) |
| **Profil** (`UserProfile`) | Die gespeicherten Daten eines Anwenders: Anzeigename, Favoriten, Bewertungen. | [D1](D1-datenmodell.md#userprofile) |
| **Regeltabelle** (`MatchRule`) | Festlegung, welche Kategorien und Küchengruppen zu einer Stimmung bzw. einem Anlass passen. | [D2.14](D2-datentypen.md#d214-matchrule) |
| **Score** | Zahl von 0 bis 100, die angibt, wie gut ein Restaurant zur Suche passt. | [AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen) |
| **Stimmung** (`Mood`) | Gefühlslage des Anwenders, z. B. gemütlich oder schnell. | [D2.4](D2-datentypen.md#d24-mood) |
| **Suchstandort** | Punkt, um den gesucht wird: Gerätestandort oder Stadtmitte einer Stadt der Städteliste. Wird nicht gespeichert. | [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) |
| **Umkreis** (`SearchRadius`) | Maximale Luftlinie zwischen Suchstandort und Restaurant. | [D2.11](D2-datentypen.md#d211-searchradius) |
| **UserID** (`UserId`) | 12-stelliger Code, der ein Konto ersetzt. Wer ihn kennt, hat Zugriff auf das Profil. | [D2.1](D2-datentypen.md#d21-userid), [N2.1](N2-querschnittskonzepte.md#n21-identität-ohne-login) |
| **Wireframe** | Schematischer Entwurf einer Maske ohne endgültige Gestaltung. | [B1](B1-dialogspezifikation.md) |
