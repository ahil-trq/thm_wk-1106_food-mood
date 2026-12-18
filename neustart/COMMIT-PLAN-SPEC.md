# Commit-Plan: Spezifikation ins neue Repo bringen

Der fertige Entwurf liegt im alten Repo auf dem Branch `claude/dazzling-ramanujan-nes4s4` im Ordner `neustart/v2/`. Er hat **genau die Struktur des neuen Repos**. Jede Person übernimmt ihre Dateien, **liest sie vollständig**, passt an, was ihr nicht gefällt, und committet unter **eigenem Namen**.

**Ziel:** Bis **Mo, 4. Jan 2027** ist alles auf `main`. Danach setzt Danish den Tag `v0.1.0-spec` vor dem Review.

---

## Schritt 0 – einmalig pro Person

```bash
# Git-Identität prüfen (Klarname wie in TEAMINFO.md)
git config --global user.name
# Entwurf holen (in einen eigenen Ordner, nicht ins neue Repo)
git clone --branch claude/dazzling-ramanujan-nes4s4 --depth 1 https://github.com/ahil-trq/thm_wk-1106_food-mood.git entwurf
# Neues Repo klonen
git clone https://github.com/ahil-trq/thm_wk-1106_food-mood-v2.git
```

Dateien kopierst du immer von `entwurf/neustart/v2/<pfad>` nach `thm_wk-1106_food-mood-v2/<pfad>`.

## Ablauf pro Arbeitspaket

```bash
cd thm_wk-1106_food-mood-v2
git switch main && git pull
git switch -c docs/<thema>          # z. B. docs/spec-f2
# Dateien kopieren, LESEN, anpassen
git add <dateien>
git commit -m "docs(spec): <was>"   # Englisch, Conventional Commits
git push -u origin docs/<thema>
```

Danach auf GitHub einen Pull Request nach `main` öffnen; **eine andere Person** schaut kurz drüber und merged. Lieber mehrere kleine Commits als einen großen, zum Beispiel erst den Text, dann das Diagramm.

---

## 1. Danish – zuerst (Grundgerüst), dann P1, B1, E1, E2

Danish macht den **allerersten Commit direkt auf `main`**, damit die anderen darauf aufbauen können:

| # | Dateien | Commit-Message |
|---|---|---|
| 1 | `README.md`, `TEAMINFO.md`, `.gitignore` | `chore: initialize repository with team info and gitignore` |

Danach eigene Branches:

| # | Dateien | Commit-Message |
|---|---|---|
| 2 | `docs/spec/P1-ziele-und-rahmenbedingungen.md` | `docs(spec): add goals, scope and acceptance criteria (P1)` |
| 3 | `docs/spec/mockups/` (alle HTML + CSS) | `docs(spec): add wireframe sources for masks M-01 to M-06` |
| 4 | `docs/spec/mockups-png/`, `docs/spec/diagrams/b1-navigation.puml`, `docs/spec/diagrams-png/b1-navigation.png` | `docs(spec): add rendered wireframes and navigation diagram` |
| 5 | `docs/spec/B1-dialogspezifikation.md` | `docs(spec): add dialog specification (B1)` |
| 6 | `docs/spec/E2-glossar.md` | `docs(spec): add glossary (E2)` |
| 7 | `docs/spec/README.md` | `docs(spec): add reading guide, index and sources (E1)` |

## 2. Mustafa – Diagrammstil, Daten, Nachbarsysteme, Inbetriebnahme

| # | Dateien | Commit-Message |
|---|---|---|
| 1 | `docs/spec/diagrams/_style.puml` | `docs(spec): add shared plantuml style` |
| 2 | `docs/spec/D2-datentypen.md` | `docs(spec): add data type catalog (D2)` |
| 3 | `docs/spec/diagrams/d1-informationsmodell.puml`, `docs/spec/diagrams-png/d1-informationsmodell.png` | `docs(spec): add information model diagram` |
| 4 | `docs/spec/D1-datenmodell.md` | `docs(spec): add data model and data rules (D1)` |
| 5 | `docs/spec/S1-nachbarsysteme.md` | `docs(spec): add neighbouring systems (S1)` |
| 6 | `docs/spec/S3-inbetriebnahme.md` | `docs(spec): add commissioning (S3)` |

## 3. Abrar – Prozesse, Anwendungsfälle, Funktionen, NFAs

| # | Dateien | Commit-Message |
|---|---|---|
| 1 | `docs/spec/diagrams/f1-geschaeftsprozess.puml`, `docs/spec/diagrams-png/f1-geschaeftsprozess.png` | `docs(spec): add business process diagram` |
| 2 | `docs/spec/F1-geschaeftsprozesse.md` | `docs(spec): add business process (F1)` |
| 3 | `docs/spec/diagrams/f2-*.puml`, `docs/spec/diagrams-png/f2-*.png` | `docs(spec): add use case diagrams` |
| 4 | `docs/spec/F2-anwendungsfaelle.md` | `docs(spec): add use cases UC-01 to UC-08 with acceptance criteria (F2)` |
| 5 | `docs/spec/F3-anwendungsfunktionen.md` | `docs(spec): add application functions incl. scoring (F3)` |
| 6 | `docs/spec/N1-nichtfunktionale-anforderungen.md` | `docs(spec): add non-functional requirements (N1)` |

## 4. Ali – Architekturüberblick, Querschnittskonzepte

| # | Dateien | Commit-Message |
|---|---|---|
| 1 | `docs/spec/diagrams/p2-systemkontext.puml`, `docs/spec/diagrams-png/p2-systemkontext.png` | `docs(spec): add system context diagram` |
| 2 | `docs/spec/P2-architekturueberblick.md` | `docs(spec): add architecture overview (P2)` |
| 3 | `docs/spec/N2-querschnittskonzepte.md` | `docs(spec): add cross-cutting concepts (N2)` |

---

## Was jede Person über ihre Bausteine erklären können muss

Das wird spätestens im Walkthrough gefragt, beim Spec-Review vielleicht schon vorher.

- **Danish:** Warum die Ziele Z-01 bis Z-04 so gewählt sind, wie die Abnahmekriterien geprüft werden, warum es genau sechs Masken gibt, was im Glossar fehlt bzw. warum nicht.
- **Mustafa:** Warum `Recommendation` nicht gespeichert wird (D1.2), warum Restaurants trotzdem gespeichert werden (DR-04), wie aus OSM-Merkmalen die Attribute werden (S1.2), was die ODbL verlangt.
- **Abrar:** Jeden UC in eigenen Worten durchgehen; das Rechenbeispiel in AF-02 **selbst nachrechnen**; warum „Etwas Neues“ eine Sonderregel hat; wie NFA-07 geprüft wird.
- **Ali:** Warum Restaurantdaten vom Server und nicht vom Browser geholt werden (P2.2), welche Risiken die UserID hat (N2.1), warum Fehlermeldungen ein fester Katalog sind (N2.2).

## Wichtig

- Der Abschnitt „Eingesetzte KI-Werkzeuge“ in `docs/spec/README.md` sagt, dass jede Person ihren Teil gelesen, abgeglichen und überarbeitet hat. **Das muss stimmen.** Wenn ihr etwas nicht prüft, ändert den Satz entsprechend.
- Keine Commits mit Datum in der Vergangenheit, kein Committen unter fremdem Namen.
- Diagramme neu rendern (falls ihr eine `.puml` ändert): PlantUML-Plugin in VS Code oder `java -jar plantuml.jar -tpng -o ../diagrams-png docs/spec/diagrams/<datei>.puml`. Graphviz muss installiert sein.
