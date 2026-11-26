# The Lab Notebook

*Not a manual. Not a roadmap carved in stone. A map of questions worth exploring.*

Dieses Verzeichnis ist die offene Werkstatt hinter dem [Manifest](../README.md). Hier sollen Gedanken, technische Untersuchungen, praktische Versuche und ihre Ergebnisse zusammenfinden. Die folgende Gliederung ist ein erster Entwurf, keine verbindliche Reihenfolge und kein Implementierungsauftrag.

## Starting point — The Lab Today

[Eine Momentaufnahme der vorhandenen Infrastruktur, Agenten und Abhängigkeiten](the-lab-today/README.md).

## 01 — Beyond the Hype

- Was verstehen wir unter digitaler Souveränität, und wann wird sie zum Selbstzweck?
- Technologische Abhängigkeit als bewusste Entscheidung.
- Offenheit, proprietäre Technologien und wirtschaftlicher Pragmatismus.
- Wie verändern neue Technologien unsere Denk- und Arbeitsweisen?

## 02 — The Possibility Space

- Was können Sprachmodelle, multimodale Modelle und spezialisierte KI-Systeme tatsächlich leisten?
- Grenzen, Unsicherheit, Kontext und unterschiedliche Formen des Problemlösens.
- Wie erweitert KI den menschlichen Möglichkeitsraum?
- Wie lassen sich neue Fähigkeiten erkennen, ohne voreilig eine Architektur festzulegen?

## 03 — Building the Lab

**Ein mögliches Zielbild, keine bereits installierte Infrastruktur.**

```mermaid
flowchart TD
    G["Globale Leistungsressourcen<br/>Modell-APIs · GitHub · Cloud-GPUs"]
    R["Regionale Alternativen<br/>Erreichbare Modelle und Rechenzentren"]
    subgraph K["Eigener autonomer Kern"]
      direction TB
      A["Agenten<br/>Regeln und Skills"] --- W["Wissensbasis<br/>Dokumente und ADRs"]
      V["Git / Repository-Spiegel"] --- M["Lokale Modelle"]
      P["Software-Depot"] --- B["Datensicherung"]
    end
    G -. "optional" .-> K
    R -. "optional" .-> K
    classDef global fill:#dce8f4,stroke:#527ba3,color:#172d42
    classDef regional fill:#eee5f5,stroke:#9674af,color:#342442
    classDef local fill:#dceee7,stroke:#438b75,color:#173e32
    class G global
    class R regional
    class A,W,V,M,P,B local
```

Der Kern soll auch ohne die beiden externen Ressourcenbereiche nutzbar bleiben. Regionale Angebote sind eine mögliche Alternative, keine garantierte Rückfallebene.

- Bestandsaufnahme vorhandener Rechner, Server, Speicher und Netze.
- CPU, GPU, Arbeitsspeicher, Quantisierung und Inferenz: Was braucht welche Aufgabe wirklich?
- Lokale Rechner, gemietete Rechenleistung und externe Dienste.
- Linux, Container, virtuelle Umgebungen und reproduzierbare Installationen.
- Ein modularer autonomer Kern mit optionalen externen Leistungsressourcen.
- Erst messen, dann Hardware kaufen.

## 04 — Models Come and Go

**Die Aufgabe bestimmt das Modell — nicht umgekehrt.**

```mermaid
flowchart TD
    A["Aufgabe und Anforderungen"] --> B["Modellwahl<br/>Qualität · Kosten · Datenschutz · Verfügbarkeit"]
    B --> L["Lokales Modell"]
    B --> C["Externe Modell-API"]
    B --> H["Eigenes Modell auf gemieteter Hardware"]
    L --> E["Ergebnis prüfen"]
    C --> E
    H --> E
    E -. "Erfahrungen" .-> B
```

Die Auswahl kann manuell oder automatisiert erfolgen; nicht jeder Dienst unterstützt dieselben Funktionen.

- Offene Modellgewichte, Open Source, proprietäre Modelle und Lizenzen.
- Lokale Inferenz, externe APIs und selbst betriebene Modelle auf gemieteter Hardware.
- Modell-Gateways, Routing, Kontextfenster und Werkzeugnutzung.
- Modelle anhand realer Aufgaben vergleichen: Qualität, Laufzeit, Kosten, Ressourcenbedarf.
- Wann lohnen sich Fine-Tuning und spezialisierte Modelle?

## 05 — Meet the Agents

**Beispiel für Zusammenarbeit mit unabhängiger Prüfung.**

```mermaid
flowchart TD
    H["Mensch<br/>Ziel und Entscheidungsrahmen"] --> A["Umsetzender Agent"]
    H --> R["Unabhängiger Review-Agent"]
    W["Gemeinsame Regeln und Projektwissen"] --> A
    W --> R
    A --> E["Entwurf / Änderung"]
    E --> R
    R --> F["Befunde und Alternativen"]
    E --> D["Entscheidung / Freigabe"]
    F --> D
    D -. "bei Bedarf überarbeiten" .-> A
```

Das ist ein mögliches Arbeitsmuster, keine vorgeschriebene Hierarchie.

- Rollen, Verantwortlichkeiten, Prompts und Skills.
- Agentische Entwicklungswerkzeuge und modellunabhängige Agentendefinitionen.
- Zusammenarbeit, unabhängige Reviews und produktiver Widerspruch.
- Ziele, Entscheidungsräume, Freigaben und Grenzen der Autonomie.
- Wie vermeiden wir, dass mehr Agenten lediglich mehr Bürokratie erzeugen?

## 06 — Knowledge Should Stay

**Dauerhaftes Wissen, wechselnde Modelle.**

```mermaid
flowchart LR
    Q["Quellen<br/>Git · ADRs · Dokumente · Testdaten"] --> W["Versioniertes Wissen"]
    W --> K["Kontextauswahl<br/>direkt oder per RAG"]
    K --> A["Agent"]
    T["Werkzeuge und Ressourcen<br/>optional über MCP"] <--> A
    A <--> M["Austauschbares Modell"]
    A --> E["Ergebnisse"]
    E --> P["Prüfung"]
    P -. "bestätigtes Wissen" .-> W
```

RAG hilft beim Finden relevanter Informationen. MCP standardisiert den Zugang zu angebotenen Werkzeugen und Ressourcen. Beides ersetzt keine überprüfbare Wissensbasis.

- Git und strukturierte Dokumentation als dauerhaftes Projektgedächtnis.
- Architekturentscheidungen, Datenverträge und Erfahrungswissen.
- Kontextmanagement, semantische Suche, Embeddings und RAG.
- Agentenübergreifendes Gedächtnis und Übergabe zwischen Modellen.
- MCP als Zugang zu Wissen und Werkzeugen; Abgrenzung zu RAG.
- Herkunft, Aktualität und Verlässlichkeit von Wissen.

## 07 — Connecting the Dots

- Schnittstellen, APIs, MCP und Werkzeugaufrufe.
- Workflow-Automatisierung: vorhandene Werkzeuge oder eigene kleine Skripte?
- Benutzeroberflächen, CLI und Integration in bestehende Arbeitsumgebungen.
- Rechte, Isolation, Geheimnisse und kontrollierte Ausführung.
- Monitoring, Kostenmessung und nachvollziehbare Abläufe.

## 08 — What If?

**Graceful Degradation — weiterarbeiten statt alles ersetzen.**

```mermaid
flowchart TD
    A["01 · Normalbetrieb<br/>Globale Modelle und Dienste"]
    B["02 · Einzelne Anbieter fallen aus<br/>Alternative Anbieter und Modelle"]
    C["03 · Regionale Isolation<br/>Erreichbare regionale Dienste und eigener Kern"]
    D["04 · Offline-Betrieb<br/>Lokale Modelle, Git, Wissen und Tests"]
    A --> B --> C --> D
    classDef normal fill:#dceee7,stroke:#438b75,color:#173e32
    classDef limited fill:#dcebf0,stroke:#5496a4,color:#173743
    classDef regional fill:#f5ead3,stroke:#bb903e,color:#483612
    classDef offline fill:#f0e2df,stroke:#a4776c,color:#492d26
    class A normal
    class B limited
    class C regional
    class D offline
```

Die Stufen zeigen mögliche Betriebszustände, keine zwingende Reihenfolge von Ausfällen und keine gemessenen Leistungswerte. Wie viel Arbeitsfähigkeit tatsächlich erhalten bleibt, muss das Labor erproben. Offline setzt eine funktionierende lokale Infrastruktur und Stromversorgung voraus.

**Welche Rückfallebene ist wirtschaftlich sinnvoll?**

```mermaid
flowchart TD
    A["Abhängigkeit identifizieren"] --> B["Auswirkungen und Wahrscheinlichkeit einschätzen"]
    B --> C["Alternativen und Vorsorgekosten prüfen"]
    C --> D{"Risiko akzeptabel?"}
    D -->|Ja| E["Bewusst akzeptieren und beobachten"]
    D -->|Nein| F["Rückfallebene schaffen"]
    F --> G["Ausfall und Wiederherstellung testen"]
    G -. "Erkenntnisse" .-> B
```

- Abhängigkeiten erfassen und nach Eintrittswahrscheinlichkeit, Auswirkung und Vorsorgeaufwand bewerten.
- Ausfall eines Modellanbieters, GitHub-Ausfall, regionale Isolation, vollständiger Internetausfall.
- Graceful Degradation: Welche Arbeitsfähigkeit muss auf jeder Stufe erhalten bleiben?
- Git-Spiegel einschließlich Sicherung von Issues, PRs und Releases.
- Lokale Paket- und Containerarchive, Modellgewichte und Installationswerkzeuge.
- Backup, Wiederherstellung und praktische Offline-Tests.
- Rückkehr zum Normalbetrieb und Abgleich zwischenzeitlicher Änderungen.

## 09 — Follow the Money

- Abonnements, API-Kosten, Cloud-GPUs und eigene Hardware.
- Gesamtkosten einschließlich Energie, Wartung und eigener Arbeitszeit.
- Produktivitätsgewinne, Qualitätsunterschiede und Ausfallkosten.
- Optionswert einer lokalen Rückfallebene.
- Wann ist Kaufen günstiger als Mieten — und wann nicht?

## 10 — The Human Factor

- Menschliche Urteilskraft, Kreativität und Verantwortung.
- Wie beeinflussen Modelle unsere Wahrnehmung von Alternativen?
- Entscheidungsprozesse, Bestätigungsfehler und unabhängige Gegenpositionen.
- KI als Erweiterung des Denkens, nicht als Ersatz für eigenes Urteilsvermögen.
- Lernen durch Fragen, Widerspruch und Experimente.

## 11 — The Playground

**Der experimentelle Kreislauf.**

```mermaid
flowchart LR
    A["Frage / Hypothese"] --> B["Versuchsaufbau"]
    B --> C["Experiment"]
    C --> D["Beobachten und messen"]
    D --> E["Erkenntnisse dokumentieren"]
    E --> A
```

Auch ein negatives Ergebnis kann den nächsten Versuch wertvoller machen.

Praktische Versuche statt hypothetischer Leistungsversprechen:

- Dieselbe Architekturfrage mit mehreren Modellen bearbeiten.
- Einen Agenten mit demselben Wissen, aber einem anderen Modell betreiben.
- Kleine lokale Coding-Modelle an realen Aufgaben testen.
- Einen GitHub-Ausfall simulieren und lokal weiterentwickeln.
- Einen Arbeitstag ohne Internet ausprobieren.
- Bildgenerierung, Audio-Transkription und multimodale Videoanalyse untersuchen, etwa für Sport-Liveproduktionen.
- Kosten und Nutzen konkreter Arbeitsabläufe vergleichen.

## 12 — Lab Notes

Datierte Beobachtungen, offene Fragen, Literatur, Quellen, Irrwege und überraschende Erkenntnisse. Auch ein gescheiterter Versuch ist ein Ergebnis.

## How this notebook grows

Zunächst bleibt diese Gliederung eine einzelne Datei. Sobald ein Thema tatsächlich bearbeitet wird, kann daraus ein eigenes Dokument oder Verzeichnis entstehen.

Bei Experimenten interessieren insbesondere die Fragestellung, Ausgangslage, verwendeten Modell- und Werkzeugversionen, Versuchsaufbau, Beobachtungen, Kosten, Grenzen und Schlussfolgerungen. Hypothesen bleiben als solche erkennbar; Entscheidungen werden von Beobachtungen getrennt.

Visuelle Übersichten gehören dort in die Dokumentation, wo sie Zusammenhänge verständlicher machen als Text allein. Mermaid ist ein bevorzugtes, versionierbares Format; für andere Darstellungen sind SVG oder Bilder ebenfalls möglich. Schematische Darstellungen werden als solche gekennzeichnet, Messwerte nur aus tatsächlichen Experimenten abgeleitet.

Das öffentliche Labor dokumentiert keine Zugangsdaten, vertraulichen Projektinhalte oder sicherheitskritischen Infrastrukturdetails.

*Stay curious. Keep experimenting. Leave room to change your mind.*
