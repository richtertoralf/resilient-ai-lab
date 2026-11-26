# The Lab Today

*Small machines. Smart agents. Big possibilities.*

**Stand: November 2026**

## Infrastructure — No supercomputer required

- Kleine Linux-VMs als Entwicklungsumgebungen
- Tiny-PCs für ressourcenintensivere Projekte
- Lokale Git-Repositories
- GitHub als gemeinsame Entwicklungsplattform
- Externe KI-Modelle statt eigener GPU-Cluster

```mermaid
flowchart TD
    H["Human in the Loop"] --> G["GitHub · Issues · PRs · CI"]
    G <--> V["Linux-VMs<br/>Lokale Repositories"]
    G <--> T["Tiny-PCs<br/>Lokale Repositories"]
    V <--> A["KI-Agenten"]
    T <--> A
    A <--> M["Externe KI-Modelle"]
    style G fill:#dce8f4,stroke:#527ba3,color:#172d42
    style V fill:#dceee7,stroke:#438b75,color:#173e32
    style T fill:#dceee7,stroke:#438b75,color:#173e32
    style M fill:#eee5f5,stroke:#9674af,color:#342442
```

## Meet the Agents

| Rolle | Aufgabe |
|---|---|
| Developer | Softwareentwicklung |
| Architect | Architektur und Widersprüche |
| Designer | Gestaltung und Designregeln |
| i18n | Internationalisierung |
| Reviewer | Unabhängige Qualitätsprüfung |

```mermaid
flowchart TD
    H["Mensch · Ziele und Entscheidungen"] --> D["Developer"]
    H --> A["Architect"]
    D <--> A
    D <--> B["Designer"]
    D <--> I["i18n"]
    D <--> R["Reviewer"]
    A <--> B
    A <--> I
```

*Collaboration without unnecessary dependencies.*

Schematische Darstellung der Rollen und Zusammenarbeit, keine feste Zuordnung zu einzelnen Rechnern.

## Real projects, real problems

| Projekt | Schwerpunkt |
|---|---|
| Live Production Engine | Automatisierte Live-Regie |
| GFX-Engine | Broadcast-Grafiken |
| Contest-Simulator | Wettkampfsimulation |
| RaceVision | Bildanalyse |
| Brand Design | Gestaltung |
| Production Architecture | Architektur |
| PTZ Outdoor Housing | Hardwareentwicklung |

## Local vs. Cloud

| Local | Cloud |
|---|---|
| Linux-VMs | Anthropic |
| Tiny-PCs | OpenAI |
| Quellcode | Weitere KI-Anbieter |
| Entwicklungswerkzeuge | GitHub |
| Tests | CI/CD |
| Projektdokumentation | Externe Ressourcen |

## Current Dependencies

| Ressource | Abhängigkeit |
|---|---|
| KI-Inferenz | Externe Anbieter |
| Projektkoordination | GitHub |
| Softwareversorgung | Internet |
| Entwicklungsumgebung | Eigene Infrastruktur |
| Lokaler KI-Notbetrieb | Noch zu untersuchen |

## What's next?

```mermaid
flowchart TD
    A["The Lab Today<br/>Gewachsene Infrastruktur"] --> B["Understand the Lab<br/>Bestandsaufnahme und Abhängigkeiten"]
    B --> C["Challenge the Lab<br/>Experimente und Ausfalltests"]
    C --> D["Resilient AI Lab<br/>Effizienz und autonome Mindestarbeitsfähigkeit"]
    style A fill:#dce8f4,stroke:#527ba3,color:#172d42
    style B fill:#eee5f5,stroke:#9674af,color:#342442
    style C fill:#f5ead3,stroke:#bb903e,color:#483612
    style D fill:#dceee7,stroke:#438b75,color:#173e32
```

---

*Evolution, not revolution.*

*The lab already exists. Now let's find out what it can become.*

[Back to the Lab Notebook](../README.md)
