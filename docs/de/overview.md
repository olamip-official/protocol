# OLAMIP-Überblick

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Open Language‑Aligned Machine‑Interpretable Protocol

OLAMIP ist ein offener Standard, der es Websites ermöglicht, klar und gezielt mit KI-Systemen zu kommunizieren. Anstatt Large Language Models (LLMs) zu zwingen, die Bedeutung aus überladenem HTML, CSS und JavaScript zu erraten, bietet OLAMIP eine saubere, strukturierte und maschineninterpretierbare Darstellung der wichtigsten Inhalte Ihrer Website.

Dieses Dokument bietet eine übergeordnete Einführung in den Zweck, die Philosophie, das Dateiformat und das Aktualisierungsmodell von OLAMIP.

---

## 1. Warum OLAMIP entwickelt wurde

Moderne Websites sind für Browser gebaut, nicht für KI. Infolgedessen haben LLMs Schwierigkeiten mit:

* Layout-lastigem HTML
* Per JavaScript gerenderten Inhalten
* Navigationsmenüs, Werbung und Textbausteinen (Boilerplate)
* Doppelten oder irrelevanten Seiten

LLMs crawlen Ihre Website *bereits*, missverstehen sie jedoch häufig. OLAMIP löst dieses Problem, indem es KI-Systemen genau das gibt, was sie benötigen:

* Eine schlanke JSON-Datei (`/olamip.json`)
* Saubere, von Menschen kuratierte Zusammenfassungen
* Strukturierte Metadaten
* Kanonische URLs
* Eine klare Hierarchie aus Abschnitten, Unterabschnitten und Einträgen

Durch die Einführung von OLAMIP übernehmen Sie die Kontrolle darüber, wie KI Ihre Inhalte versteht und darstellt.

---

## 2. Kernphilosophie: Menschenfreundlich + Maschinenfreundlich

OLAMIP ist als Kommunikationsbrücke zwischen Menschen und KI konzipiert. Jeder Teil des Protokolls muss sein:

| Prinzip | Menschenfreundlich | Maschinenfreundlich |
| --- | --- | --- |
| Dateiformat | Einfach zu schreiben und zu validieren | Striktes, vorhersagbares JSON |
| Feldnamen | Intuitiv und selbsterklärend | Kleingeschrieben, schemakonform |
| Zusammenfassungen | Klare, markenkonforme Sprache | Prägnant, sachlich, semantisch reichhaltig |
| Prioritätssystem | Einfache Labels (`"high"`, `"medium"`, `"low"`) | Auf Ranking-Gewichtungen abbildbar |
| Dokumentation | Leicht verständliche Anleitungen | JSON-Schemas, Validierungsregeln |
| Tooling | Generatoren, CMS-Plugins | CLI-Tools, Parser, Test-Suites |

* **Für Menschen:** OLAMIP muss ohne tiefgehende technische Kenntnisse leicht zu übernehmen sein.
* **Für Maschinen:** OLAMIP muss strukturiert, vorhersagbar und eindeutig sein.

---

## 3. Die OLAMIP-Datei (`/olamip.json`)

Eine OLAMIP-Datei ist ein strukturiertes JSON-Dokument, das unter folgender Adresse gehostet wird:

`https://yourdomain.com/olamip.json`

Sie enthält:

* `protocol` — muss `"OLAMIP"` sein
* `version` — Protokollversion
* `identity` — wer Sie sind
* `content` — die strukturierte Hierarchie Ihrer Website
* `metadata` — Sprache, letzte Aktualisierung und andere globale Felder

### 3.1 Entdeckungs-Tags (Discovery Tags)

Um sicherzustellen, dass KI-Systeme Ihre OLAMIP-Datei zuverlässig finden können, binden Sie beide Tags ein:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Die Verwendung beider Tags sorgt für Redundanz, Kompatibilität und Zukunftssicherheit.

---

## 4. Dateistruktur

### 4.1 Identitätsobjekt (`identity`)

Beschreibt die Website oder Organisation:

* `name` — erforderlich
* `type` — erforderlich
* `canonical_description` — erforderlich
* `canonical_context` — erforderlich
* `temporal_scope` — optional
* `tags` — optional

#### 4.1.1 Kanonisches Kontextobjekt (`canonical_context`)

Definiert das Thema der Website, den redaktionellen Zweck, die Autoritätsstufe, die Zielgruppe und Inhaltsausschlüsse.

* `statement` — erforderlich
* `epistemic_status` — erforderlich
* `intended_audience` — erforderlich
* `exclusions` — erforderlich

### 4.2 Inhaltsobjekt (`content`)

Enthält:

* Ein `overview` (Überblick)
* `sections` (Abschnitte)
* Optionale `subsections` (Unterabschnitte)
* `entries` (die granularsten Inhaltseinheiten)

Dies unterstützt eine unbegrenzte Verschachtelungstiefe.

### 4.3 Abschnitte (`sections`)

Ein Abschnitt gruppiert zusammengehörige Inhalte. Erforderliche Felder sind:

* `title`
* `summary`
* `url`
* `section_type`

Optionale Felder sind:

* `policy` (`"allow"` oder `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Richtlinienvererbung (Policy Inheritance):**\
Falls weggelassen, wird die Richtlinie von übergeordneten Knoten geerbt. Der Standardwert ist `"allow"`.

### 4.4 Einträge (`entries`)

Einträge repräsentieren einzelne Inhaltselemente wie:

* Blogartikel
* Nachrichtenmeldungen
* Produkte
* Dokumentationsseiten
* Forschungsarbeiten
* Medienelemente

Erforderliche Felder:

* `title`
* `summary`
* `url`
* `content_type`

Optionale Felder:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

URLs sind erforderlich, weil sie Inhalte eindeutig identifizieren und es KI-Systemen ermöglichen, Seiten zu verifizieren, zu deduplizieren und querzuverweisen.

---

## 5. Metadaten und Sprachunterstützung

Das Metadatenobjekt (`metadata`) kann Folgendes enthalten:

```json
{
  "last_updated": "2026-01-21",
  "language": "de",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Mehrsprachige Unterstützung

Die Sprache kann definiert werden auf:

* Dateiebene
* Abschnittsebene
* Eintragsebene

Verwenden Sie BCP‑47-Sprachcodes (z. B. `en`, `de`, `es`, `pt-BR`, `zh-CN`).

Dies hilft KI-Systemen dabei:

* Korrekte Tokenizer zu wählen
* Sprachmischungen zu vermeiden
* Die Abrufgenauigkeit (Retrieval Accuracy) zu verbessern
* Halluzinationen zu reduzieren

---

## 6. Tags und Priorität

### 6.1 Tags (`tags`)

Tags liefern schlanke semantische Hinweise. Sie müssen sein:

* Kleingeschrieben
* Einzelwörter
* ASCII-Zeichen
* Mit Bindestrich für mehrwortige Begriffe
* Über alle Einträge hinweg konsistent

Beispiele:

| Konzept | Gültiges Tag |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

Tags helfen KI-Systemen, Inhalte präziser zu gruppieren, zu disambiguieren und abzurufen.

### 6.2 Priorität (`priority`)

Werte:

* `high` — zentrale oder wichtigste Inhalte (Flaggschiff)
* `medium` — Standardwert
* `low` — Nischen- oder veraltete Inhalte

Verwenden Sie `high` sparsam (5–10 % der Einträge).

---

## 7. Delta-Updates (`olamip-delta.json`)

Websites entwickeln sich ständig weiter. OLAMIP unterstützt inkrementelle Aktualisierungen über eine optionale Begleitdatei:

`/olamip-delta.json`

Diese Datei enthält ausschließlich:

* Hinzugefügte Einträge
* Aktualisierte Einträge
* Entfernte URLs

### 7.1 Warum Delta-Updates wichtig sind

* KI-Systeme bleiben aktuell, ohne die gesamte Datei neu verarbeiten zu müssen.
* Große Kataloge bleiben handhabbar.
* Aktualisierungen verbreiten sich schnell.
* Keine verpassten Änderungen.

### 7.2 Rollierendes Delta-Fenster (Empfohlen)

Bewahren Sie alle Deltas der letzten 7–30 Tage in einer einzigen Datei auf.\
KI-Systeme wenden sie chronologisch an, um synchron zu bleiben.

### 7.3 Versionierte Delta-Dateien (Alternative)

Veröffentlichen Sie separate Dateien:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Ideal für Websites mit hohem Volumen (Nachrichten, E-Commerce, Dokumentation).

### 7.4 Entdeckung

Nur die OLAMIP-Hauptdatei benötigt die `<link>`- und `<meta>`-Tags.\
KI-Systeme suchen automatisch im selben Verzeichnis nach Delta-Dateien.

---

## 8. OLAMIP vs. traditionelle Sitemaps

* XML-Sitemap: „Hier sind meine Seiten.“
* OLAMIP: „Hier ist, was meine Website bedeutet.“

Sitemaps listen URLs auf.\
OLAMIP bietet:

* Zusammenfassungen
* Inhaltstypen
* Abschnittshierarchie
* Tags
* Metadaten
* Prioritäten
* Ingestionsrichtlinien

Zusammen mit schema.org gibt OLAMIP KI-Systemen ein vollständiges, von Menschen kuratiertes Verständnis Ihrer Website.

---

## 9. Häufig gestellte Fragen (Zusammenfassung)

### Gibt OLAMIP private Informationen preis?

Nein. Es fasst nur öffentlich zugängliche Inhalte zusammen.

### Können Wettbewerber meine OLAMIP-Datei nutzen?

Nicht mehr, als sie Ihre öffentlichen Seiten ohnehin schon nutzen.

### Wie groß darf eine OLAMIP-Datei sein?

1–10 MB sind typisch.\
Selbst über 3.000 Einträge sind normal und sicher.

### Wie oft sollte ich sie aktualisieren?

Immer wenn sich Inhalte ändern — behandeln Sie sie wie eine Sitemap für KI.

### Muss ich die Hauptdatei aktualisieren, wenn ich Deltas verwende?

Ja. `olamip.json` ist immer der maßgebliche Snapshot.

### Werden LLMs dies tatsächlich lesen?

Ja — das ist der Zweck des Protokolls.\
Sie können es testen mit:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Zusammenfassung

OLAMIP verwandelt Ihre Website in eine maschineninterpretierbare Wissenskarte:

* `olamip.json` — Ihr vollständiger, strukturierter Snapshot
* `olamip-delta.json` — Ihr inkrementelles Änderungsprotokoll
* Abschnitte, Unterabschnitte, Einträge — eine klare Hierarchie
* Zusammenfassungen, Tags, Prioritäten — von Menschen kuratierte Bedeutung
* Entdeckungs-Tags — zuverlässige Ingestion
* Mehrsprachige Unterstützung — globale Einsatzbereitschaft

Durch die Einführung von OLAMIP stellen Sie sicher, dass KI-Systeme Ihre Inhalte so verstehen, wie Sie es beabsichtigen — präzise, konsistent und in großem Maßstab.