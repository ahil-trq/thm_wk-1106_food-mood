# F1 — Geschäftsprozesse

Food-Mood unterstützt einen einzigen, alltäglichen Prozess: **„Ein Restaurant für den Moment finden“**. Er beginnt, wenn Hunger oder ein Anlass entsteht, und endet, wenn die Erfahrung mit dem gewählten Restaurant festgehalten ist. Food-Mood übernimmt darin die Suche und das Gedächtnis; die Entscheidung trifft der Mensch.

## F1.1 Ablauf

![F1 Geschäftsprozess](diagrams-png/f1-geschaeftsprozess.png)

Quelle: [diagrams/f1-geschaeftsprozess.puml](diagrams/f1-geschaeftsprozess.puml)

## F1.2 Aktivitäten

| ID | Aktivität | Wer | Unterstützt durch |
|---|---|---|---|
| A1 | Hunger oder ein Anlass entsteht (Mittagspause, Verabredung, Treffen mit Freunden). | Anwender | – (Auslöser) |
| A2 | Der Anwender schätzt seine Situation ein: Wie ist die Stimmung, was ist der Anlass, gibt es Vorlieben bei der Küche? | Anwender | [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern) (Auswahl) |
| A3 | Der Anwender legt fest, wo er essen möchte: dort, wo er gerade ist, oder in einer bestimmten Stadt. | Anwender | [UC-03](F2-anwendungsfaelle.md#uc-03--standort-festlegen) |
| A4 | Passende Restaurants werden gesucht und nach Passung sortiert; frühere Erfahrungen fließen ein. | Food-Mood | [UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern), [AF-02](F3-anwendungsfunktionen.md#af-02--empfehlungsscore-berechnen) |
| A5 | Der Anwender vergleicht die Vorschläge anhand von Gründen, Entfernung und Details. Passt nichts, ändert er seine Kriterien (zurück zu A2). | Anwender | [UC-05](F2-anwendungsfaelle.md#uc-05--restaurantdetails-ansehen) |
| A6 | Der Anwender wählt ein Restaurant und geht hin. | Anwender | – (außerhalb des Systems) |
| A7 | Nach dem Besuch hält der Anwender fest, wie es war, oder merkt sich das Restaurant. | Anwender | [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten), [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten) |
| A8 | Die Erfahrung wird gespeichert und beim nächsten Durchlauf in A4 berücksichtigt. | Food-Mood | [UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten), [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten) |

## F1.3 Rahmen des Prozesses

Damit der Prozess die eigenen Erfahrungen nutzen kann, braucht der Anwender ein Profil. Das Anlegen ([UC-01](F2-anwendungsfaelle.md#uc-01--profil-anlegen)) und Laden auf einem anderen Gerät ([UC-02](F2-anwendungsfaelle.md#uc-02--profil-laden)) gehen dem Prozess einmalig voraus. Das Wiederfinden eigener Restaurants ([UC-08](F2-anwendungsfaelle.md#uc-08--meine-restaurants-ansehen)) ist eine Abkürzung: Wer schon weiß, wohin er will, springt von A1 direkt zu A6.
