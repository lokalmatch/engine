# LokalMatch

Ein quelloffenes, lokal laufendes Matching für Nachbarschaftshilfe: Es bringt Hilfegesuche und
Hilfsangebote nach ihrer Bedeutung zusammen, ohne dass ein Wort an einen externen KI-Dienst geht.

**Status: Konzept.** Hier liegt noch kein Code. Dieses Repository beschreibt, was LokalMatch
werden soll; die Entwicklung ist für 2027 geplant.

*English summary below.*

## Worum es geht

Wer in einer Nachbarschaftsplattform Hilfe sucht, beschreibt oft sehr Persönliches: Pflege,
Krankheit, Einsamkeit. Damit Gesuch und Angebot zueinanderfinden, werden solche Texte heute
üblicherweise an Cloud-Dienste geschickt. Vereine und Kommunen stehen damit vor der Wahl, sensible
Daten aus der Hand zu geben oder auf brauchbares Matching zu verzichten.

LokalMatch soll der Baustein dazwischen sein: klein, selbst betreibbar, nachvollziehbar.

## Wie es arbeiten soll

1. **Bedeutung erfassen.** Ein kleines, mehrsprachiges Sprachmodell übersetzt jedes Gesuch und
   Angebot in ein Embedding, eine Zahlenfolge, die seine Bedeutung festhält. So findet „Meine
   Mutter braucht donnerstags jemanden“ das Angebot „Ich kann ab und zu jemanden fahren“, obwohl
   kein Wort gleich ist.
2. **Feste Angaben herauslesen.** Ein Erkennungsmodell liest heraus, welche Hilfe gebraucht wird,
   ungefähr wo und welcher Gegenstand; eine Regelbibliothek erkennt Zeitangaben.
3. **Nachvollziehbar vorschlagen.** Offengelegte Regeln rechnen Bedeutung, Zeit und Entfernung
   zusammen. Jeder Vorschlag nennt seine Gründe, zum Beispiel „ähnliche Art der Hilfe,
   donnerstags frei, zwei Kilometer entfernt“.

Vermittelt werden Menschen und ihre Zeit, dazu Material und Räume.

## Datenschutz

- Der Dienst baut keine Verbindung nach außen auf, und das soll sich nachprüfen lassen.
- Auch Embeddings gelten als persönliche Daten, weil sich aus ihnen Text teilweise zurückgewinnen
  lässt. Sie werden vergröbert (quantisiert) und verschlüsselt gespeichert und mit dem Gesuch
  gelöscht.

## Geplante Bausteine

| Schritt | Baustein | Lizenz |
|---|---|---|
| Embeddings | Transformers.js mit `multilingual-e5-small` | MIT |
| Feste Angaben | GLiNER (`gliner_multi-v2.1`) | Apache-2.0 |
| Zeitangaben | `chrono-node` | MIT |
| Speicherung und Suche | PostgreSQL mit pgvector | PostgreSQL-Lizenz |

Es werden keine eigenen Modelle trainiert. Ob jeder Baustein hält, was er verspricht, zeigt der
erste Arbeitsschritt: Auswahl und Messung.

## Geplantes Ergebnis

Version 1.0 als TypeScript-Bibliothek und Docker-Container mit REST-API, eine Anleitung auf Deutsch
und Englisch und ein wiederholbarer Leistungstest auf einem Kleinrechner der 100-Euro-Klasse.

## Verhältnis zu OneFamily.uno

LokalMatch ist ein eigenständiges Projekt mit eigener Schnittstelle für beliebige
Hilfsplattformen. Die Nachbarschaftsplattform [OneFamily.uno](https://onefamily.uno) in Bamberg
ist der erste Testfall.

## Mitmachen

Fragen und Hinweise bitte als Issue in diesem Repository.

## Lizenz

GNU Affero General Public License v3.0 (AGPL-3.0), siehe `LICENSE`.

---

## English summary

LokalMatch is a planned open-source matching engine for neighbourhood help. It pairs help
requests with offers by meaning, runs entirely on your own server, and sends no text to an
external AI service. **Status: concept, no code yet.** Planned for 2027: a TypeScript library and
a Docker container with a REST API, built from open models (multilingual-e5, GLiNER) and rules
that explain every suggestion. Licence: AGPL-3.0.
