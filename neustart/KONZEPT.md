# Food-Mood – Neustart: Gesamtkonzept

> Arbeitsdokument für das Team (Danish, Mustafa, Abrar, Ali). Gehört **nicht** in das neue, bewertete Repository.
> Stand: 18.12.2026

Leitlinie aus dem Feedback des Profs: **„Lieber weniger, aber richtig.“** Jede Aussage in Spec und Architektur muss im Code oder im Setup nachweisbar sein. Was wir nicht bauen, schreiben wir nicht hin.

---

## 1. Feedback → Maßnahme

| Kapitel (Punkte alt) | Kritik des Profs | Was wir anders machen |
|---|---|---|
| A01 (3/5) | Redundanz, Qualitätsziele werden nicht wieder aufgegriffen, Systemüberblick gehört nicht hinein | Nur Aufgabenstellung (kurz, Verweis auf P1), **3 Qualitätsziele** und Stakeholder. Jedes Qualitätsziel wird in A04, A08 oder A09 namentlich aufgegriffen (Rückverweis). |
| A02 (2/5) | Nicht nach arc42 gegliedert, fachliche statt technischer Randbedingungen, keine echten Konventionen, Deployment falsch | Gliederung nach arc42: **technische RB, organisatorische RB, Konventionen**. Konventionen = echte Regeln (ESLint/Prettier-Konfiguration, Benennung, Conventional Commits, Sprache). |
| A03 (3/5) | Technischer Kontext als Whitebox, externe Partner fehlen, 3.4/3.5 gehören nicht ins Template | Fachlicher Kontext + **technischer Kontext als Blackbox** (System = ein Kasten). **Alle** externen Partner: Browser-Geolocation, Overpass, OSM-Kartenlink. Keine Google Fonts (Schriften selbst gehostet bzw. Systemschrift), damit nichts „vergessen“ werden kann. Nur die Abschnitte 3.1 und 3.2. |
| A04 (2/5) | Wirkt generiert, redundant, Widerspruch Docker / kein Docker | **Eine Tabelle**: Qualitätsziel → Lösungsansatz → Verweis (ADR/A08). Maximal 1 Seite. Docker durchgängig. |
| A05 (10/15) | Legende fehlt, Nachbarsysteme fehlen, Code-Zuordnung unklar, OSM/Geoapify vermischt, 5.6 zu konkret | Jedes Diagramm mit **Legende**. Jeder Baustein hat eine Spalte **„Ort im Code“** (genau ein Ordner). Nur **eine** Restaurantquelle (OSM/Overpass) → nichts zu vermischen. Ebene 1 + Ebene 2, keine Ebene 3. |
| A06 (?) | Szenarien zu ähnlich, DB-Sicht zu abstrakt, Diagrammstile uneinheitlich | **3 wirklich unterschiedliche Szenarien** (s. Abschnitt 5). Einheitlicher PlantUML-Stil (eine gemeinsame `style.puml`). Konkrete Tabellen/SQL-Operationen im Diagramm. |
| A07 (2/10) | Keine Hosting-Aussage, Diagramm ist ein Ablauf, Verbindungen falsch, Dev + Prod fehlen | **Echtes Verteilungsdiagramm** (Knoten, Container, Artefakte). Zwei Umgebungen: **Dev** (Docker Compose lokal) und **Prod** (s. Entscheidung 3.3). Verbindungen werden vor dem Zeichnen im Code geprüft. |
| A08 (3/15) | Keine Querschnittskonzepte, müssen Anleitungen sein | A08 als **„So machen wir das“-Anleitungen** mit Code-Beispiel aus unserem Repo: Fehlerbehandlung, Validierung, Datenbankzugriff, UserID/Identität, Aufruf externer Dienste (Timeout/Cache), Logging, Konfiguration, Tests. Kein Reverse Proxy, den es nicht gibt. |
| A09 (4/10) | Keine echten Abwägungen, schwache Reflexion, UserID nicht als Risiko | **6 ADRs**, jede mit ≥ 2 echten Alternativen, **negativen Konsequenzen** und Reflexion „Was würden wir heute anders machen?“. UserID-ADR benennt explizit das Risiko. |
| README/A12 (5/10) | Glossar unsortiert, Redundanz statt Verweise | Glossar **alphabetisch**. Jede Information steht **genau einmal**, sonst Verweis. |
| Allgemein | KI bläht auf, Keys im Repo, Setup zu kompliziert | Kurze Dokumente, keine Füll-Tabellen. **Keine Keys nötig** (OSM ist schlüsselfrei). `.env` nur lokal, `.env.example` ohne echte Werte. Ein Befehl zum Starten: `docker compose up`. |

Die Spezifikation wurde zwar bestanden, wird aber auch neu geschrieben, weil Architektur und Code exakt darauf aufbauen müssen (gleiche UC-Nummern, gleiche Datentypnamen).

---

## 2. Produkt-Umfang (MVP)

Konzept bleibt: **Restaurant passend zu Stimmung und Anlass finden, ohne Login.**

### 2.1 Anwendungsfälle (8 statt 15)

| UC | Name | Kurz |
|---|---|---|
| UC-01 | Profil anlegen | Name eingeben → System erzeugt 12-stellige UserID und zeigt sie zum Notieren an |
| UC-02 | Profil laden | UserID eingeben → Profil inkl. Favoriten/Bewertungen wird geladen |
| UC-03 | Standort festlegen | Browser-Standort **oder** Auswahl aus fester Städteliste (Gießen, Friedberg, Wetzlar, Frankfurt, Marburg) |
| UC-04 | Empfehlungen anfordern | Stimmung und/oder Anlass + Filter (Radius, Küche, nur geöffnet) → sortierte Liste mit Begründung |
| UC-05 | Restaurantdetails ansehen | Adresse, Küche, Öffnungszeiten, Entfernung, eigene Bewertung, Link „In OpenStreetMap öffnen“ |
| UC-06 | Favorit setzen/entfernen | Umschalten per Herz-Symbol |
| UC-07 | Restaurant bewerten | 1–5 Sterne + optionaler Kommentar; eine Bewertung pro Restaurant, änderbar |
| UC-08 | Meine Restaurants ansehen | Zwei Reiter: Favoriten, Bewertete |

### 2.2 Bewusste Vereinfachungen gegenüber Version 1

| Version 1 | Neu | Grund |
|---|---|---|
| Geoapify + Overpass-Fallback + Nominatim + Wikimedia | **Nur Overpass (OSM)** | Prof: „Eine API anbauen“. Kein Key, keine vermischten Quellen. |
| Manuelle Adresseingabe über Nominatim | Feste Städteliste | Spart eine zweite externe API. |
| „Besuch markieren“ + „Bewerten“ getrennt | **Bewertung = war dort** | Prof: Favorit/Bewertung waren „eigentlich gleich“. Ein Ablauf weniger, Regel „Bewertung erst nach Besuch“ entfällt. |
| Score = 100 − Position (Stimmung ohne Wirkung) | **Regelbasierter Score** (s. 2.3) | Kernversprechen der App muss im Code existieren. |
| Restaurantbilder | entfallen | Kein Mehrwert für die Bewertung, zusätzliche externe Quelle. |
| Lokale Kopie in localStorage + Server | **Server ist die einzige Wahrheit**, localStorage hält nur die UserID | Keine zwei Datenstände. |

### 2.3 Empfehlungslogik (einfach, testbar, erklärbar)

Score pro Restaurant, 0–100:

```
score = 40 · Stimmungs-Treffer   (Kategorie/Küche passt zur Stimmung laut Tabelle MOOD_RULES)
      + 25 · Anlass-Treffer      (laut Tabelle OCCASION_RULES)
      + 20 · Nähe                (1 − Entfernung / Radius)
      + 10 · Favorit             (Restaurant ist Favorit des Nutzers)
      +  5 · eigene Bewertung    ((Sterne − 1) / 4; bei schlechter Bewertung ≤ 2 Sterne: Restaurant ans Ende)
```

Beispiel `MOOD_RULES`: SCHNELL → `fast_food`, `cafe`, Küche `burger|pizza|kebab`; ROMANTISCH → `restaurant` mit Küche `italian|french|mediterranean`; GEMUETLICH → `cafe`, `pub`, Küche `german|regional` …
Jede Empfehlung liefert ihre **Gründe** mit („passt zu Stimmung *gemütlich*“, „800 m entfernt“, „dein Favorit“). Die Tabellen stehen als Datentyp in D2 und 1:1 als Konstante im Code.

---

## 3. Technik-Entscheidungen

### 3.1 Stack (bewusst nicht geändert, Team kennt ihn)

| Schicht | Wahl |
|---|---|
| Frontend | React + Vite (JavaScript), React Router, kein UI-Framework |
| Backend | Node.js 22 + Express 5 (JavaScript, ES-Module) |
| Datenbank | PostgreSQL 16, Zugriff mit `pg`, SQL-Migrationen als Dateien |
| Restaurantdaten | OpenStreetMap über **Overpass API**, Aufruf **nur im Backend**, Ergebnisse 24 h in PostgreSQL gecacht |
| Tests | Vitest (Score-Logik, Validierung) + Supertest (API-Endpunkte) |
| Qualität | ESLint + Prettier (Konfiguration im Repo = die „Konventionen“ in A02) |
| Setup | **Docker Compose**: `db`, `backend`, `frontend` – ein Befehl |

### 3.2 Warum Overpass diesmal funktioniert

Die Probleme in Version 1 waren Timeouts/429 des öffentlichen Servers. Gegenmaßnahmen (werden A08-Konzept „Externe Dienste aufrufen“):
1. Schlanke Abfrage: nur `amenity=restaurant|cafe|fast_food|pub`, Radius ≤ 5 km, `[out:json][timeout:15]`, `out center 100;`.
2. **Cache-Tabelle** `place_cache` (Gebiet auf ~1 km gerundet + Radius → JSON, 24 h gültig). Nach der ersten Suche kommt alles aus der DB.
3. Timeout 15 s, ein Wiederholungsversuch, danach verständliche Fehlermeldung; ist ein abgelaufener Cache-Eintrag vorhanden, wird dieser mit Hinweis geliefert.
4. Eigener `User-Agent` (Nutzungsbedingungen von OSM).
5. Für die Präsentation: Demo-Städte vorab einmal suchen → Cache ist gefüllt.

### 3.3 Deployment (entschieden: Render)

| Umgebung | Aufbau |
|---|---|
| **Dev** | `docker compose up` auf jedem Laptop: Container `db` (PostgreSQL), `backend`, `frontend`. Ohne Konto, ohne Key. |
| **Prod** | **Render Static Site** (Frontend-Build) + **Render Web Service** (Backend als Docker-Image aus demselben Dockerfile) + **Neon** (PostgreSQL, Free Tier – die kostenlose Render-Datenbank läuft nach 30 Tagen ab und wäre vor der Abgabe weg). Die Domain `foodmood-thm.de` bleibt bei All-Inkl, dort wird nur ein **CNAME** auf die Render Static Site gesetzt. |

Bekannter Nachteil (kommt in die ADR): Der kostenlose Render Web Service schläft nach 15 Minuten ohne Anfrage ein, die erste Anfrage dauert dann bis zu ca. 1 Minute. Vor der Präsentation einmal aufrufen.

### 3.4 Code-Struktur = Bausteinsicht (A05)

Jeder Baustein in A05 ist **genau ein Ordner**. Das ist die Antwort auf „Zeigen Sie mir UC-X im Code“.

```
food-mood/
├── docker-compose.yml
├── INSTALL.md
├── docs/
│   ├── spec/            P1 … E2 (Siedersleben)  + diagrams/ (.puml) + diagrams-png/
│   └── arch/            A01 … A09, A12 (arc42)  + diagrams/ (.puml) + diagrams-png/
├── backend/
│   ├── migrations/      001_schema.sql
│   └── src/
│       ├── app.js               Express-Zusammenbau
│       ├── server.js            Start
│       ├── shared/              db.js, errors.js, validate.js, config.js      (Querschnitt)
│       ├── profile/             routes.js, service.js, repository.js          UC-01, UC-02
│       ├── places/              overpassClient.js, placeCache.js, mapper.js   Adapter OSM
│       ├── recommendation/      routes.js, service.js, scoring.js, rules.js   UC-03, UC-04, UC-05
│       ├── favorites/           routes.js, repository.js                      UC-06
│       └── reviews/             routes.js, repository.js                      UC-07
│       (UC-08 nutzt favorites + reviews)
│   └── test/            scoring.test.js, profile.api.test.js, …
└── frontend/
    └── src/
        ├── api/                 apiClient.js
        ├── profile/             ProfilePage.jsx, useProfile.js
        ├── search/              SearchPage.jsx, ResultsPage.jsx, LocationPicker.jsx
        ├── restaurant/          RestaurantDetailPage.jsx, ReviewForm.jsx, FavoriteButton.jsx
        ├── my-places/           MyPlacesPage.jsx
        └── shared/              Layout.jsx, ErrorMessage.jsx
```

### 3.5 Datenmodell (D1 → Migration → Code, gleiche Namen)

| Entität (D1) | Tabelle | Kernfelder |
|---|---|---|
| UserProfile | `user_profile` | `user_id_hash` (PK, SHA-256), `display_name`, `created_at` |
| Restaurant | `restaurant` | `osm_key` (PK, z. B. `node/123`), `name`, `category`, `cuisines[]`, `lat`, `lon`, `opening_hours`, `address` |
| Favorite | `favorite` | `user_id_hash`, `osm_key`, `created_at` – PK aus beiden |
| Review | `review` | `user_id_hash`, `osm_key`, `stars` 1–5, `comment` ≤ 280, `updated_at` – PK aus beiden |
| PlaceCacheEntry | `place_cache` | `area_key`, `fetched_at`, `payload` (JSONB) |

Datentypen (D2) mit genau diesen Namen auch im Code: `Mood`, `Occasion`, `SearchRequest`, `Recommendation`, `RestaurantSummary`, `Stars`, `UserId`.

### 3.6 API (wenige, klare Endpunkte)

| Methode + Pfad | UC |
|---|---|
| `POST /api/profiles` | UC-01 |
| `GET /api/profiles/me` (Header `X-User-Id`) | UC-02 |
| `POST /api/recommendations` | UC-03/04 |
| `GET /api/restaurants/:osmKey` | UC-05 |
| `PUT` / `DELETE /api/favorites/:osmKey` | UC-06 |
| `PUT /api/reviews/:osmKey` | UC-07 |
| `GET /api/favorites`, `GET /api/reviews` | UC-08 |
| `GET /api/health` | Betrieb |

Die UserID wird im Header `X-User-Id` gesendet (nicht in URL/Body), das Backend hasht sie bei jedem Request. → A08 „Identität ohne Login“.

---

## 4. Dokumentation – Zielumfang

Richtwert: **Spec ca. 25–35 Seiten, Architektur ca. 20–25 Seiten.** Weniger als Herold, dafür alles belegbar.

**Spezifikation `docs/spec/`** (Siedersleben)
README (E1 Leseanleitung + Index + KI-Werkzeuge) · P1 · P2 · F1 · F2 · F3 · D1 · D2 · B1 · B2/B3 *nicht anwendbar mit Begründung* · S1 · S2 *nicht anwendbar* · S3 · N1 · N2 · E2 · Quellenverzeichnis

**Architektur `docs/arch/`** (arc42)
README (Index + KI-Werkzeuge) · A01 · A02 · A03 · A04 · A05 · A06 · A07 · A08 · A09 · A12 (A10/A11 entfallen laut Kurs)

**Diagramme:** PlantUML-Quelle + PNG, gemeinsamer Stil, jede Grafik mit Legende, vor dem Commit angeschaut (keine überlappenden Kanten).

### Geplante ADRs (A09)

| ADR | Entscheidung | Echte Alternativen | Ehrlicher Nachteil |
|---|---|---|---|
| 01 | UserID statt Login | E-Mail+Passwort, OAuth (Google), gar keine Persistenz | **Risiko:** Wer die ID kennt, hat Zugriff; ID verloren = Daten verloren; keine Wiederherstellung |
| 02 | OSM/Overpass als einzige Restaurantquelle | Google Places, Geoapify, eigene Datenpflege | Lückenhafte Daten, keine Fremdbewertungen, öffentlicher Server unzuverlässig |
| 03 | Overpass-Aufruf im Backend mit DB-Cache | Aufruf direkt aus dem Browser, kein Cache | Mehr Code im Backend, Daten bis 24 h veraltet |
| 04 | Regelbasierter Score | Sortierung nur nach Entfernung, ML-Modell | Regeln sind subjektiv und müssen von Hand gepflegt werden |
| 05 | Modularer Monolith (Express) + PostgreSQL | Microservices; SQLite | PostgreSQL braucht einen eigenen Container (SQLite wäre einfacher) |
| 06 | Docker Compose für Dev (und Prod) | Lokale Installation, PaaS | Docker muss auf jedem Rechner laufen (Windows: WSL2) |

---

## 5. Laufzeitszenarien (A06) – bewusst verschieden

1. **Empfehlung anfordern (UC-04), Cache leer:** Browser → Backend → Overpass → `restaurant`/`place_cache` schreiben → Score → Antwort. Zeigt den externen Aufruf und die Score-Berechnung.
2. **Overpass nicht erreichbar:** Timeout → Retry → abgelaufener Cache wird geliefert **oder** Fehler `PLACES_UNAVAILABLE` → Fehlermeldung im Frontend. Zeigt Fehlerbehandlung.
3. **Profil laden auf neuem Gerät (UC-02 → UC-08):** UserID eingeben → Hash → `user_profile`, `favorite`, `review` lesen. Zeigt das Identitätskonzept und konkrete DB-Abfragen.

---

## 6. Arbeitsaufteilung (jede Person hat Doku **und** Code)

Jede Person besitzt einen fachlichen Schnitt von der Spec bis in den Code. So kann jede/r im Walkthrough „ihren“ UC durch alle drei Ebenen zeigen.

| Person | Spezifikation | Architektur | Code |
|---|---|---|---|
| **Danish** (Projektleitung) | Spec-README/E1, P1, B1 (Dialoge + Screenshots), E2 | Arch-README, A01, A02, A12 | Frontend-Grundgerüst, `restaurant/`, `my-places/` (UC-05/06/07/08 Frontend), INSTALL.md |
| **Abrar** (Spec Lead) | F1, F2 (alle UC + Diagramme), F3, N1 | A06 | `profile/` Backend + Frontend (UC-01/02), `favorites/` + `reviews/` Backend (UC-06/07) |
| **Ali** (Architect) | P2, N2 | A03, A04, A05, A09 | `recommendation/` (Score, Regeln, Tests), `search/` Frontend (UC-03/04) |
| **Mustafa** (Impl. Lead) | D1, D2, S1, S3 | A07, A08 | Docker Compose, Migrationen, `shared/`, `places/` (Overpass + Cache), Deployment |

**Wie das mit mir praktisch läuft:** Ich schreibe jedes Arbeitspaket fertig vor (Dokument bzw. Code). Die zuständige Person liest es, passt es an, versteht es und committet es **selbst unter eigenem Namen**, in mehreren kleinen Commits über die Tage verteilt. Die KI-Nutzung (Claude Code) wird in Spec und Architektur offen angegeben.

---

## 7. Git-Ablauf im neuen Repo

1. Danish legt ein **neues öffentliches Repo** an (z. B. `food-mood`), fügt die drei anderen als Collaborators hinzu, setzt Branch-Schutz auf `main` (nur per PR).
2. Jede Person arbeitet auf eigenen Branches: `docs/spec-f2`, `feat/recommendation-scoring` …
3. Commits **nur** im Format Conventional Commits, auf Englisch:
   `docs(spec): add use case UC-04`, `feat(recommendation): add mood scoring rules`, `test(recommendation): cover distance score`
4. Abends: Pull Request → eine andere Person reviewt kurz → Merge nach `main`.
5. Tags: `v0.1.0-spec` (Review 1), `v0.2.0-arch` (Review 2), `v1.0.0` (Abgabe), alle **annotated** und auf `main`.
6. `.gitignore` von Anfang an mit `.env`, `node_modules`, `.DS_Store`. **Kein einziger echter Key/Passwort im Repo.**
7. Git-Identität vorher prüfen: `git config user.name` = Klarname (wie in TEAMINFO).

---

## 8. Zeitplan

| Zeitraum | Inhalt | Ergebnis |
|---|---|---|
| bis Mo, 4. Jan 2027 | Repo + TEAMINFO, Spezifikation (Entwurf von Claude) lesen, anpassen, selbst committen | Spec auf `main` |
| Fr, 8. – Fr, 15. Jan 2027 | **Review 1: Spezifikation** | Tag `v0.1.0-spec` |
| bis Fr, 22. Jan 2027 | Architektur, Code-Gerüst, Docker-Setup | |
| Fr, 29. Jan – Fr, 5. Feb 2027 | **Review 2: Architektur** | Tag `v0.2.0-arch` |
| Feb – Anfang März 2027 | Implementierung, Tests, Render-Deployment, INSTALL.md, Doku an Code angleichen | |
| **Fr, 12. März 2027** | **Abgabe** | Tag `v1.0.0` + Abgabe-Mail |
| danach | Präsentation + Code-Walkthrough | |

Die Feedbacks aus Review 1 und 2 fließen jeweils sofort ein.

## 9. Sofort-To-dos

- [ ] **Geoapify-Key widerrufen.** Er steht im alten öffentlichen Repo in der Git-Historie (`backend/.env.example`). Im Geoapify-Konto den Key löschen bzw. das Projekt deaktivieren. Das alte Repo am besten auf privat stellen oder archivieren.
- [ ] Mail an den Prof (Entwurf in `MAIL-ENTWURF.md`).
- [x] Deployment-Option (3.3) entscheiden → Render.
- [x] Neues Repo angelegt: `ahil-trq/thm_wk-1106_food-mood-v2`.
