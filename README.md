Resilient AI Lab

![Resilient AI Lab – surrealistische digitale Landschaft](assets/resilient-ai-lab-cover.jpg)

Stay curious. Stay independent. Keep experimenting.

Cloud when useful. Local when necessary.

---

Warum dieses Repository existiert

Ich mag Technologie. Aber noch mehr interessiert mich, was man damit machen kann, welche Möglichkeiten sie eröffnet und welche neuen Abhängigkeiten dabei entstehen.

Ich beschäftige mich seit vielen Jahren mit IT-Infrastruktur, Netzwerken, Software und der Frage, wie sich komplexe technische Systeme sinnvoll gestalten lassen. Inzwischen arbeite ich mit KI-Agenten, die Software entwickeln, Architekturen hinterfragen, Designs entwerfen, Fehler suchen und sich gelegentlich gegenseitig widersprechen.

Letzteres ist übrigens durchaus erwünscht.

Die Geschwindigkeit, mit der sich künstliche Intelligenz entwickelt, ist faszinierend. Was gestern noch eine technische Herausforderung war, ist morgen vielleicht schon eine Standardfunktion.

Das macht langfristige technologische Festlegungen schwierig. Aber genau das macht die Beschäftigung mit KI auch so spannend.

Dieses Repository ist mein persönliches Labor, um diese Entwicklungen nicht nur zu beobachten, sondern selbst zu experimentieren, zu verstehen und zu gestalten.

Es gibt keinen fertigen Bauplan. Und das ist Absicht.

Die Sache mit der Souveränität

Digitale Souveränität ist ein schönes Wort. Manchmal wird daraus allerdings fast eine Religion.

Alles muss lokal laufen. Alles muss Open Source sein. Keine Cloud. Keine proprietären Modelle. Möglichst keine Abhängigkeiten.

Kann man machen.

Aber warum sollte ich einen teuren GPU-Server kaufen, wenn mir ein externer Dienst heute bessere Ergebnisse zu einem Bruchteil der Kosten liefert?

Und warum sollte ich meine gesamte Arbeitsfähigkeit einem externen Dienst anvertrauen, nur weil dieser gerade besonders leistungsfähig ist?

Mich interessiert der Raum zwischen diesen beiden Extremen.

Ich möchte die besten verfügbaren Technologien nutzen, ohne ihnen auf Gedeih und Verderb ausgeliefert zu sein.

Ich nutze Open Source aus Überzeugung, aber nicht aus Prinzip um jeden Preis. Ich nutze kommerzielle Dienste, wenn sie mir einen Vorteil verschaffen. Und ich möchte Alternativen kennen, bevor ich sie tatsächlich brauche.

So viel externe Abhängigkeit wie wirtschaftlich sinnvoll, so viel eigene Autonomie wie strategisch notwendig.

What if?

Was passiert eigentlich, wenn morgen ...

- GitHub nicht mehr erreichbar ist?
- mein bevorzugter KI-Anbieter seine Preise verzehnfacht?
- ein hervorragendes Modell eingestellt wird?
- eine API plötzlich nicht mehr existiert?
- politische Entscheidungen den Zugang zu bestimmten Technologien einschränken?
- die internationale Internetkommunikation ausfällt?
- mein eigener Server den Geist aufgibt?

Nein, ich baue keinen digitalen Atombunker.

Aber ich finde es interessant, über solche Szenarien nachzudenken und herauszufinden, welche Vorkehrungen mit überschaubarem Aufwand möglich sind.

Ein Backup muss nicht dieselbe Leistung erbringen wie das ursprüngliche System. Ein kleines lokales Sprachmodell muss nicht mit dem besten kommerziellen Modell der Welt konkurrieren können.

Es reicht vielleicht, wenn ich damit weiterhin Code verstehe, Fehler behebe, Dokumentationen schreibe und meine Projekte weiterentwickle.

Langsamer? Sicher.

Weniger komfortabel? Wahrscheinlich.

Handlungsunfähig? Möglichst nicht.

Ein KI-Labor ohne Supercomputer

Braucht ein eigenes KI-Labor zwingend einen Server voller NVIDIA-GPUs?

Ich glaube nicht.

Vielleicht besteht ein ziemlich leistungsfähiges KI-Labor zunächst einfach aus:

- einem Linux-Server,
- ein paar Git-Repositories,
- ausreichend Speicherplatz,
- einigen lokalen Sprachmodellen,
- Zugang zu verschiedenen externen Modellen,
- einer Sammlung guter Werkzeuge,
- einer vernünftig organisierten Wissensbasis,
- und einer Menge Neugier.

Rechenleistung kann man kaufen, mieten, teilen oder bei Bedarf zuschalten.

Was ich dagegen dauerhaft selbst besitzen und kontrollieren möchte, sind mein Wissen, meine Software, meine Regeln, meine Erfahrungen und meine Entscheidungen.

Die Hardware ist ein Mittel zum Zweck. Nicht der Zweck selbst.

The boring stuff matters

Neue KI-Modelle sind aufregend. Backups, Dokumentationen, Paketarchive und reproduzierbare Installationen eher nicht.

Bis man sie braucht.

Deshalb gehören auch die weniger glamourösen Dinge in dieses Labor:

- lokale Git-Spiegel,
- Sicherung von Issues und Pull Requests,
- lokale Software- und Containerarchive,
- gespeicherte Modellgewichte,
- dokumentierte Schnittstellen,
- wiederherstellbare Entwicklungsumgebungen,
- automatisierte Tests,
- verständliche Architekturentscheidungen.

Ein KI-System, das sich nach einem Ausfall nicht wiederherstellen lässt, ist vielleicht eine beeindruckende Demo. Aber keine besonders gute Infrastruktur.

Vier Betriebszustände statt Alles oder Nichts

Ich möchte nicht versuchen, sämtliche global verfügbaren KI-Ressourcen lokal nachzubauen. Das wäre wirtschaftlich fragwürdig und technisch vermutlich ein endloses Unterfangen.

Stattdessen interessiert mich das Prinzip der Graceful Degradation.

Betriebszustand| Was passiert?
Everything is fine| Ich nutze die besten verfügbaren Ressourcen weltweit.
Something is broken| Einzelne Anbieter werden durch Alternativen ersetzt.
The world gets complicated| Ich arbeite mit regional verfügbaren Diensten und eigener Infrastruktur weiter.
Hello, offline world| Lokale Modelle, lokale Daten und lokale Entwicklungswerkzeuge übernehmen.

Nicht jede Funktion muss unter allen Bedingungen verfügbar sein.

Aber es sollte keinen einzelnen Schalter geben, den jemand umlegen kann und der meine gesamte digitale Arbeitsfähigkeit beendet.

Meet the agents

Ein wesentlicher Teil meiner aktuellen Arbeit besteht darin, spezialisierte KI-Agenten miteinander arbeiten zu lassen.

Softwareentwickler, Architekten, Designer, Reviewer, Rechercheure und andere Spezialisten.

Mich interessiert dabei nicht nur, wie viel Code ein Agent produzieren kann.

Mich interessiert vielmehr:

- Wie gut versteht ein Agent das eigentliche Problem?
- Erkennt er Widersprüche in bestehenden Entscheidungen?
- Kann er seine eigenen Annahmen hinterfragen?
- Wann neigt er dazu, unnötige Komplexität zu erzeugen?
- Wie unterscheiden sich verschiedene Modelle bei derselben Aufgabe?
- Wie viel Kontext benötigt ein Agent wirklich?
- Wie organisiert man Zusammenarbeit, ohne ein digitales Bürokratiemonster zu erschaffen?

Mehr Agenten bedeuten schließlich nicht automatisch mehr Intelligenz.

Manchmal bedeuten sie einfach mehr Meetings. Nur diesmal in Form von Markdown-Dateien.

Models come and go. Knowledge should stay.

Heute ist ein bestimmtes Modell besonders gut. Morgen erscheint ein anderes.

Ich möchte deshalb möglichst wenig Wissen dauerhaft an ein bestimmtes Modell oder einen bestimmten Anbieter binden.

Architekturregeln, Designentscheidungen, Datenverträge, Erfahrungen, Prompts, Skills und Dokumentationen sollen unabhängig von den Modellen existieren, die gerade damit arbeiten.

Idealerweise kann ich einem neuen Agenten ein bestehendes Projekt übergeben, ohne ihm erst die vergangenen sechs Monate erklären zu müssen.

Das ist für mich eine der interessantesten Herausforderungen überhaupt: Wie lässt sich Wissen so organisieren, dass Menschen und unterschiedliche KI-Systeme langfristig gemeinsam damit arbeiten können?

RAG, MCP, strukturierte Dokumentationen und Git sind mögliche Bausteine dafür.

Keine davon ist eine Religion. Keine davon ist automatisch die beste Lösung.

Das Labor ist ein Labor

Es geht hier nicht darum, möglichst schnell ein fertiges Produkt zu veröffentlichen.

Ich möchte Dinge ausprobieren.

Dasselbe Problem mit unterschiedlichen Modellen bearbeiten. Agenten miteinander diskutieren lassen. Lokale Modelle gegen kommerzielle Modelle antreten lassen. Infrastruktur abschalten und schauen, was noch funktioniert.

Manche Experimente werden erfolgreich sein. Andere werden zeigen, dass eine vermeintlich gute Idee gar nicht so gut war.

Beides ist wertvoll.

Mögliche Themen sind:

- Multi-Agenten-Systeme
- Lokale und externe Sprachmodelle
- Agentenübergreifendes Gedächtnis
- Modellunabhängiges Wissensmanagement
- Automatisierte Softwareentwicklung
- MCP und offene Schnittstellen
- RAG und semantische Suche
- Lokale Bild-, Audio- und Videoanalyse
- Modell-Routing und Kostenoptimierung
- Offline-Entwicklungsumgebungen
- Infrastruktur- und Ausfallexperimente

Dabei interessieren mich reale Aufgaben mehr als abstrakte Benchmarks.

Ob ein Modell irgendeinen standardisierten Test mit 92 oder 94 Prozent besteht, ist für mich weniger relevant als die Frage, ob es einen architektonischen Fehler in meinem eigenen Softwareprojekt erkennt.

A few rules for myself

Keep it simple.
Komplexität muss einen erkennbaren Nutzen haben.

Question everything.
Auch etablierte Architekturentscheidungen dürfen hinterfragt werden.

Prefer possibilities over dogmas.
Eine heute verworfene Lösung kann morgen sinnvoll sein.

Don't reinvent everything.
Es gibt bereits erstaunlich viele gute Werkzeuge.

Measure before optimizing.
Nicht jedes vermutete Problem ist tatsächlich eines.

Own your knowledge.
Modelle sind austauschbar. Erfahrungen sollten erhalten bleiben.

Test your backups.
Hoffnung ist kein Wiederherstellungskonzept.

Stay economically reasonable.
Eine technisch elegante Lösung kann wirtschaftlich unsinnig sein.

Keep humans in charge.
KI soll meinen Möglichkeitsraum erweitern, nicht meine Entscheidungen ersetzen.

Never stop learning.
Wer glaubt, die endgültige Architektur gefunden zu haben, hat vermutlich gerade aufgehört, interessante Fragen zu stellen.

Über mich

Ich komme ursprünglich aus dem kaufmännischen Bereich und beschäftige mich seit vielen Jahren mit IT, Infrastruktur und technischen Systemen.

Mich interessieren nicht nur Technologien, sondern auch ihre wirtschaftlichen Zusammenhänge, ihre Geschichte und die Denkweisen, aus denen sie entstehen.

Ich entwickle unter anderem Systeme für Sport-Liveproduktionen, automatisierte Bildregie, Broadcast-Grafiken und die Verarbeitung von Wettkampfdaten.

Dabei bewege ich mich regelmäßig zwischen sehr unterschiedlichen Welten: Softwareentwicklung, Netzwerktechnik, Gestaltung, Medienproduktion und Wirtschaftlichkeit.

Eine Frage taucht dabei immer wieder auf:

Wie kann ich mit überschaubaren Ressourcen Dinge ermöglichen, für die normalerweise erheblich mehr Ressourcen benötigt werden?

Genau diese Frage stellt sich auch bei künstlicher Intelligenz.

Ich möchte nicht unbedingt den leistungsfähigsten Rechner besitzen. Ich möchte verstehen, wie sich die verfügbaren Möglichkeiten am sinnvollsten kombinieren lassen.

Warum öffentlich?

Weil ich glaube, dass interessante Erkenntnisse häufig an den Schnittstellen unterschiedlicher Erfahrungen entstehen.

Dieses Repository soll nicht nur erfolgreiche Lösungen dokumentieren, sondern auch Überlegungen, offene Fragen, Irrwege und verworfene Ideen.

Vielleicht findet jemand darin einen nützlichen Gedanken. Vielleicht stellt jemand eine bessere Frage. Vielleicht zeigt mir jemand, warum eine meiner Annahmen falsch ist.

Alles drei wäre ein Gewinn.

Work in progress. Probably forever.

Dieses Labor hat keinen endgültigen Zielzustand.

Technologien verändern sich. Modelle verändern sich. Wirtschaftliche Rahmenbedingungen verändern sich. Und hoffentlich verändert sich auch mein eigenes Verständnis davon, was möglich und sinnvoll ist.

Die Architektur soll sich deshalb weiterentwickeln dürfen.

Was heute eine gute Entscheidung ist, muss morgen keine gute Entscheidung mehr sein.

---

The goal is not to own the world's intelligence.

The goal is to remain capable of using it without losing the ability to think and act independently.