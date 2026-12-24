**Architekturentwurf · 25. Dezember 2026** · [CG-Wiki](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/wiki) · [ai-capabilities](https://github.com/MatthiasBurger-Coder/ai-capabilities)

**Das Git-Repository `ai-capabilities` soll die verbindliche Quelle für gemeinsam genutzte Skills und Workflows sein.** Cognitive Gateway (CG) liest das konfigurierte Git-Verzeichnis, prüft die Definitionen und aktiviert sie in seiner Registry. Wer einen Skill oder Workflow aus vorhandenen Operationen zusammenstellt, soll dafür nur das Quellrepository ändern müssen. Das laufende CG übernimmt die Änderung ohne Neukompilierung, Container-Build oder Neustart.

## Was heute schon funktioniert

| Bereich | Geprüfter Stand in CG | Vorgesehene Erweiterung |
| --- | --- | --- |
| Entwicklungsprozess | Der [Python-Resolver](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/b67adb1a2865131fe5eb312286cb074ea552b658/docs/shared-capabilities.md) lädt ausgewählte Dokumente einer festgelegten Git-Revision und prüft ihre Hashwerte. | Die Rust-Runtime soll neue Definitionen selbst entdecken und registrieren. |
| Skills | [FileCatalog und RegistrySource](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/b67adb1a2865131fe5eb312286cb074ea552b658/docs/catalog-boundaries.md) lesen typisierte JSON-Definitionen für Agenten und Skills. Die Registry prüft IDs, Referenzen und Abhängigkeiten. | Ein Git-Adapter stellt einen unveränderlichen Verzeichnisstand bereit. Ein Importer überführt deklarative Definitionen in die vorhandenen Typen. |
| Workflows | Die [Prozess-Registry](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/91) verarbeitet strukturierte Gherkin-Dateien und übersetzt sie in die interne Prozessdarstellung (Process IR). | Ein Workflow verweist explizit auf seine Prozessdefinition. CG prüft Prozess und benötigte Skills gemeinsam. |

[EPIC-16](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/501) regelt die Nutzung im Entwicklungsprozess. Die dynamische Übernahme in die Rust-Runtime liegt außerhalb ihres Umfangs.

## Vom Git-Commit zur aktiven Registry

```mermaid
flowchart TD
    A["ai-capabilities"] --> B["Git-Adapter und lokaler Checkout"]
    B --> C["Freigegebene Revision prüfen"]
    C --> D["Skills und Workflows einlesen"]
    D --> E["Abhängigkeiten prüfen und Prozesse kompilieren"]
    E --> F{"Gesamter Stand gültig?"}
    F -->|Ja| G["Registry atomar wechseln"]
    F -->|Nein| H["Bisherigen Stand behalten und Fehler melden"]
    G --> I["Neue Aufträge über Pi und Codex"]
```

Der Branch dient zur Suche nach Änderungen. CG löst ihn auf eine konkrete Commit-ID auf und prüft die Freigabe für genau diese Revision. Der Import läuft in einem separaten, schreibgeschützten Verzeichnis. Ein paralleles Git-Update darf die eingelesenen Dateien nicht verändern.

**Laufende Aufträge behalten ihre Registry-Version.** Neue Aufträge erhalten nach erfolgreicher Aktivierung den neuen Stand. CG protokolliert pro Auftrag Quelle, Commit-ID, Registry-Version und verwendete Definitionen. Damit lässt sich später nachvollziehen, welche Regeln bei einer Entscheidung galten.

## Beispielkonfiguration

Die folgenden Schlüssel und Pfade sind ein Vorschlag für den Konfigurationsvertrag. Sie sind noch keine verfügbare CG-Konfiguration.

```yaml
capability_sources:
  - name: ai-capabilities
    type: git
    enabled: true
    repository: https://github.com/MatthiasBurger-Coder/ai-capabilities.git
    checkout: /var/lib/cg/sources/ai-capabilities
    branch: main
    synchronization:
      on_startup: true
      interval_seconds: 300
      auto_reload: true
      activation: approved_revision
    discovery:
      skills: "skills/**/SKILL.md"
      workflows: "workflows/**/WORKFLOW.md"
      processes: "catalog/processes/**/*.feature"
      guards: "guards/**"
      guidelines: "guidelines/**"
    validation:
      schema: true
      dependencies: true
      circular_dependencies: reject
      duplicate_ids: reject
    recovery:
      retain_versions: 5
      fallback: last_known_good
```

Ein vorhandener lokaler Checkout soll auch ohne automatischen Netzwerkabruf als Quelle dienen können. Die Konfiguration bestimmt, welche Quellen und Verzeichnisse zugelassen sind. Weitere Git-Quellen benötigen eindeutige IDs. Bei Konflikten verwirft CG den Kandidaten.

## Vertrag zwischen ai-capabilities und CG

- **Skill** – Versionierte Metadaten in oder neben `SKILL.md` beschreiben ID, Verantwortlichkeit, Fähigkeiten, Aktivierungsbedingungen, benötigte Operationen und Abhängigkeiten. Der Importer erzeugt daraus die typisierte Skill-Definition.
- **Workflow** – `WORKFLOW.md` erläutert den Ablauf. Eine maschinenlesbare Referenz benennt den Prozess mit Version, erforderlichen Skills, Übergängen, Prüfbedingungen und Nachweisen. Der bestehende Semantic Compiler verarbeitet das zugehörige Gherkin.
- **Berechtigungen** – CG prüft angeforderte Operationen gegen die lokale Projekt- und Laufzeitrichtlinie. Importierte Texte erteilen keine Ausführungsrechte. Eine unbekannte Operation führt zu einer Diagnose mit Datei, ID und Ursache.
- **Erweiterungsgrenze** – Ein Modell kann beim Verfassen helfen. Die Registrierung muss aus denselben Eingaben reproduzierbar denselben Katalog erzeugen. Neue native Operationen oder Adapter können eine Änderung der Runtime erfordern.

## Hexagonale Umsetzung

| Bereich | Verantwortung |
| --- | --- |
| Domäne | Definitionen, Versionen, Abhängigkeiten und Integritätsregeln |
| Anwendung | Kandidaten aufbauen, prüfen, aktivieren und bei Bedarf zurücksetzen |
| Eingangsports | Synchronisation anfordern, Status und Differenz anzeigen, Rollback auslösen |
| Ausgangsports | Bestehende RegistrySource für die Dateisuche nutzen, Git-Zugriff und Speicherung versionierter Stände kapseln |
| Infrastruktur | Git-Checkout, lokaler Cache, Dateisystem und persistente Versionsnachweise |
| Laufzeit | Vorhandene Registry, CapabilityIndex, SkillDependencyGraph und ProcessRegistry je Auftrag an denselben Stand binden |

CG, Tiny Swarm World und Forensic Analytics können so dieselben Definitionen verwenden und projektspezifische Freigaben beibehalten. Pi und Codex beziehen die für den Auftrag ausgewählten Fähigkeiten über CG. Die Modellwahl bleibt Aufgabe des Routers.

## Einführung und Wiederherstellung

1. **Vertrag festlegen.** In beiden Repositories dieselben Beispieldaten und erwarteten Validierungsergebnisse verwenden. Für jede bisher eingebaute Definition die künftige Quelle bestimmen.
2. **Parallel prüfen.** Einen Git-Stand zunächst ohne Aktivierung importieren. IDs, Abhängigkeiten, Prozessübergänge und Auswahlentscheidungen mit dem bisherigen Katalog vergleichen. Doppelte Definitionen vor der Umstellung auflösen.
3. **Umschalten.** Den vollständigen Stand in einem Schritt veröffentlichen. Bei Netzwerkfehlern den letzten gültigen, weiterhin zulässigen Stand verwenden. Fehlt ein solcher Stand, betroffene Aufträge mit klarer Diagnose anhalten.
4. **Rückkehr erproben.** Eine vorherige freigegebene Version erneut prüfen und aktivieren. Noch verwendete Versionen bis zum Ende ihrer Aufträge aufbewahren. Widerrufene Freigaben bleiben gesperrt.

## Abnahme ohne Neukompilierung

**Beispielaufgabe** – Ein Team ergänzt in `ai-capabilities` den Skill `security-incident-analysis` und einen Workflow, der ihn verwendet. Nach Three-Amigos-Review, erfolgreichen Prüfungen und Freigabe des Commits synchronisiert CG die Änderung.

| Test | Erwarteter Nachweis |
| --- | --- |
| Auftrag A vor der Änderung starten | Auftrag A protokolliert die bisherige Revision und behält sie nach dem Wechsel. |
| Neue Definitionen ausschließlich in Git hinzufügen | Auftrag B findet den Skill, löst seine Abhängigkeiten auf und durchläuft den neuen Workflow. Pi und Codex können die ausgewählte Revision ausweisen. |
| Betriebszustand vergleichen | Prozessstartzeit, Binärdatei und Container-Image bleiben unverändert. Im CG-Repository war keine Anpassung erforderlich. |
| Fehlende Abhängigkeit oder Zyklus einspielen | CG benennt die Ursache und aktiviert keinen Teil des fehlerhaften Katalogs. |
| Git-Verbindung unterbrechen und Rollback ausführen | Der freigegebene lokale Stand bleibt nutzbar. Neue Aufträge verwenden nach dem Rollback die ausgewählte frühere Revision. |

## Vorgeschlagene Arbeitspakete für EPIC-20

Die Nummerierung dient der Planung. Sie bezeichnet keine angelegten GitHub-Issues.

| Reihenfolge | Arbeitspakete |
| --- | --- |
| 20.01–20.04 | Bestand und Grenzen prüfen, Definitionsvertrag vereinbaren, Quellen konfigurieren, Git-Adapter implementieren |
| 20.05–20.08 | Skills importieren, Workflows importieren, Semantic Compiler einbinden, Abhängigkeiten und Konflikte prüfen |
| 20.09–20.12 | Registry-Versionen speichern, atomaren Wechsel umsetzen, Offline-Betrieb und Rollback testen, Freigaben und Vertrauensmodell vor Aktivierung prüfen |
| 20.13–20.15 | Pi und Codex anbinden, Modellrouter integrieren, Versionsnachweise für Forensik und Lernen bereitstellen |
| 20.16–20.17 | Bestehende Definitionen migrieren und den vollständigen Ablauf ohne Neukompilierung nachweisen |

Die Integration soll die Nachweise aus [EPIC-15](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/475) und [EPIC-17](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/522) wiederverwenden. Der [Modellrouter](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/552) und der [Docker-Betrieb](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/565) bleiben eigenständige Arbeitsbereiche.