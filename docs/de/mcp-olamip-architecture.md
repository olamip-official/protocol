# Architektonische Integration der MCP- und OLAMIP-Protokolle für die KI-bereite Bereitstellung von Webinhalten

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Einführung

Moderne KI-Systeme profitieren von einer strukturierten, maschinenlesbaren Bereitstellung von Inhalten, anstatt sich nur auf blindes Crawling, heuristisches Scraping oder eine Ad-hoc-HTML-Interpretation zu verlassen. In dieser Architektur arbeiten **OLAMIP** und **MCP** zusammen, um eine deterministischere Content-Pipeline bereitzustellen.

* **OLAMIP / OLAMIP-DELTA:** Eine semantische, hierarchische Darstellung von Website-Inhalten sowie inkrementelle Updates.
* **MCP (Model Context Protocol):** Ein standardisiertes Protokoll zur Bereitstellung von Tools, Ressourcen und Prompts für KI-Clients über strukturierte Schnittstellen.

Gemeinsam unterstützen sie eine Pipeline mit hoher Signalqualität:

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Dieser Leitfaden beschreibt, wie diese Architektur so implementiert wird, dass sie mit der Semantik von OLAMIP und der aktuellen Rolle von MCP als Integrationsprotokoll übereinstimmt.

---

## 2. OLAMIP: Die semantische Snapshot-Ebene

OLAMIP (`olamip.json`) ist die maßgebliche, maschineninterpretierbare Darstellung der Inhaltsstruktur und Metadaten einer Website. Es ist darauf ausgelegt, eine stabile semantische Ebene bereitzustellen, die KI-Systeme für die Erfassung (Ingestion), Navigation und Verankerung (Grounding) nutzen können.

### 2.1 Dateierkennung (Discovery)

Herausgeber sollten OLAMIP mithilfe doppelter Erkennungssignale bereitstellen:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Diese Signale erleichtern es Crawlern, Validatoren und KI-Systemen, die Datei konsistent zu finden.

### 2.2 Grundlegende Dateistruktur

Eine OLAMIP-Datei ist ein gültiges UTF-8-JSON-Dokument mit:

* `protocol`: Muss `"OLAMIP"` sein.
* `version`: Protokollversion, z. B. `"1.0.0"`.
* `identity`: Identität der Website oder Organisation.
* `content`: Übersicht, Abschnitte, Unterabschnitte und Einträge.
* `metadata`: Metadaten auf Dateiebene wie Sprache und Aktualisierungsdatum.

### 2.3 Identitätsobjekt (`identity`)

Das `identity`-Objekt definiert die Website oder Organisation, die durch die OLAMIP-Datei repräsentiert wird.

* `name`: Erforderlich.
* `type`: Erforderlich.
* `canonical_description`: Erforderlich.
* `canonical_context`: Erforderlich.
* `temporal_scope`: Optional.
* `tags`: Optional.

#### 2.3.1 Kanonisches Kontextobjekt (`canonical_context`)

Das `canonical_context`-Objekt definiert das Thema der Website, den redaktionellen Zweck, den Autoritätsgrad, die Zielgruppe und Inhaltsausschlüsse, um großen Sprachmodellen (LLMs) zu helfen, den Gesamtumfang und die Vertrauenswürdigkeit zu interpretieren.

Das `canonical_context`-Objekt enthält:

* `statement`: Erforderlich.
* `epistemic_status`: Erforderlich.
* `intended_audience`: Erforderlich.
* `exclusions`: Erforderlich.

### 2.4 Inhaltsobjekt (`content`)

Das `content`-Objekt enthält:

* `overview`
* `sections`
* verschachtelte `subsections`
* Blatt-`entries` (Leaf entries)

Dies unterstützt mehrstufige Hierarchien.

### 2.5 Abschnittsobjekt (`Section`)

Ein Abschnitt repräsentiert eine größere Gruppierung von Inhalten, wie z. B. eine Blog-Kategorie, eine Dokumentationskategorie, eine Produktkollektion oder eine Projektgruppe.

**Erforderliche Felder:**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Optionale Felder:**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**Zulässige `section_type`-Werte umfassen:**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Eintragsobjekt (`Entry`)

Ein Eintrag ist die kleinste Inhaltseinheit in OLAMIP.

**Erforderliche Felder:**

* `title`
* `summary`
* `url`
* `content_type`

**Optionale Felder:**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**Zulässige `content_type`-Werte umfassen:**

* `page`
* `landing_page`
* `legal_page`
* `blog_article`
* `news_article`
* `product`
* `service`
* `doc_page`
* `research_paper`
* `dataset`
* `project`
* `media_item`
* `resource`

### 2.7 URL-Regeln

Das Feld `url` ist der kanonische Identifikator für jeden Abschnitt oder Eintrag.

* Es muss absolut sein.
* Es muss stabil sein.
* Es muss für die Deduplizierung und den Abruf verwendet werden.
* Es sollte auf den tatsächlichen Speicherort des Inhalts verweisen.

### 2.8 Richtlinienvererbung (`policy`)

Das Feld `policy` steuert, ob KI-Systeme einen Abschnitt, Unterabschnitt oder Eintrag erfassen (ingest) dürfen.

* **Gültige Werte:** `allow`, `forbid`
* **Standardverhalten:** Wenn nirgendwo in der Vorgängerkette (Ancestor Chain) eine Richtlinie festgelegt ist, lautet die effektive Richtlinie `allow`.
* Richtlinien werden innerhalb der Hierarchie nach unten vererbt.
* `forbid` ist ein striktes Verbot der Erfassung.
* `allow` erlaubt die Erfassung des repräsentierten Knotens.

### 2.9 Arrays und mehrwertige Felder

Jedes Feld, das mehrere Werte enthält, muss als JSON-Array dargestellt werden.

**Beispiele hierfür sind:**

* `tags`
* benutzerdefinierte Listen innerhalb von `metadata`

**Array-Regeln:**

* Verwenden Sie eckige Klammern (`[]`).
* Verwenden Sie kommagetrennte Werte.
* Jedes Element muss eine eigenständige Zeichenfolge (String) sein.
* Behalten Sie die Reihenfolge bei, wenn die Reihenfolge eine semantische Bedeutung hat.

### 2.10 Metadatenobjekt (`metadata`)

Das `metadata`-Objekt auf Dateiebene kann Attribute speichern wie:

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Beispiel:**

```json
{
  "metadata": {
    "last_updated": "2026-01-21",
    "language": "en",
    "source_url": "https://www.yourwebsite.com/",
    "copyright": "© year Copyright Holder"
  }
}
```

### 2.11 Mehrsprachige Unterstützung

Die Sprache kann auf Datei-, Abschnitts- oder Eintragsebene definiert werden.

Verwenden Sie **BCP-47**-Codes wie:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Richtlinien:**

* Passen Sie Tags an die Sprache des Eintrags an, es sei denn, der Begriff ist global standardisiert.
* Vermeiden Sie das Mischen von Sprachen in einem einzelnen Tag.
* Nutzen Sie Sprach-Metadaten, um den Abruf, die Übersetzung und das sprachübergreifende Denken (Cross-Language Reasoning) zu verbessern.

### 2.12 Tags (`tags`)

Tags liefern kompakte semantische Signale, die KI-Systemen helfen, verwandte Inhalte zu clustern, ähnliche Themen zu unterscheiden und die Abrufgenauigkeit zu verbessern.

**Regeln:**

* Kleinschreibung (Lowercase).
* Single-Token-Format.
* Nur ASCII-Zeichen.
* Bindestriche (`-`) für mehrteilige Begriffe erlaubt.
* Keine Leerzeichen.
* Keine Satzzeichen außer Bindestrichen.
* Kein `camelCase`.
* Kein `snake_case`.

**Best Practices:**

* Verwenden Sie typischerweise 3–7 Tags pro Eintrag.
* Bevorzugen Sie stabile, domänenspezifische Konzepte.
* Vermeiden Sie die Duplizierung von Hierarchieinformationen.
* Vermeiden Sie übermäßiges Tagging.
* Behandeln Sie Tags als Metadaten, nicht als Marketing-Keywords.

**Anti-Patterns:**

* Leerzeichen.
* Unterstriche (`_`).
* CamelCase.
* Aneinanderkettung (Concatenation).
* Übermäßige Anzahl an Tags.
* Tags, die Titel duplizieren.
* Tags, die sich gegenseitig duplizieren.

### 2.13 Priorität (`priority`)

Das Feld `priority` ist ein kategorisches Bedeutungssignal.

**Zulässige Werte:**

* `high`
* `medium`
* `low`

**Leitfaden:**

* `high` für Flaggschiff- oder geschäftskritische Inhalte.
* `medium` als Standard für die meisten Inhalte.
* `low` für Nischen-, veraltete oder Legacy-Inhalte.
* Halten Sie `high` selten, damit das Signal aussagekräftig bleibt.

### 2.14 Validierungsregeln

OLAMIP-Dateien müssen gültiges JSON sein und strengen strukturellen Regeln folgen.

* Erforderliche Felder müssen vorhanden sein.
* URLs müssen kanonisch und absolut sein.
* Zusammenfassungen sollten prägnant bleiben, idealerweise unter 500 Zeichen.
* Unterabschnitte müssen dem `Section`-Schema folgen.
* Unbekannte Felder können von Parsern aus Gründen der Vorwärtskompatibilität ignoriert werden, während Herausgeber gegen das neueste Schema validieren sollten.

### 2.15 Semantische Ausrichtung

OLAMIP ergänzt `schema.org` und JSON-LD.

* `schema.org` beschreibt, *was* eine Seite ist.
* OLAMIP erklärt, *warum* sie wichtig ist und *wie* LLMs sie interpretieren sollten.
* Die Verwendung beider bietet eine stärkere Schicht strukturierter Daten für KI-Systeme.

---

## 3. OLAMIP-DELTA: Die inkrementelle Update-Ebene

OLAMIP-DELTA (`olamip-delta.json`) ist eine optionale Begleitdatei, die nur Änderungen seit der letzten Aktualisierung enthält. Sie ermöglicht es KI-Systemen, ihren Index zu aktualisieren, ohne den vollständigen OLAMIP-Snapshot erneut zu verarbeiten.

### 3.1 Zweck von Deltas

Delta-Dateien helfen KI-Systemen, mit Live-Änderungen auf Websites synchron zu bleiben, wie z. B.:

* Neue Seiten.
* Überarbeitete Seiten.
* Zurückgezogene/entfernte Seiten.
* Neue Abschnitte oder Unterabschnitte.
* Strukturelle Änderungen in der Hierarchie.

### 3.2 Delta-Operationen

**Unterstützte Operationen:**

* `added`
* `updated`
* `removed`

**Regeln:**

* `added`-Elemente sind vollständige OLAMIP-Objekte für den jeweiligen Typ.
* `updated`-Elemente können partiell oder vollständig sein.
* `removed`-Elemente enthalten nur `url`.
* `url` muss kanonisch und absolut sein.
* Keine URL darf mehr als einmal im selben Delta-Objekt vorkommen.

### 3.3 Delta-Struktur

Ein einheitliches Delta-Objekt sollte alle drei Arrays enthalten, auch wenn sie leer sind:

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Regeln auf Dateiebene

Für OLAMIP-DELTA-Dateien gilt:

* `protocol` muss `"OLAMIP-DELTA"` sein.
* `version` muss dem dokumentierten Versionierungsschema folgen.
* `window_days` muss, falls vorhanden, eine positive Ganzzahl sein.
* `deltas` darf nicht leer sein.
* Jedes Delta-Objekt muss ein ISO-8601-Datum enthalten.
* Delta-Objekte sollten aufsteigend nach Datum sortiert sein.

### 3.5 Rollierendes Fenster (Rolling window)

Ein rollierendes Fenster bewahrt aktuelle Änderungen für einen festgelegten Zeitraum auf, üblicherweise 7–30 Tage.

**Warum es hilft:**

* Es verringert das Risiko verpasster Updates.
* Es macht eine verzögerte Erfassung sicherer.
* Es verhindert, dass Delta-Dateien unbegrenzt anwachsen.

**Typische Richtwerte:**

* Tägliche Updates: 7 Tage.
* Wöchentliche Updates: 14–30 Tage.
* Monatliche Updates: 30–60 Tage.
* Websites mit hohem Aufkommen: mindestens 30 Tage.

### 3.6 Versionierte Delta-Dateien

Versionierte Deltas speichern einen Tag pro Datei anstelle eines rollierenden Fensters.

**Beispiel:**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Dies eignet sich gut für:

* Nachrichten-Websites.
* Große Kataloge.
* Häufig aktualisierte Dokumentationen.

### 3.7 Erkennung (Discovery)

Im OLAMIP-Modell wird `olamip.json` zuerst über die Standard-Erkennungs-Tags gefunden, und `olamip-delta.json` kann im selben Verzeichnis oder über eine vereinbarte Namenskonvention gefunden werden.

Ein sicherer Implementierungsansatz ist:

1. Zuerst `olamip.json` erkennen.
2. Dasselbe Verzeichnis auf Delta-Dateien prüfen.
3. Rollierende oder versionierte Deltas entsprechend der gewählten Paketierungsstrategie der Website anwenden.

### 3.8 Beziehung zum Basis-Snapshot

* `olamip.json` ist der maßgebliche vollständige Snapshot.
* `olamip-delta.json` ist das inkrementelle Änderungsprotokoll.
* Deltas sind kein Ersatz für den vollständigen Snapshot.

### 3.9 Abschnitts- und Unterabschnitts-Deltas

Das Delta-Protokoll gilt sowohl für Abschnitte und Unterabschnitte als auch für Einträge.

**Beispiele:**

* `added` für neue Abschnitte oder Unterabschnitte.
* `updated` für umbenannte oder überarbeitete Abschnitte oder Unterabschnitte.
* `removed` für entfernte Abschnitte oder Unterabschnitte.

**Für Hinzufügungen auf Abschnittsebene:**

* Fügen Sie ein vollständiges Abschnittsobjekt bei.
* Verwenden Sie eine kanonische absolute URL.
* Verwenden Sie den korrekten `section_type`.

**Für Aktualisierungen:**

* Fügen Sie `url` bei.
* Fügen Sie nur die geänderten Felder oder das vollständige Objekt bei.

**Für Entfernungen:**

* Fügen Sie nur `url` bei.

### 3.10 Best Practices

* Verknüpfen Sie die Delta-Generierung mit CMS- oder Deployment-Ereignissen.
* Aktualisieren Sie Deltas immer, wenn sich Inhalte ändern.
* Halten Sie Zeitstempel genau.
* Pflegen Sie eine aktuelle vollständige `olamip.json`.
* Verwenden Sie stabile kanonische URLs.

---

## 4. MCP: Die Agenten-Integrationsschicht

MCP ist ein standardisiertes Protokoll zur Bereitstellung von Tools, Ressourcen und Prompts für KI-Clients. Es ist umfassender als ein reiner Abruf (Retrieval), sollte aber dennoch als Integrationsprotokoll und nicht als Allzweck-Agenten-Laufzeitumgebung (Runtime) beschrieben werden.

MCP unterstützt typischerweise:

* Fähigkeitserkennung (Capability Discovery).
* Strukturierte Tool-Schemas.
* Strukturierte Ausgaben.
* Anfrage/Antwort-Interaktion auf Transportebene.
* Durch den Transport unterstütztes Streaming oder Fortschrittsupdates, wo zutreffend.
* Ressourcen und Prompts neben Tools.

Aktuelle MCP-Quellen weisen zudem auf eine zustandslosere (stateless) Ausrichtung in der Revision `2026-07-28` hin, bei der Sitzungen (Sessions) und Initialisierung aus dem Protokollkern entfernt wurden.

---

## 5. MCP-Tool-Architektur für OLAMIP

### 5.1 Empfohlenes Tool-Set

| Tool | Zweck |
| :--- | :--- |
| `get_olamip_snapshot` | Abrufen eines vollständigen Snapshots oder eines unterstützten partiellen Snapshots. |
| `get_partial_snapshot` | Abrufen bestimmter Abschnitte, Einträge oder Metadaten. |
| `get_olamip_delta` | Abrufen der neuesten Delta-Datei. |
| `get_delta_since` | Abrufen von Aktualisierungen seit einem bestimmten Zeitstempel. |
| `list_sections` | Auflisten der OLAMIP-Hierarchie. |
| `get_entry` | Abrufen eines Eintrags anhand der kanonischen URL. |
| `resolve_url` | Abrufen des HTML oder des kanonischen Dokuments für das Grounding. |
| `get_metadata_only` | Rückgabe leichtgewichtiger Erfassungs-Metadaten. |
| `subscribe_deltas` | Optionaler, vom Server implementierter benutzerdefinierter Update-Workflow. |

### 5.2 Anforderungen an Tool-Schemas

Jedes Tool sollte definieren:

* Eingabeschema (Input Schema).
* Ausgabeschema (Output Schema).
* Fehlerschema (Error Schema).
* Schemaversion.
* Streaming-Unterstützung, falls zutreffend.

### 5.3 Fähigkeitserkennung (Capability Discovery)

Beschreiben Sie die MCP-Fähigkeitsbehandlung als Erkennung und Funktionsauswahl.

Ein Client kann abfragen, ob der Server Folgendes unterstützt:

* Streaming oder Fortschrittsbenachrichtigungen.
* Abruf partieller Snapshots.
* Delta-Abruf nach Zeitstempel.
* Bestimmte Schemaversionen.

Der Server sollte nur die Fähigkeiten offenlegen, die er tatsächlich unterstützt.

---

## 6. Implementierung eines MCP-Servers für OLAMIP

### 6.1 Implementierungslebenszyklus

1. Tools definieren.
2. Handler implementieren.
3. Schemas und unterstützte Fähigkeiten deklarieren.
4. Tools beim Server registrieren.
5. Den MCP-Server bereitstellen (deployen).
6. Den Client verbinden lassen.
7. Den Client die Fähigkeiten erkennen lassen.
8. Tools zur Nutzung freigeben.

### 6.2 Verantwortlichkeiten der Handler

Jeder Handler sollte:

* Eingaben validieren.
* Schema-validierte Ausgaben zurückgeben.
* Strukturierte Fehler liefern.
* Unterstützte Fähigkeits-Flags respektieren.
* Bei Bedarf einen partiellen Abruf unterstützen.
* Streaming nur dort unterstützen, wo der Transport und die Server-Implementierung es zulassen.

### 6.3 Bereitstellungsoptionen

Mögliche Bereitstellungsziele:

* Cloud-VM.
* Containerisierter Microservice.
* CMS-Backend.
* Unternehmensnetzwerk-Dienst.
* Edge-seitige Integration.

Solange der Client den Server erreichen kann und der gewählte Transport unterstützt wird, können die Tools erkannt und genutzt werden.

---

## 7. Wie KI-Systeme MCP + OLAMIP nutzen

### 7.1 Initiale Synchronisierung

1. Der Client erkennt die unterstützten Fähigkeiten.
2. Er ruft einen vollständigen oder partiellen OLAMIP-Snapshot ab.
3. Er erstellt einen lokalen semantischen Index.
4. Er speichert den Snapshot für die spätere Verwendung im Cache.

### 7.2 Inkrementelle Synchronisierung

1. Der Client ruft Deltas seit dem letzten bekannten Zeitstempel ab, falls unterstützt.
2. Oder er fragt regelmäßig die neueste Delta-Datei ab (Polling).
3. Er wendet die Aktualisierungen in chronologischer Reihenfolge an.

### 7.3 Inhaltsabruf

1. Der Client ruft über `resolve_url` das vollständige HTML oder kanonische Inhalte ab, wenn ein tieferes Grounding erforderlich ist.
2. Er kann nur partielle Inhalte anfordern, wenn der Server diese Option bereitstellt.
3. Anschließend bettet er den Inhalt ein (Embed), fasst ihn zusammen oder indiziert ihn.

### 7.4 RAG-Integration

* OLAMIP-Zusammenfassungen speisen Embedding- und Retrieval-Pipelines.
* Kanonische URLs liefern das Grounding.
* Tags und Prioritäten helfen beim Ranking.
* Richtlinien steuern, was erfasst werden darf und was nicht.

### 7.5 Kontinuierliche Aktualisierungen

* Delta-Dateien helfen, das System synchron zu halten.
* Eine erneute Verarbeitung kann oft reduziert werden.
* Caching und Aktualitätsprüfungen können Bandbreite und Rechenleistung sparen.

---

## 8. Best Practices für Webmaster

### 8.1 OLAMIP-Qualität

* Sauberes, validiertes JSON pflegen.
* Zusammenfassungen prägnant halten.
* Kanonische URLs konsistent verwenden.
* Tags normalisieren.
* BCP-47-Sprachcodes verwenden.

### 8.2 Delta-Verwaltung

* Delta-Generierung automatisieren.
* Bei Bedarf den Delta-Abruf nach Zeitstempel unterstützen.
* Rollierende Fenster verwenden, wenn betriebliche Einfachheit wichtig ist.
* Entfernungsregeln deterministisch halten.

### 8.3 Best Practices für MCP-Server

* Beschreibende Tool-Namen verwenden.
* Schemaversionen explizit deklarieren.
* Strukturierte Fehler zurückgeben.
* Streaming nur dort unterstützen, wo es sinnvoll und unterstützt ist.
* Endpunkte für partielle Snapshots anbieten, wenn es um große Inhaltsmengen geht.
* Für Client-Caching und Aktualitätsvalidierung konzipieren.

### 8.4 Leistung (Performance)

* ETags oder Zeitstempel verwenden, wo angemessen.
* Große Antworten komprimieren.
* Große Übertragungen streamen, wenn Transport und Server dies unterstützen.
* Wenn möglich, inkrementelle Updates gegenüber wiederholten vollständigen Übertragungen bevorzugen.

---

## 9. Architektonische Vorteile

* **Kein blindes Crawling:** Konforme Agenten können strukturierte Schnittstellen statt heuristischer Erkennung nutzen.
* **Kein heuristisches Scraping:** OLAMIP-Zusammenfassungen liefern die Bedeutung direkt.
* **Weniger Mehrdeutigkeit:** Kanonische URLs und Richtlinien reduzieren Interpretationsfehler.
* **Geringeres Halluzinationsrisiko:** Einträge müssen in der strukturierten Quelle vorhanden sein, bevor sie als maßgeblich behandelt werden.
* **Optionales tiefes Grounding:** Vollständiges HTML kann bei Bedarf weiterhin abgerufen werden.
* **Deterministische Erfassung:** KI-Systeme erhalten vorhersagbare, validierte Daten.

---

## 10. Fazit

MCP und OLAMIP können das Fundament einer KI-bereiten Webarchitektur bilden:

* **OLAMIP** liefert die semantische Struktur.
* **OLAMIP-DELTA** liefert inkrementelle Updates.
* **MCP** liefert eine standardisierte Schnittstelle für Tools, Ressourcen, Erkennung und strukturierten Zugriff.

Gemeinsam können sie KI-Systemen helfen, Inhalte zuverlässiger und mit weniger Mehrdeutigkeit zu verstehen, zu indizieren und abzurufen als blindes Crawling allein. Sie beseitigen nicht die Notwendigkeit für Validierung, Aktualisierungslogik oder Fallback-Abrufe, bieten aber ein wesentlich kontrollierteres Erfassungsmodell.