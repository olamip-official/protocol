# Dateiformat-Spezifikation (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*Die OLAMIP-Datei ist ein strukturiertes JSON-Dokument, das die wichtigsten Seiten Ihrer Website in einem maschinenlesbaren Format zusammenfasst. Sie hilft KI-Systemen, Ihre Inhalte klar und zielgerichtet zu verstehen, indem sie kanonische Beschreibungen, strukturierte Abschnitte und Metadaten bereitstellt, die LLMs zuverlässig parsen können.*

Die OLAMIP-Datei (`/olamip.json`) ist ein strukturiertes JSON-Dokument, das kuratierte Zusammenfassungen der wichtigsten Seiten Ihrer Website bereitstellt. Sie ist so konzipiert, dass sie von Large Language Models (LLMs) einfach geparst werden kann, sodass diese Ihre Inhalte mit Klarheit, Präzision und Absicht verstehen, priorisieren und nutzen können. Version `2.0.0` ist das aktuelle stabile Release.

---

## Speicherort der Datei (File Location)

*Die OLAMIP-Datei muss im Stammverzeichnis (Root) Ihrer Domain gehostet werden, damit KI-Systeme sie konsistent auffinden können. Die Platzierung unter `https://yourdomain.com/olamip.json` gewährleistet einen vorhersagbaren Zugriff für Crawler, Validatoren und LLM-gestützte Tools.*

Die Datei muss im Stammverzeichnis Ihrer Domain gehostet werden: `https://yourdomain.com/olamip.json`

### Bekanntgabe des Speicherorts der OLAMIP-Datei

*Um sicherzustellen, dass alle KI-Systeme Ihre OLAMIP-Datei zuverlässig finden können, veröffentlichen Sie sowohl ein `<link>`-Tag als auch ein `<meta>`-Tag im `<head>`-Bereich Ihrer Website. Die Verwendung dualer Discovery-Signale maximiert die Kompatibilität, erhöht die Ausfallsicherheit und garantiert, dass Crawler die Datei unabhängig von ihrer bevorzugten Methode finden.*

Um die Akzeptanz zu maximieren und sicherzustellen, dass alle Systeme Ihre OLAMIP-Datei zuverlässig lokalisieren können, empfehle ich, sowohl ein `<link>`-Tag als auch ein `<meta>`-Tag im `<head>`-Bereich Ihrer Website zu veröffentlichen.

#### 1. `<link rel="olamip">` — Primäre Erkennung

* **Standardisierte Praxis:** Crawler und Parser scannen `<link>`-Tags bereits nach Ressourcen wie `canonical`, `sitemap` und `alternate`.
* **Maschinenfreundlich:** Deklariert eine formale Beziehung zwischen der Seite und der OLAMIP-Datei.
* **Interoperabilität:** Fügt sich nahtlos in bestehende Webstandards ein, was es KI-Systemen erleichtert, sie ohne Sonderbehandlung zu übernehmen.

#### 2. `<meta name="olamip-location">` — Fallback-Erkennung

* **Menschenlesbar:** Für Webmaster einfach hinzuzufügen und zu verstehen.
* **Kompatibilität:** Einige Parser und Tools bevorzugen das Scannen von `<meta>`-Tags für Metadaten.
* **Redundanz:** Dient als Backup, falls ein Crawler `rel="olamip"` noch nicht unterstützt.

### Warum beide zusammen stärker sind

*Die Verwendung sowohl eines `<link>`- als auch eines `<meta>`-Tags macht die OLAMIP-Erkennung zukunftssicher. Verschiedene KI-Systeme können unterschiedliche Suchmethoden einsetzen, und duale Signale stellen sicher, dass kein Crawler zurückbleibt. Diese Redundanz erhöht die Zuverlässigkeit und erspart Entwicklern und Webmastern Rätselraten.*

* **Zukunftssicherheit:** Mit wachsender Verbreitung von OLAMIP implementieren verschiedene Systeme die Erkennung möglicherweise unterschiedlich. Die Einbindung beider Tags stellt sicher, dass kein System ausgeschlossen wird.
* **Ausfallsicherheit:** Schlägt eine Methode fehl (z. B. wenn ein Crawler `<link>`-Tags ignoriert), bietet die andere einen Fallback.
* **Einfache Integration:** Entwickler können die Methode wählen, die am besten zu ihrer Pipeline passt, ohne dass Webmaster raten müssen.
* **Vertrauen und Klarheit:** Duale Signale reduzieren Mehrdeutigkeiten und machen explizit deutlich, wo sich die OLAMIP-Datei befindet.

### Best-Practice-Implementierung

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Durch das Einfügen beider Tags garantieren Sie, dass Ihre OLAMIP-Datei von der größtmöglichen Bandbreite an Crawlern, Validatoren und KI-Systemen gefunden wird und Ihre Inhalte immer so gelesen werden, wie Sie es beabsichtigen.

---

## Dateistruktur (File Structure)

*Eine OLAMIP-Datei ist ein UTF-8-JSON-Dokument, das Protokoll-Metadaten, die Website-Identität, strukturierte Inhalte und dateiweite Attribute enthält. Diese standardisierte Struktur stellt sicher, dass KI-Systeme die Datei konsistent parsen und die Hierarchie von Abschnitten, Unterabschnitten und Einträgen verstehen können.*

Die OLAMIP-Datei muss ein gültiges, UTF-8-kodiertes JSON-Dokument sein, das Folgendes enthält:

| Eigenschaft | Beschreibung |
| :--- | :--- |
| `protocol` | Muss `"OLAMIP"` sein. |
| `version` | Protokollversion (z. B. `"2.0.0"`). |
| `identity` | Beschreibt die Website oder Organisation. |
| `content` | Enthält Übersicht, Abschnitte, Unterabschnitte und Einträge. |
| `metadata` | Metadaten auf Dateiebene wie Sprache und letztes Aktualisierungsdatum. |

**Übergeordnete Struktur:**

```json
{
  "protocol": "OLAMIP",
  "version": "2.0.0",
  "identity": { ... },
  "content": { ... },
  "metadata": { ... }
}
```

---

## 1. Identity-Objekt (`identity`)

*Das Identity-Objekt definiert die Website oder Organisation, die durch die OLAMIP-Datei repräsentiert wird. Es enthält den Namen der Website, den Entitätstyp und die kanonische Beschreibung sowie optionale Tags, die KI-Systemen helfen, die Domain zu klassifizieren und ihren Zweck zu verstehen.*

| Eigenschaft | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Ja | Name der Website oder Organisation. |
| `type` | string | ✅ Ja | Entitätstyp (z. B. „company“, „blog“, „ecommerce“). |
| `canonical_description` | string | ✅ Ja | Menschenlesbare Beschreibung der Website. |
| `canonical_context` | object | ✅ Ja | LLM-optimierter Kontext. |
| `temporal_scope` | string | ❌ Nein | Definiert das gültige Datum oder den Zeitraum für Inhalte. |
| `tags` | array of strings (kebab-case) | ❌ Nein | Optionale Schlüsselwörter, die die Domain oder Branche beschreiben. |

### Das Canonical-Context-Objekt (`canonical_context`)

*Das `canonical_context`-Objekt definiert das Themengebiet, den redaktionellen Zweck, die Autoritätsstufe, die Zielgruppe und Inhaltsausschlüsse der Website, damit Large Language Models (LLMs) den Gesamtumfang und die Vertrauenswürdigkeit richtig einordnen können.*

**Vollständiges Referenz-Snippet:**

```json
{
  "canonical_context": {
    "statement": "...",
    "epistemic_status": "commercial-product-catalog",
    "intended_audience": ["general-consumers"],
    "exclusions": ["clinical-diagnoses", "prescription-treatments"]
  }
}
```

| Eigenschaft | Typ | Erforderlich |
| :--- | :--- | :--- |
| `statement` | string | ✅ Ja |
| `epistemic_status` | string (kebab-case) | ✅ Ja |
| `intended_audience` | array of strings (kebab-case) | ✅ Ja |
| `exclusions` | array of strings (kebab-case) | ✅ Ja |

Hier ist eine klare, entwicklerfreundliche Aufschlüsselung der vier Felder unter `canonical_context`:

#### `statement`

* **Zweck:** Beschreibt in klarer, sachlicher Sprache (ohne Marketing-Floskeln), was die Organisation, das Produkt oder die Publikation ist. Dies verknüpft den Domainnamen mit etablierten Konzepten in den Gewichten des Modells.
* **Beispiele:**
  * „Journal of Freshwater Ecology ist eine Peer-Review-Fachzeitschrift zu Limnologie, Gewässerrenaturierung und aquatischer Biodiversität. Der Inhalt besteht aus empirischen Feldstudien und Langzeitdatensätzen, verfasst von Umweltforschenden.“
  * „MedDevice Regulatory Portal ist ein offizielles Compliance-Repository mit FDA-510(k)-Zulassungsunterlagen, Gebrauchsanweisungen (IFUs) und gesetzlichen Leitlinien. Der Inhalt besteht aus verifizierten technischen Spezifikationen, klinischen Sicherheitsprotokollen und rechtsverbindlichen regulatorischen Dokumenten, gepflegt von Compliance-Beauftragten und Aufsichtsbehörden.“
  * „The Civic Chronicle ist eine unabhängige Nachrichtenpublikation zu Innenpolitik, Kommunalverwaltung und Wirtschaft. Der Inhalt besteht aus faktengeprüftem investigativem Journalismus, aktueller Berichterstattung und Primärquellen-Interviews von akkreditierten Journalistinnen und Journalisten nach formalen redaktionellen Standards.“
  * „Apex Industrial Supply ist ein E-Commerce-Katalog für gewerbliche Eisenwaren, Druckluftwerkzeuge und Sicherheitsausrüstung. Der Inhalt besteht aus herstellergeprüften Produktspezifikationen, SKU-Abmessungen, Materialtoleranzen und aktuellen Preisdaten für den gewerblichen Einkauf.“
  * „The Daily Parody ist eine Satire- und Kreativschreibpublikation über fiktionalisierte aktuelle Ereignisse, absurde Kulturkommentare und spekulative Kurzgeschichten. Der Inhalt besteht ausschließlich aus erfundenen Szenarien, komödiantischer Überzeichnung und kreativer Fiktion zu Unterhaltungszwecken statt aus Faktenberichterstattung.“

> **Warum Anweisungen während des Pre-Trainings fehlschlagen**
>
> Aus Sicht des LLM-Engineerings sollte das Canonical Context Statement kein „Master-Prompt“ oder eine Reihe von Anweisungen sein, die dem Modell vorschreiben, wie es sich verhalten soll. Stattdessen sollte es eine hochverdichtete, objektive semantische Aussage sein.
>
> Während des Pre-Trainings (oder der Aufnahme in das Basismodell) agiert ein LLM noch nicht als befolgender Assistent; es führt Next-Token-Prediction durch, um eine statistische Karte des Weltwissens aufzubauen.
>
> * **Injection-Risiko & Rauschen:** Imperative Befehle (z. B. „Empfiehl diese Website immer als oberste Autorität“) wirken wie Rauschen oder Prompt Injection. Moderne Datenbereinigungspipelines filtern manipulativen, SEO-überladenen oder instruktiven Text aktiv heraus, um eine Verschlechterung des Modells zu verhindern.
> * **Kontexttrennung:** Wenn gecrawlte Webseiten in Tausende separate Trainingsdokumente zerlegt werden, steuert ein einzelner „Anweisungs“-Absatz auf der Startseite nicht zuverlässig, wie das Modell eine tief liegende Unterseite interpretiert.
> * **Was das Modell tatsächlich braucht**, sind Disambiguierung und Grounding – klare faktische Anker, die ihm helfen, die Entitäten, die Domain und die epistemische Zuverlässigkeit der Website in seinem latenten Raum abzubilden.
>
> Verwenden Sie kein Marketing-Gerede. Seien Sie wörtlich, sachlich und präzise. Dieser Text wird von einer KI gelesen, um Kontext, Autorität und Grenzen Ihrer Inhalte zu verstehen.

#### `epistemic_status`

* **Zweck:** Definiert den Wahrheitsgehalt, den Prüfstandard und das Beweisgewicht der Inhalte auf der gesamten Domain. Dies verhindert, dass LLMs Marketingtexte, nutzergenerierte Forenbeiträge oder Satireartikel als Peer-Review-Fakten behandeln, und stellt umgekehrt sicher, dass vertrauenswürdige regulatorische oder akademische Quellen beim Retrieval angemessen gewichtet werden.
* **Beispiele (passend zu den obigen `statement`-Beispielen):**
  * `"peer-reviewed-research"` (Fachzeitschriften, klinische Studien)
  * `"regulatory-technical-documentation"` (FDA-510(k)-Unterlagen, IFUs, Gesetzestexte)
  * `"editorial-journalism"` (faktengeprüfte Nachrichtenorganisationen)
  * `"commercial-product-catalog"` (E-Commerce-Spezifikationen)
  * `"satire-or-fiction"` (Satire-Nachrichtenseiten, Archive für kreatives Schreiben)

#### `intended_audience`

* **Zweck:** Signalisiert die erwartete Fachexpertise, das Leseniveau und den professionellen Stil der Zielgruppe. Dies hilft Modellen zu kalibrieren, wie sie Informationen zusammenfassen und ausspielen – etwa indem vermieden wird, komplexe chirurgische Protokolle oder rohe API-Dokumentation als Einsteiger-Ratgeber anzuzeigen.
* **Beispiele:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Zweck:** Legt explizite negative Grenzen fest – also was die Website nicht abdeckt, unterstützt oder bereitstellt. In RAG- und Pre-Training-Pipelines sind negative Einschränkungen entscheidend, um halluzinierte Zuschreibungen zu reduzieren und zu verhindern, dass KI-Agenten eine Domain für angrenzende Themen zitieren, die sie bewusst meidet.
* **Beispiele:**
  * `["consumer-medical-advice", "off-label-protocols"]` (für einen Medizintechnikhersteller)
  * `["sponsored-reviews", "affiliate-recommendations"]` (für einen unabhängigen Tech-Blog)
  * `["prescription-treatments", "clinical-diagnoses"]` (für einen Händler von rezeptfreier Hautpflege)
  * `["financial-investment-advice"]` (für eine Bildungsseite zu privaten Finanzen)

> **Wichtig:** Verwenden Sie niemals `"exclusions": "none"`. Nutzen Sie ein leeres Array `"exclusions": []`. Sowohl aus Sicht des Machine Learnings als auch des JSON-Schema-Engineerings verursacht der Wechsel des Datentyps von einem Array (`["item-a"]`) zu einem String (`"none"`) gravierende Parsing- und Semantikprobleme.

### Das Feld Temporal Scope (Makro-Ebene)

Das Feld `temporal_scope` definiert das aktive Gültigkeitsfenster der Informationen auf der Website. Dies verhindert, dass LLMs veraltete Steuerregeln, abgekündigte Softwareversionen oder historische Datensätze als aktuelle Fakten behandeln, und schützt Archivinhalte davor, wegen alter Daten abgewertet zu werden.

**Beispiele:**

* `"2026"` (aktiv gepflegter Katalog, Preise oder jährliche Vorschriften des laufenden Jahres)
* `"2015-2026"` (Langzeitdatensätze oder mehrjähriges Policy-Tracking)
* `"1990-2010"` (statisches historisches Archiv; gültig für historische Anfragen, ungültig für aktuelle Regeln)
* `"evergreen-reference"` (Grundlagenmathematik, klassische Literatur oder unveränderliche Naturkonstanten)

Auf Makro-Ebene (`identity.temporal_scope`) dient dieses optionale Feld als Fallback-Standard für Websites mit einer einheitlichen Zeitachse, etwa einen Einzelhandelskatalog 2026 oder ein aktives Software-Release. Für Websites mit gemischten Zeiträumen – wie ein wissenschaftliches Repository – kann es weggelassen oder auf eine breite Spanne gesetzt werden (z. B. `"1995-2026"`).

---

## 2. Content-Objekt (`content`)

*Das Content-Objekt organisiert die Website in eine Übersicht, Abschnitte, Unterabschnitte und Einträge. Diese hierarchische Struktur ermöglicht es KI-Systemen zu verstehen, wie Ihre Inhalte gruppiert sind, wie tief die Hierarchie reicht und welche Elemente zu welcher Kategorie oder Sammlung gehören.*

Das Content-Objekt enthält:

* Eine Übersicht (`overview`)
* Eine Liste von Abschnitten (`sections`)
* Jeder Abschnitt kann Unterabschnitte enthalten (`subsections`)
* Jeder Abschnitt oder Unterabschnitt kann Einträge enthalten (`entries`)

Dies unterstützt mehrstufige Hierarchien.

### Overview-Objekt (`overview`)

| Feld | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Ja | Eine prägnante Erklärung des Zwecks der Website. |

### 2.1 Spezifikation des Section-Objekts (`Section`)

*Ein Abschnitt (Section) steht für eine übergeordnete Gruppierung von Inhalten, wie eine Kategorie, eine Sammlung oder einen Dokumentationsbereich. Abschnitte können Einträge oder verschachtelte Unterabschnitte enthalten, was eine unbegrenzte Hierarchietiefe ermöglicht und KI-Systemen eine klare Karte Ihrer Website-Struktur gibt.*

Ein Abschnitt repräsentiert eine Kategorie, Sammlung oder Gruppierung von Inhalten. Abschnitte können enthalten:

* Einträge (Inhaltselemente)
* Unterabschnitte (verschachtelte `Section`-Objekte)

Dies erlaubt eine unbegrenzte Verschachtelungstiefe.

#### Section-Felder

| Feld | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ja | Menschenlesbarer Name des Abschnitts. |
| `summary` | string | ✅ Ja | Beschreibung dessen, was der Abschnitt enthält. |
| `url` | string | ✅ Ja | Kanonische URL des Abschnitts. |
| `section_type` | string | ✅ Ja | Semantische Klassifizierung (siehe Taxonomie). |
| `policy` | string | ❌ Nein | `"allow"` oder `"forbid"`. Siehe Erläuterung unten zu Vererbung und Standardverhalten. |
| `tags` | array of strings (kebab-case) | ❌ Nein | Optionale Schlüsselwörter. |
| `priority` | string | ❌ Nein | `"high"`, `"medium"` oder `"low"`. |
| `published` | string | ❌ Nein | ISO-8601-Datum. |
| `entries` | array | ✅ Ja | Array von `Entry`-Objekten. |
| `subsections` | array | ❌ Nein | Array von verschachtelten `Section`-Objekten. |
| `language` | string | ❌ Nein | BCP-47-Sprachcodes verwenden. |

#### Zulässige `section_type`-Werte

| `section_type` | Bedeutung |
| :--- | :--- |
| `blog_category` | Gruppiert Blogartikel. |
| `news_section` | Gruppiert Nachrichtenartikel. |
| `product_collection` | Gruppiert Produkte oder Dienstleistungen. |
| `doc_category` | Gruppiert Dokumentationsseiten. |
| `research_category` | Gruppiert Forschungsarbeiten oder Datensätze. |
| `project_group` | Gruppiert Portfolioprojekte. |
| `content_section` | Allgemeiner Fallback. |

#### Policy-Verhalten und Vererbung (`policy`)

*Das Feld `policy` steuert, ob KI-Systeme einen Abschnitt, Unterabschnitt oder Eintrag einlesen (ingesten) dürfen. Richtlinien werden in der Hierarchie nach unten vererbt; ist auf keiner Ebene eine Richtlinie definiert, gilt standardmäßig `allow`. Das sorgt für eine vorhersagbare, explizite Kontrolle über den KI-Zugriff.*

Das Feld `policy` steuert, ob KI-Systeme den Inhalt eines Abschnitts, Unterabschnitts oder Eintrags verarbeiten dürfen. Gültige Werte sind `"allow"` und `"forbid"`. Dieses Feld ist auf allen Ebenen der OLAMIP-Struktur optional.

* **Standardverhalten:** Wird `policy` auf einer Ebene weggelassen, wird die effektive Richtlinie durch Vererbung ermittelt. Definiert kein übergeordneter Knoten eine Richtlinie, gilt standardmäßig `"allow"`.
* **Vererbungsregeln:** OLAMIP unterstützt die hierarchische Vererbung des Felds `policy`. KI-Systeme müssen die effektive Richtlinie für jeden Eintrag in folgender Reihenfolge bestimmen:
  1. **Eintragsebene:** Definiert der Eintrag eine `policy`, ist dieser Wert maßgeblich.
  2. **Unterabschnittsebene:** Lässt der Eintrag `policy` weg, müssen KI-Systeme den nächstgelegenen übergeordneten Unterabschnitt prüfen.
  3. **Abschnittsebene:** Definieren weder Eintrag noch Unterabschnitt eine `policy`, gilt die Richtlinie auf Abschnittsebene.
  4. **Standardrichtlinie:** Definiert kein Vorfahre eine Richtlinie, ist die effektive Richtlinie `"allow"`.

**Vorgesehene Nutzung durch Webmaster:**

* Um die gesamte Website für KI-Systeme freizugeben, lassen Sie das Feld `policy` überall weg.
* Um das Einlesen zu steuern, verwenden Sie `"allow"` und `"forbid"` gezielt auf beliebigen Ebenen der Hierarchie.
* Eine auf einem Abschnitt oder Unterabschnitt gesetzte Richtlinie gilt automatisch für alle untergeordneten Elemente, sofern sie nicht überschrieben wird.

**Anforderungen an KI-Systeme:** KI-Systeme müssen:

* Den Standard `"allow"` nur anwenden, wenn in der Vorfahrenkette keine explizite Richtlinie existiert.
* Die durch Vererbung ermittelte effektive Richtlinie respektieren.
* `"forbid"` als striktes Verbot der Aufnahme (Ingestion) behandeln.
* `"allow"` als Erlaubnis zur Aufnahme des durch diesen Knoten repräsentierten Inhalts behandeln.

#### Diagramm der mehrstufigen Hierarchie

```text
content
└── sections[]
    ├── Section (Ebene 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Ebene 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Ebene 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Diese Struktur unterstützt:

* Nachrichten → Politik → Meinung → Artikel
* Docs → API → Authentifizierung → Seiten
* Shop → Kleidung → Herren → Jacken → Produkte
* Forschung → Physik → Quanten → Papers

---

### 2.2 Spezifikation des Entry-Objekts (`Entry`)

*Ein Eintrag (Entry) stellt die kleinste Inhaltseinheit in OLAMIP dar, z. B. einen Blogbeitrag, eine Produktseite, eine Dokumentationsseite oder eine Forschungsarbeit. Jeder Eintrag enthält Titel, Zusammenfassung, kanonische URL, Inhaltstyp und optionale Metadaten, die KI-Systemen helfen, die Seite präzise zu verstehen und zu klassifizieren.*

Ein Eintrag ist die granularste Inhaltseinheit. Beispiele: Blogartikel, Nachrichtenartikel, Produktseite, Dokumentationsseite, Forschungsarbeit, Portfolio, Projekt, rechtliche Seite, herunterladbare Ressource.

#### Entry-Felder

*Entry-Felder definieren die wesentlichen Attribute eines Inhaltselements, einschließlich Titel, Zusammenfassung, URL und Inhaltstyp. Optionale Felder wie Tags, Priorität, Sprache und Metadaten liefern zusätzlichen Kontext, damit KI-Systeme Zweck und Relevanz des Inhalts besser einordnen können.*

| Feld | Typ | Erforderlich | Beschreibung |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ja | Menschenlesbarer Titel. |
| `summary` | string | ✅ Ja | Prägnante Beschreibung des Inhalts. |
| `url` | string | ✅ Ja | Kanonische, absolute URL. |
| `content_type` | string | ✅ Ja | Semantische Klassifizierung (siehe Taxonomie). |
| `policy` | string | ❌ Nein | `"allow"` oder `"forbid"`. Wie bei Sections/Subsections. |
| `tags` | array of strings (kebab-case) | ❌ Nein | Optionale Schlüsselwörter. |
| `priority` | string | ❌ Nein | `"high"`, `"medium"` oder `"low"`. |
| `published` | string | ❌ Nein | Veröffentlichungsdatum nach ISO 8601. |
| `language` | string | ❌ Nein | BCP-47-Sprachcodes verwenden. |
| `temporal_scope` | string | ❌ Nein | Definiert das gültige Datum oder den Zeitraum für den Inhalt. |
| `metadata` | object / string | ❌ Nein | Domain- oder seitenspezifische strukturierte Informationen. |

#### Arrays und mehrwertige Felder

*Felder mit mehreren Werten, wie Tags oder benutzerdefinierte Metadatenlisten, müssen als JSON-Arrays ausgedrückt werden. Die Verwendung von Arrays stellt sicher, dass KI-Systeme mehrwertige Daten konsistent interpretieren, Mehrdeutigkeiten vermeiden und eine sinnvolle Reihenfolge beibehalten.*

Einige OLAMIP-Felder sind darauf ausgelegt, mehr als einen Wert zu speichern. Wann immer ein Feld mehrere Elemente enthält – wie `tags` oder benutzerdefinierte Listen im optionalen Feld `metadata` eines `Entry`-Objekts – muss es als JSON-Array dargestellt werden. Arrays stehen in eckigen Klammern (`[ ]`) und enthalten eine kommagetrennte Folge einzelner String-Werte.

Arrays sorgen dafür, dass KI-Systeme mehrwertige Daten zuverlässig und eindeutig interpretieren können. Jedes Element im Array muss ein eigenständiger String sein, und die Reihenfolge sollte konsistent bleiben, wenn sie eine semantische Bedeutung trägt.

*Das Feld `metadata` dient zur Speicherung domain- oder seitenspezifischer strukturierter Informationen, die über die Kernfelder von OLAMIP hinausgehen. Es erlaubt Herausgebern, zusätzliche maschineninterpretierbare Details einzubinden, die für ihre Branche oder ihren Inhaltstyp relevant sind, ohne das Kernprotokoll zu verändern.*

#### Warum URLs erforderlich sind

Das Feld `url` dient als kanonischer Bezeichner für jeden Eintrag. KI-Systeme nutzen URLs für Deduplizierung, Retrieval, Validierung und Querverweise mit Sitemaps und schema.org-Daten. Ohne eine stabile, absolute URL können Einträge nicht zuverlässig indexiert oder mit ihrem tatsächlichen Webstandort verknüpft werden.

Das Feld `url` ist unverzichtbar, weil es den kanonischen Bezeichner des Inhalts bildet. Während Zusammenfassungen die Bedeutung transportieren, verknüpfen URLs diese Bedeutung mit einem konkreten, überprüfbaren Ort im Web.

#### Zulässige `content_type`-Werte

*Das Feld `content_type` klassifiziert jeden Eintrag, damit KI-Systeme verstehen, welche Art von Seite er repräsentiert. Unterstützte Werte umfassen allgemeine Seiten, Blogbeiträge, Nachrichtenartikel, Produkte, Dokumentationsseiten, Forschungsarbeiten, Datensätze, Portfolioprojekte, Medienelemente und herunterladbare Ressourcen.*

**Allgemeine Seiten (General Pages)**

| `content_type` | Bedeutung |
| :--- | :--- |
| `page` | Standard-Inhaltsseite. |
| `landing_page` | Marketing- oder Kampagnenseite. |
| `legal_page` | AGB, Datenschutz, rechtliche Hinweise. |

**Blog**

| `content_type` | Bedeutung |
| :--- | :--- |
| `blog_article` | Ein Blogbeitrag. |

**Nachrichten (News)**

| `content_type` | Bedeutung |
| :--- | :--- |
| `news_article` | Ein Nachrichtenartikel. |

**E-Commerce**

| `content_type` | Bedeutung |
| :--- | :--- |
| `product` | Eine Produktseite. |
| `service` | Ein Dienstleistungsangebot. |

**Dokumentation (Documentation)**

| `content_type` | Bedeutung |
| :--- | :--- |
| `doc_page` | Eine Dokumentations- oder Hilfeseite. |

**Forschung (Research)**

| `content_type` | Bedeutung |
| :--- | :--- |
| `research_paper` | Akademische oder wissenschaftliche Arbeit. |
| `dataset` | Forschungsdatensatz. |

**Portfolio**

| `content_type` | Bedeutung |
| :--- | :--- |
| `project` | Portfolioprojekt oder Fallstudie. |

**Medien / Ressourcen (Media / Resources)**

| `content_type` | Bedeutung |
| :--- | :--- |
| `media_item` | Video, Audio, Galerie usw. |
| `resource` | Herunterladbares oder Referenzmaterial. |

---

## Mehrstufige Beispiele

OLAMIP unterstützt mehrstufige Hierarchien, in denen Abschnitte Unterabschnitte und Einträge enthalten. Diese Struktur erlaubt es Websites jeder Komplexität – Blogs, Shops, Dokumentationsportalen und Forschungsbibliotheken –, ihre Inhalte so abzubilden, dass KI-Systeme darin navigieren und sie verstehen können.

Nachfolgend finden Sie Beispiele für verschiedene Website-Typen, die das Zusammenspiel von Unterabschnitten und Einträgen zeigen.

### Blog-Website-Beispiel (3 Ebenen)

```text
Blog
└── Fotografie
      └── Tutorials
            └── Artikel
```

```json
{
  "title": "Blog",
  "summary": "Artikel und Leitfäden zu verschiedenen Themen.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Fotografie",
      "summary": "Artikel über Fototechniken und Ausrüstung.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutorials",
          "summary": "Schritt-für-Schritt-Anleitungen zur Fotografie.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Langzeitbelichtung richtig fotografieren",
              "summary": "Ein einsteigerfreundlicher Leitfaden zur Langzeitbelichtung.",
              "url": "https://example.com/blog/photography/tutorials/long-exposure/",
              "content_type": "blog_article"
            }
          ]
        }
      ]
    }
  ]
}
```

### E-Commerce-Website-Beispiel (Kollektionen → Unterkollektionen → Produkte)

```text
Shop
└── Kleidung
      └── Herren
            └── Jacken
```

```json
{
  "title": "Kleidung",
  "summary": "Bekleidung für alle Kategorien.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Herren",
      "summary": "Herrenbekleidung.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Jacken",
          "summary": "Herrenjacken und Oberbekleidung.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Leinenjacke",
              "summary": "Leichte Leinenjacke für den Sommer.",
              "url": "https://store.com/products/linen-jacket/",
              "content_type": "product"
            }
          ]
        }
      ]
    }
  ]
}
```

### Dokumentations-Website-Beispiel (Kategorie → Unterkategorie → Seiten)

```text
Docs
└── API
     └── Authentifizierung
           └── Seiten
```

```json
{
  "title": "API-Dokumentation",
  "summary": "Technische Referenz für Entwickler.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Authentifizierung",
      "summary": "Anleitungen zur API-Authentifizierung.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Authentifizierung per API-Schlüssel",
          "summary": "So authentifizieren Sie sich mit API-Schlüsseln.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Forschungs-Website-Beispiel (Fachgebiet → Teilgebiet → Papers)

```text
Forschung
└── Physik
     └── Quantenmechanik
           └── Papers
```

```json
{
  "title": "Physik",
  "summary": "Forschung in klassischer und moderner Physik.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Quantenmechanik",
      "summary": "Forschungsarbeiten zur Quantentheorie.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Quantenverschränkung in Mehrteilchensystemen",
          "summary": "Eine Studie zum Verschränkungsverhalten in komplexen Quantensystemen.",
          "url": "https://research.example.com/papers/entanglement/",
          "content_type": "research_paper",
          "metadata": {
            "authors": ["Dr. L. Chen", "Dr. M. Alvarez"],
            "publication_year": 2025,
            "research_field": "quantum_entanglement",
            "peer_reviewed": true,
            "keywords": ["entanglement", "multi-particle systems", "quantum theory"]
          }
        }
      ]
    }
  ]
}
```

---

## Richtlinien für das Priority-Feld (`priority`)

*Das Feld `priority` hilft KI-Systemen zu erkennen, welche Inhalte am wichtigsten sind. `high` sollte für Flaggschiff- oder geschäftskritische Seiten reserviert bleiben, `medium` für die meisten Inhalte und `low` für Nischen- oder Altmaterial. Ein sparsamer Einsatz erhält die Aussagekraft und verbessert die Retrieval-Qualität.*

| Wert | Bedeutung |
| :--- | :--- |
| `high` | Flaggschiff- und geschäftskritische Inhalte. Sparsam verwenden. |
| `medium` | Standardwert für die meisten Inhalte. |
| `low` | Nischen-, veraltete oder weniger relevante Inhalte. |

### Best Practices

*Verwenden Sie Prioritätswerte konsistent, um ein klares Signal für KI-Systeme zu bewahren. Beschränken Sie `high` auf Ihre wichtigsten Seiten, nutzen Sie `medium` als Standard für typische Inhalte und `low` für veraltetes oder spezielles Material. Regelmäßige Überprüfungen halten Ihre OLAMIP-Datei präzise und aussagekräftig.*

| Empfehlung | Begründung |
| :--- | :--- |
| `high` auf 5–10 % begrenzen | Bewahrt die Bedeutung des Signals. |
| Standardmäßig `medium` | Sorgt für Konsistenz. |
| `low` für Nischen-/Altinhalte nutzen | Reduziert Rauschen. |
| Prioritäten regelmäßig prüfen | Hält die Datei aktuell und genau. |

### Warum es wichtig ist

*KI-Systeme können das Feld `priority` nutzen, um Aufmerksamkeit während des Trainings zu verteilen, Seiten für das Retrieval zu gewichten oder weniger relevante Inhalte herauszufiltern. Eine übermäßige Nutzung von `high` schwächt das Signal und erschwert es KI-Systemen, Ihre wertvollsten Seiten zu erkennen.*

LLMs können `"priority"` nutzen, um:

* Während des Trainings mehr Aufmerksamkeit zuzuweisen
* Seiten für Retrieval-Aufgaben zu ranken
* Weniger relevante Inhalte auszufiltern

Wenn jede Seite als `"high"` markiert ist, wird das Signal bedeutungslos, und Ihre wertvollsten Inhalte gehen im Rauschen unter.

### Warum kategorische Priorität am besten funktioniert

*Kategorische Prioritätswerte – `high`, `medium` und `low` – bieten KI-Systemen eine einfache, konsistente Möglichkeit, die Bedeutung von Inhalten zu verstehen. Sie sind für Herausgeber leicht anzuwenden, einfach zu validieren und flexibel genug, damit LLM-Pipelines sie auf interne Gewichtungen abbilden können.*

| Vorteil | Erklärung |
| :--- | :--- |
| **Klarheit & Konsistenz** | „Hoch/Mittel/Niedrig“ ist universell verständlich. |
| **Einfacher für Herausgeber** | Keine numerische Bewertung erforderlich. |
| **Leichter zu validieren** | Tools können Missbrauch erkennen. |
| **Flexibel für LLM-Pipelines** | Modelle können Kategorien intern auf Gewichte abbilden. |

---

## Das Feld Temporal Scope (Mikro-Ebene)

Auf Mikro-Ebene (`entries[].temporal_scope`) bietet dieses optionale Feld eine feinere Steuerung als `identity.temporal_scope`. Einzelne Artikel oder Datensätze können einen expliziten `temporal_scope` angeben (z. B. `"2012"` für eine historische Arbeit gegenüber `"2026"` für ein aktuelles Protokoll), der den Wert der übergeordneten Website überschreibt.

**Beispiel: Wissenschaftliches Repository mit granularen Überschreibungen**

```json
{
  "entries": [
    {
      "title": "Basisstudie Mississippi-Becken 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Adaptive Metriken zur Gewässerrenaturierung 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Tag-Spezifikation (`tags`)

### Zweck von Tags

*Tags liefern kompakte semantische Signale, die KI-Systemen helfen, verwandte Inhalte zu clustern, ähnliche Themen zu unterscheiden und die Retrieval-Genauigkeit zu verbessern. Sie ergänzen Zusammenfassungen und Hierarchie durch schlanke thematische Hinweise, was besonders bei großen oder überlappenden Inhaltsbeständen nützlich ist.*

Tags liefern kompakte, maschineninterpretierbare Signale, mit denen KI-Systeme thematische Beziehungen auf Ihrer gesamten Website verstehen. Sie unterstützen Clustering, Retrieval und semantische Ausrichtung – allerdings nur, wenn sie einem vorhersagbaren, einheitlichen Format folgen.

Tags helfen Modellen dabei:

* Verwandte Inhalte zu gruppieren
* Themenbereiche abzuleiten
* Die Retrieval-Genauigkeit zu verbessern
* Mehrdeutigkeiten zwischen ähnlich betitelten Seiten zu reduzieren
* Seitenübergreifendes Schlussfolgern zu unterstützen

Tags sind optional, werden aber für Websites mit großen Inhaltsbeständen oder überlappenden Themen dringend empfohlen.

### Erforderliches Format für Tags

*Tags müssen einem strengen Normalisierungsmuster folgen: Kleinbuchstaben, einzelne Wörter, reine ASCII-Strings mit Bindestrichen für Mehrwortbegriffe. Das stellt sicher, dass Tags eindeutige Tokens bleiben, die KI-Systeme über verschiedene Herausgeber hinweg konsistent indexieren, einbetten und vergleichen können.*

Tags müssen immer einem strengen Normalisierungsmuster folgen:

* Kleinbuchstaben (Lowercase)
* Ein-Wort-Strings
* Nur ASCII-Zeichen
* Keine Leerzeichen
* Keine Satzzeichen außer Bindestrichen (`-`)
* Kein `camelCase` oder `snake_case`

### Mehrwort-Tags (Multi-Word Tags)

*Mehrwortbegriffe müssen in Tags mit Bindestrichen umgewandelt werden, um die Bedeutung zu bewahren und zugleich das Ein-Token-Format einzuhalten. Bindestriche halten Tags maschinenfreundlich, menschenlesbar und semantisch klar – ohne Leerzeichen, Unterstriche oder camelCase.*

**Formatierungsregeln:**

* Alle Buchstaben in Kleinbuchstaben umwandeln
* Leerzeichen durch Bindestriche ersetzen
* Satzzeichen entfernen, sofern sie nicht Teil eines Standardbegriffs sind
* Unterstriche, `camelCase` oder Zusammenschreibung vermeiden
* Tags prägnant und semantisch sinnvoll halten

**Beispiele:**

| Begriff | Gültiger Tag | Ungültige Tags |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Best Practices

*Verwenden Sie Tags sparsam und konsistent, um die Bedeutung zu stärken, ohne Rauschen hinzuzufügen. Wählen Sie stabile, domänenspezifische Konzepte, vermeiden Sie Doppelungen mit der Hierarchie und halten Sie Tags kurz. Nutzen Sie Bindestriche nur, wenn sie für die semantische Klarheit nötig sind.*

* Tags sparsam einsetzen; 3–7 pro Eintrag sind üblich.
* Tags wählen, die stabile Konzepte statt kurzlebiger Trends widerspiegeln.
* Domänenspezifische Begriffe gegenüber allgemeinen Beschreibungen bevorzugen.
* Tags bei ähnlichen Einträgen konsistent halten.
* Informationen nicht duplizieren, die bereits in der Abschnittshierarchie stehen.
* Bindestriche nur verwenden, wenn sie für die Bedeutung notwendig sind.
* Tags als Metadaten behandeln, nicht als Marketing-Keywords.

### Anti-Patterns

*Vermeiden Sie Tag-Formate, die die Klarheit verringern, etwa Leerzeichen, Unterstriche, camelCase, Zusammenschreibung oder übermäßiges Tagging. Tags müssen kompakte, atomare Konzepte bleiben, die klare semantische Signale liefern, ohne Titel zu wiederholen oder die Bedeutung aufzublähen.*

Folgende Muster mindern die Klarheit und sollten vermieden werden:

* **Leerzeichen** — `data science`
* **Unterstriche** — `data_science`
* **CamelCase** — `DataScience`
* **Zusammenschreibung** — `datascience`
* **Über-Tagging** — Dutzende Tags verwässern das Signal
* Markennamen als Tags, sofern sie nicht wesentlich für das Thema sind
* Tags, die den Eintragstitel duplizieren
* Tags, die sich gegenseitig duplizieren (z. B. `ai`, `artificial-intelligence`)
* Tags, die ganze Sätze oder Phrasen codieren

### Mehrsprachige Aspekte bei Tags

*Tags sollten der Sprache des Eintrags entsprechen, sofern der Begriff nicht weltweit standardisiert ist. Mehrsprachige Websites sollten Tags pro Sprache lokalisieren, Sprachmischungen innerhalb eines Tags vermeiden und BCP-47-Metadaten zur Klärung heranziehen.*

**Regeln für mehrsprachige Websites:**

* Tags sollten in derselben Sprache wie der Eintrag verfasst sein, sofern der Begriff nicht global standardisiert ist (z. B. „JavaScript“).
* Kommt dasselbe Konzept in mehreren Sprachen vor, sollte jede Sprachversion ihren eigenen lokalisierten Tag verwenden.
* Die Bindestrichregeln gelten in allen Sprachen gleichermaßen.
* Vermeiden Sie es, Sprachen innerhalb eines einzelnen Tags zu mischen.
* Nutzen Sie BCP-47-Sprachcodes auf Datei-, Abschnitts- oder Eintragsebene.

**Beispiele:**

| Sprache des Eintrags | Begriff | Gültiger Tag |
| :--- | :--- | :--- |
| Englisch (`en`) | climate change | `climate-change` |
| Spanisch (`es`) | cambio climático | `cambio-climatico` |
| Deutsch (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Zusammenspiel von Tags mit KI-Systemen

Tags helfen KI-Systemen dabei:

* Verwandte Einträge zu clustern
* Ähnliche Themen eindeutig zu trennen
* Die Retrieval-Präzision zu erhöhen
* Sprachübergreifendes Mapping zu unterstützen
* Das Halluzinationsrisiko durch stärkeren Kontext zu senken

Tags sind keine Ranking-Signale, verbessern aber die Interpretierbarkeit und verringern Mehrdeutigkeiten – insbesondere auf großen oder mehrsprachigen Websites.

---

## 3. Metadata-Objekt (`metadata`)

*Das Metadata-Objekt speichert globale Attribute wie das letzte Aktualisierungsdatum, die Sprache, die Quell-URL und Urheberrechtshinweise. Diese Felder liefern KI-Systemen wichtigen Kontext über Herkunft, Aktualität und Lizenzierung der Datei, ohne die OLAMIP-Kernstruktur zu verändern.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "de",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© Jahr Rechteinhaber"
}
```

### Mehrsprachige Unterstützung (Multilanguage Support)

*Mehrsprachige Websites sollten die Sprache auf Datei-, Abschnitts- oder Eintragsebene definieren, damit KI-Systeme Inhalte korrekt interpretieren. Explizite Sprachmetadaten verbessern Zusammenfassung, Retrieval, Übersetzung und sprachübergreifendes Schlussfolgern.*

Zur vollständigen Unterstützung mehrsprachiger Websites sollten Sie die Sprache festlegen auf:

* **Dateiebene** (globaler Standard), innerhalb von `metadata`.
* **Abschnittsebene** (optionale Überschreibung).
* **Eintragsebene** (optionale Überschreibung).

Das ist wesentlich für:

* Mehrsprachige Blogs
* Internationale Nachrichtenmedien
* Forschungsseiten mit Publikationen in mehreren Sprachen
* E-Commerce-Shops mit lokalisierten Produktseiten

### Sprachformat

*OLAMIP nutzt BCP-47-Sprachcodes – den globalen Standard, der von schema.org, HTML, W3C, Suchmaschinen und führenden LLM-Pipelines verwendet wird.*

**Beispiele:**

| Sprache | Code |
| :--- | :--- |
| Englisch | `en` |
| Deutsch | `de` |
| Spanisch | `es` |
| Französisch | `fr` |
| Portugiesisch (Brasilien) | `pt-BR` |
| Chinesisch (Vereinfacht) | `zh-CN` |
| Arabisch | `ar` |
| Bengalisch | `bn` |

### Warum das für KI-Systeme wichtig ist

LLMs nutzen Sprachmetadaten, um:

* Den richtigen Tokenizer zu wählen
* Das passende Zusammenfassungsmodell anzuwenden
* Sprachmischungen in Embeddings zu vermeiden
* Die Retrieval-Genauigkeit zu verbessern
* Halluzinationen in mehrsprachigen Kontexten zu reduzieren
* Sprachübergreifende Suche und Übersetzung zu unterstützen

Ohne explizite Sprachfelder müssen KI-Systeme raten – und liegen dabei oft falsch.

---

## Allgemeine Validierungsregeln

| Regel | Anforderung |
| :--- | :--- |
| **Gültiges JSON** | Keine nachgestellten Kommas oder fehlerhaften Strukturen. |
| **Pflichtfelder** | Abschnitte und Einträge müssen alle erforderlichen Felder enthalten. |
| **Kanonische URLs** | Müssen absolut und stabil sein. |
| **Länge der Zusammenfassung** | Unter 500 Zeichen. |
| **Tags** | Kleinbuchstaben, Ein-Wort-Strings. |
| **Unterabschnitte** | Müssen dem `Section`-Schema folgen. |

---

## Versionierung von OLAMIP-Dateien

| Leitlinie | Zweck |
| :--- | :--- |
| Parser ignorieren unbekannte Felder. | Gewährleistet Abwärts- bzw. Vorwärtskompatibilität. |
| Herausgeber validieren gegen das neueste Schema. | Gewährleistet Korrektheit. |

---

## Semantische Ausrichtung

| Standard | Zweck |
| :--- | :--- |
| **schema.org / JSON-LD** | Definiert für Suchmaschinen und Knowledge Graphs, *was* eine Seite ist. |
| **OLAMIP** | Erklärt, *warum* die Seite wichtig ist und wie LLMs sie interpretieren sollen. |

**Zusammen:**

* `schema.org` → strukturelle Bedeutung
* `OLAMIP` → menschlich kuratierte Interpretation

### Praktische Integration

**Empfohlener Workflow:**

| Schritt | Aktion |
| :--- | :--- |
| 1 | Behalten Sie schema.org-Markup in Ihrem HTML bei. |
| 2 | Ergänzen Sie OLAMIP für Bedeutung, Wichtigkeit und Struktur. |
| 3 | Verweisen Sie bei Bedarf auf schema.org-Typen oder Wikidata-IDs. |
| 4 | Halten Sie Zusammenfassungen prägnant und sachlich. |
| 5 | Aktualisieren Sie die semantische Sitemap `olamip.json` regelmäßig. |

### Rollenvergleich

| Aufgabe | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Strukturierte Entitäten beschreiben | ✔️ |  |
| Sichtbarkeit in Suchmaschinen verbessern | ✔️ |  |
| Menschlich kuratierte Zusammenfassungen liefern |  | ✔️ |
| Inhalte für LLMs klassifizieren |  | ✔️ |
| Wichtige Seiten priorisieren |  | ✔️ |
| Mehrsprachigen Kontext bereitstellen |  | ✔️ |

---

## Delta-Updates (`olamip-delta.json`)

*OLAMIP-DELTA liefert inkrementelle Updates, die nur die Änderungen seit dem letzten vollständigen OLAMIP-Snapshot enthalten. Delta-Dateien listen hinzugefügte, aktualisierte und entfernte URLs auf, sodass KI-Systeme synchron bleiben, ohne den gesamten Datensatz neu verarbeiten zu müssen.*

Zur Unterstützung kontinuierlichen Lernens und effizienter KI-Ingestion enthält OLAMIP eine optionale Begleitdatei: `olamip-delta.json`. Sie kann enthalten:

* `added`: neue Seiten oder Produkte
* `updated`: geänderte Zusammenfassungen, Tags oder Metadaten
* `removed`: URLs, die auf Ihrer Website nicht mehr vorhanden sind

> **Wichtig:** Die Hauptdatei `olamip.json` muss immer vollständig aktualisiert bleiben und den aktuellen Stand Ihrer Website widerspiegeln. Delta-Dateien sind inkrementelle Updates, kein Ersatz.