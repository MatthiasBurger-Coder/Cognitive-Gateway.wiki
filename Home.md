# Cognitive Gateway bei der eigenen Entwicklung einsetzen

**Stand 23. Dezember 2026** · [EPIC-15 #475](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/475) · [EPIC-17 #522](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/522)

**Der lesende Pilot kann mit dem nächsten echten Issue beginnen.** Pi und Codex sollen vor der ersten Änderung Projektwissen aus CG abrufen. Ob CG aus einer Reparatur gelernt hat, zeigt sich bei einer zweiten Aufgabe, wenn die freigegebene Erfahrung eine konkrete Entscheidung verändert.

Alle elf Teilaufgaben von EPIC-15 waren zum Stichtag offen. Der folgende Ablauf beschreibt das Ziel und die Abnahme. Der produktive Lernkreislauf ist noch nicht nachgewiesen. Lernen bedeutet hier, geprüfte Erfahrungen wiederzuverwenden. Modelltraining und automatische Merges gehören nicht dazu.

## So startet der Pilot

1. **Vor dem ersten Edit** die [Git-Projektinformationen](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/main/docs/local-project-facts.md) auf den aktuellen Commit bringen. Mit den installierten Clients Pi und Codex jeweils `cg_situation_inspect_v1` aufrufen. Beim Nachweis den direkten Datei- und GitHub-Zugriff ausklammern, damit die Herkunft der Antwort eindeutig bleibt. [#477](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/477)
2. **Antwort prüfen** und anschließend unabhängig mit der Quelle vergleichen. Client, Revision, Projektbindung, Digest und die beeinflusste Test- oder Designentscheidung dokumentieren. Veraltete oder fremde Daten verwerfen. Bei Ausfall die gewöhnliche Entwicklung als unbegleitet kennzeichnen. Freigaberegeln gelten weiterhin.
3. **Parallel die Datenbank prüfen.** Über `sessions.store_file` die tatsächlich verwendete PostgreSQL-Instanz ermitteln. Vor einer Migration Sicherung und Wiederherstellung testen. Schema, Sitzungsjournal und Speicherrechte prüfen und eine reale Sitzung nach Neustart wieder auslesen. Die veröffentlichten Git-Fakten und der Erfahrungsspeicher sind getrennt. [#476](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/476)

Der Pilot kann unabhängig von der Fertigstellung des Methodenloggings in [PR #521](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/pull/521) laufen. Fehlende Telemetrie muss sichtbar bleiben.

## Was bis zum automatischen Betrieb fehlt

Der [Rust-Code zur Erfahrungsübergabe](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/2554d92745f899864311e16cf31fc67743562749/crates/gateway-daemon/src/local_sessions/experience.rs) erwartet eine explizite Übergabe, einen verifizierten Connector-Nachweis und eine konfigurierte Aufbewahrungsfrist. Er speichert erfolgreiche Ergebnisse. Eine externe Git-Änderung durch Codex mit anschließendem grünen Test liefert diesen Nachweis allein noch nicht.

| Arbeitsschritt | Abnahmekriterium | Issues |
| --- | --- | --- |
| Projektwissen aktualisieren | Änderungen, Löschungen und Branchwechsel berücksichtigen. Vor jedem Edit automatisch den passenden Kontext für Pi und Codex abrufen. | [#478](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/478), [#479](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/479) |
| Änderung verifizieren | Issue, Ausgangsstand, Patch, finalen Commit, PR und unabhängige Prüfungen verbinden. Fehlversuche als Diagnose erhalten. | [#480](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/480) |
| Erfahrung erfassen | Ein verifiziertes Ergebnis genau einmal zur Prüfung vormerken, auch bei Wiederholung oder Neustart. | [#481](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/481) |
| Erfahrung freigeben | Unabhängig prüfen, ablehnen oder widerrufen. Nur freigegebene, aktuelle und passende Erfahrungen empfehlen. | [#482](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/482), [#483](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/483) |
| Betrieb überwachen | Issue-, Review- und CI-Daten aktualisieren. Zwischen fehlendem Treffer, deaktivierter Erfassung und Speicherfehler unterscheiden. | [#484](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/484), [#485](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/485) |
| Nutzen belegen | Zwei echte Aufgaben mit separaten PRs verbinden und einen Vergleich ohne CG durchführen. | [#486](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/486), [#530](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/530) |

## Vom Fehler zur geprüften Empfehlung

```mermaid
flowchart TD
    A["Fehler bei Aufgabe A"] --> B["Versuche und ersten Fehler rekonstruieren"]
    B --> C["Ursache unabhängig prüfen"]
    C --> D{"Ursache belegt?"}
    D -->|Nein| E["Fall offen halten"]
    D -->|Ja| F["Fehler mit Regressionstest reproduzieren"]
    F --> G["Reparatur prüfen"]
    G --> H{"Test und Prüfungen bestanden?"}
    H -->|Nein| C
    H -->|Ja| I["Erfahrung zur Prüfung vormerken"]
    I --> J{"Freigegeben und noch gültig?"}
    J -->|Ja| K["Bei Aufgabe B anwenden"]
    J -->|Nein| L["Von Empfehlungen ausschließen"]
```

[EPIC-12 #382](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/382) liefert die Logging-Grundlage. [EPIC-17 #522](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/522) verbindet Clientaufrufe und Versuche mit einer zeitlichen Rekonstruktion [#524](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/524), [#526](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/526). Entwicklung, QA und Produktseite prüfen Reproduktion, Gegenbelege und Auswirkungen im Three-Amigos-Review [#505](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/505), [#527](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/527). Die verifizierte Reparatur geht über [#528](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/528) an EPIC-15. Ein Logeintrag allein belegt keine Ursache und erteilt keine Schreibfreigabe.

## Vier Vorschläge zur Ergänzung

Die folgenden Bezeichnungen sind Vorschläge für die Planung. Sie sind keine angelegten GitHub-Issues und blockieren den Pilotstart nicht.

| Vorschlag | Konkreter Nutzen |
| --- | --- |
| EPIC-15.12 · Fehlversuche auswerten | Gescheiterte Hypothese, Versuch, Gegenbeleg und Geltungsbereich getrennt von bestätigten Lösungen festhalten. |
| EPIC-15.13 · Wiederholungen erkennen | Bei wiederkehrendem Fehler ohne neue Erkenntnisse eine erneute Ursachenanalyse oder einen Strategiewechsel empfehlen. |
| EPIC-17.09 · Hook-Start überwachen | Ein unabhängiger Starter erkennt auch Syntaxfehler durch verbliebene Merge-Konfliktmarker. Der betroffene Python-Hook kann in diesem Fall selbst keine Diagnose schreiben. |
| EPIC-15.14 · Wirksamkeit messen | Bei vergleichbaren Aufgaben Wiederholungsrate, Wiederverwendung, Erfolg im ersten Versuch, Reparaturdauer, Nacharbeit und verfügbaren Tokenverbrauch mit und ohne CG vergleichen. |

## Nachweis für zwei reale Aufgaben

**Aufgabe A** dokumentiert die Ausgangsrevision, den CG-Abruf, den reproduzierbaren Fehler, die geprüfte Ursache, den vor der Reparatur fehlschlagenden und danach erfolgreichen Test sowie PR, CI, Sonar und Freigabe der Erfahrung.

**Aufgabe B** ruft die Erfahrung nach einem Neustart ab und beschreibt, welche Implementierungs- oder Testentscheidung sich dadurch geändert hat. Bei deaktiviertem Abruf sowie bei fremden, widerrufenen oder abgelaufenen Erfahrungen darf keine entsprechende Empfehlung erscheinen.

Für beide Aufgaben nur bereinigte Referenzen festhalten. Rohprompts, Zugangsdaten und private Pfade bleiben außerhalb des Nachweises. Die Anzahl der Datenbankeinträge allein belegt keinen Lernerfolg.