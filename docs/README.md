# The Lab Notebook

*Not a manual. Not a roadmap carved in stone. A map of questions worth exploring.*

Dieses Verzeichnis ist die offene Werkstatt hinter dem [Manifest](../README.md). Hier sollen Gedanken, technische Untersuchungen, praktische Versuche und ihre Ergebnisse zusammenfinden. Die folgende Gliederung ist ein erster Entwurf, keine verbindliche Reihenfolge und kein Implementierungsauftrag.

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

- Bestandsaufnahme vorhandener Rechner, Server, Speicher und Netze.
- CPU, GPU, Arbeitsspeicher, Quantisierung und Inferenz: Was braucht welche Aufgabe wirklich?
- Lokale Rechner, gemietete Rechenleistung und externe Dienste.
- Linux, Container, virtuelle Umgebungen und reproduzierbare Installationen.
- Ein modularer autonomer Kern mit optionalen externen Leistungsressourcen.
- Erst messen, dann Hardware kaufen.

## 04 — Models Come and Go

- Offene Modellgewichte, Open Source, proprietäre Modelle und Lizenzen.
- Lokale Inferenz, externe APIs und selbst betriebene Modelle auf gemieteter Hardware.
- Modell-Gateways, Routing, Kontextfenster und Werkzeugnutzung.
- Modelle anhand realer Aufgaben vergleichen: Qualität, Laufzeit, Kosten, Ressourcenbedarf.
- Wann lohnen sich Fine-Tuning und spezialisierte Modelle?

## 05 — Meet the Agents

- Rollen, Verantwortlichkeiten, Prompts und Skills.
- Agentische Entwicklungswerkzeuge und modellunabhängige Agentendefinitionen.
- Zusammenarbeit, unabhängige Reviews und produktiver Widerspruch.
- Ziele, Entscheidungsräume, Freigaben und Grenzen der Autonomie.
- Wie vermeiden wir, dass mehr Agenten lediglich mehr Bürokratie erzeugen?

## 06 — Knowledge Should Stay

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

Das öffentliche Labor dokumentiert keine Zugangsdaten, vertraulichen Projektinhalte oder sicherheitskritischen Infrastrukturdetails.

*Stay curious. Keep experimenting. Leave room to change your mind.*
