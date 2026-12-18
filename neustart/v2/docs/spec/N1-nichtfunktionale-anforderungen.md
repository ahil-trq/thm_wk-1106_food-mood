# N1 — Nichtfunktionale Anforderungen

Die Anforderungen sind nach den Qualitätsmerkmalen der ISO/IEC 25010 gegliedert. Jede Anforderung hat ein Messkriterium und eine Prüfmethode. Die Prüfungen werden vor der Abgabe durchgeführt.

Messbedingungen, sofern nicht anders angegeben: Produktivumgebung, aktueller Chrome-Browser auf einem Desktop-Rechner, Netzwerkdrosselung „Fast 4G“ der Browser-Entwicklerwerkzeuge, Server bereits gestartet (ohne Kaltstart, siehe [S3.4](S3-inbetriebnahme.md#s34-betrieb)).

## N1.1 Leistung

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-01 | Empfehlungen erscheinen zügig nach dem Start der Suche ([UC-04](F2-anwendungsfaelle.md#uc-04--empfehlungen-anfordern)). | ≤ 10 s, wenn das Gebiet in den letzten 24 h noch nicht abgefragt wurde; ≤ 2 s sonst | Zeitmessung im Netzwerk-Tab, je 5 Suchen in Gießen und Friedberg |
| NFA-02 | Favorit- und Bewertungsänderungen werden schnell bestätigt ([UC-06](F2-anwendungsfaelle.md#uc-06--favorit-umschalten), [UC-07](F2-anwendungsfaelle.md#uc-07--restaurant-bewerten)). | ≤ 1 s bis zur sichtbaren Bestätigung | Zeitmessung im Netzwerk-Tab, je 5 Aktionen |
| NFA-03 | Die App ist schnell startklar. | Maske M-01 bzw. M-03 vollständig angezeigt in ≤ 3 s | Messung „Load“ im Netzwerk-Tab bei leerem Cache |

## N1.2 Benutzbarkeit

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-04 | Die App ist auf Smartphones vollständig nutzbar. | ab 360 px Breite kein horizontales Scrollen, kein abgeschnittener Inhalt | alle Masken in der Geräteansicht 360 × 740 px durchklicken |
| NFA-05 | Bedienelemente sind mit dem Finger treffbar. | Schaltflächen und Auswahlfelder mindestens 44 × 44 px | Stichprobe mit dem Element-Inspektor in jeder Maske |
| NFA-06 | Meldungen sind verständlich. | Meldungen auf Deutsch, ohne Fehlercodes, Stacktraces oder Fachbegriffe der Technik; Wortlaut gemäß [N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen) | Ausnahmeszenarien aus F2 provozieren und Texte prüfen |

## N1.3 Zuverlässigkeit

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-07 | Ein Ausfall von OpenStreetMap legt die App nicht lahm. | spätestens 20 s nach Suchstart erscheint MSG-02 ([N2.2](N2-querschnittskonzepte.md#n22-fehlermeldungen)); Profil, Favoriten und Bewertungen bleiben nutzbar | Overpass-Adresse in der Entwicklungsumgebung auf eine nicht erreichbare Adresse setzen und UC-04, UC-08 ausführen |
| NFA-08 | Restaurantdaten sind hinreichend aktuell. | höchstens 24 h alt | Zeitstempel der Datenabfrage im Protokoll prüfen |
| NFA-09 | Gespeicherte Daten gehen nicht verloren. | Profile, Favoriten und Bewertungen sind nach einem Neustart des Servers unverändert vorhanden | Server neu starten, AC-02.1 wiederholen |

## N1.4 Sicherheit und Datenschutz

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-10 | Der Standort des Anwenders wird nicht gespeichert. | kein Speicherort enthält Koordinaten, die einem Profil zugeordnet sind | Durchsicht des Datenbankschemas |
| NFA-11 | Es werden keine personenbezogenen Pflichtangaben erhoben. | einzige Pflichtangabe ist der frei wählbare Anzeigename | Durchsicht von M-01 |
| NFA-12 | Die UserID wird nicht im Klartext gespeichert. | in der Datenbank ist keine UserID im Klartext auffindbar | Profil anlegen, Datenbank nach der UserID durchsuchen |
| NFA-13 | Die Übertragung ist verschlüsselt. | Produktivumgebung nur über HTTPS erreichbar | Aufruf mit `http://` muss auf `https://` umleiten oder fehlschlagen |
| NFA-14 | Der Browser lädt keine Inhalte von Dritten. | außer den Nachbarsystemen aus [S1](S1-nachbarsysteme.md) keine Anfragen an fremde Server (keine Web-Schriften, CDNs, Tracking) | Netzwerk-Tab beim Durchlauf von UC-01 bis UC-08 |
| NFA-15 | Im Quellcode-Repository liegen keine Geheimnisse. | keine Passwörter, Schlüssel oder Verbindungszeichenfolgen mit Zugangsdaten in der Git-Historie | Suche in der Git-Historie vor der Abgabe |

## N1.5 Wartbarkeit

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-16 | Die Anwendungsfunktionen sind automatisiert getestet. | für AF-01 bis AF-05 ([F3](F3-anwendungsfunktionen.md)) mindestens je ein automatisierter Test, einschließlich des Rechenbeispiels aus AF-02 | Testlauf |
| NFA-17 | Die Entwicklungsumgebung ist schnell aufgesetzt. | nach Installation der Voraussetzungen aus [S3](S3-inbetriebnahme.md) startet die gesamte Anwendung mit **einem** Befehl | Durchführung auf einem frischen Rechner |
| NFA-18 | Die Empfehlungsregeln sind leicht anpassbar. | eine Änderung der Tabellen aus [D2.14](D2-datentypen.md#d214-matchrule) betrifft genau eine Stelle im Code | Code-Durchsicht |

## N1.6 Kompatibilität

| ID | Anforderung | Messkriterium | Prüfung |
|---|---|---|---|
| NFA-19 | Die App läuft in verbreiteten Browsern. | jeweils aktuelle Version von Chrome, Firefox, Edge (Desktop) und Safari (iOS) | UC-01 bis UC-08 je Browser einmal durchspielen |
