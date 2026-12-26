# Integrazione Architetturale dei Protocolli MCP e OLAMIP per la Distribuzione di Contenuti Web Pronti per l'IA

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Introduzione

I moderni sistemi di IA traggono vantaggio da una distribuzione di contenuti strutturata e leggibile dalle macchine, anziché affidarsi esclusivamente alla scansione cieca (blind crawling), all'estrazione euristica (heuristic scraping) o all'interpretazione ad hoc dell'HTML. In questa architettura, **OLAMIP** e **MCP** collaborano per fornire una pipeline di contenuti più deterministica.

* **OLAMIP / OLAMIP-DELTA:** Una rappresentazione semantica e gerarchica dei contenuti del sito web, unita ad aggiornamenti incrementali.
* **MCP (Model Context Protocol):** Un protocollo standardizzato per esporre strumenti, risorse e prompt ai client di IA tramite interfacce strutturate.

Insieme, supportano una pipeline ad alto segnale:

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Questa guida descrive come implementare tale architettura in modo allineato alla semantica di OLAMIP e al ruolo attuale di MCP come protocollo di integrazione.

---

## 2. OLAMIP: Il Livello di Istantanea Semantica

OLAMIP (`olamip.json`) è la rappresentazione autorevole e interpretabile dalle macchine della struttura dei contenuti e dei metadati di un sito web. È progettato per fornire un livello semantico stabile che i sistemi di IA possono utilizzare per l'acquisizione (ingestion), la navigazione e il grounding.

### 2.1 Rilevamento del file (Discovery)

Gli editori dovrebbero esporre OLAMIP utilizzando doppi segnali di rilevamento:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Questi segnali facilitano ai crawler, ai validatori e ai sistemi di IA il rilevamento coerente del file.

### 2.2 Struttura principale del file

Un file OLAMIP è un documento JSON UTF-8 valido con:

* `protocol`: Deve essere `"OLAMIP"`.
* `version`: Versione del protocollo, come `"1.0.0"`.
* `identity`: Identità del sito o dell'organizzazione.
* `content`: Panoramica, sezioni, sottosezioni e voci.
* `metadata`: Metadati a livello di file come lingua e data di aggiornamento.

### 2.3 Oggetto identità (`identity`)

L'oggetto `identity` definisce il sito web o l'organizzazione rappresentata dal file OLAMIP.

* `name`: Obbligatorio.
* `type`: Obbligatorio.
* `canonical_description`: Obbligatorio.
* `canonical_context`: Obbligatorio.
* `temporal_scope`: Facoltativo.
* `tags`: Facoltativo.

#### 2.3.1 Oggetto contesto canonico (`canonical_context`)

L'oggetto `canonical_context` definisce l'argomento del sito, lo scopo editoriale, il livello di autorità, il pubblico di destinazione e le esclusioni di contenuto per aiutare i modelli linguistici di grandi dimensioni (LLM) a interpretarne l'ambito complessivo e l'affidabilità.

L'oggetto `canonical_context` contiene:

* `statement`: Obbligatorio.
* `epistemic_status`: Obbligatorio.
* `intended_audience`: Obbligatorio.
* `exclusions`: Obbligatorio.

### 2.4 Oggetto contenuto (`content`)

L'oggetto `content` contiene:

* `overview`
* `sections`
* `subsections` annidate
* `entries` foglia (leaf entries)

Ciò supporta gerarchie multilivello.

### 2.5 Oggetto sezione (`Section`)

Una sezione rappresenta un raggruppamento principale di contenuti come una categoria di blog, una categoria di documentazione, una raccolta di prodotti o un gruppo di progetti.

**Campi obbligatori:**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Campi facoltativi:**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**I valori consentiti per `section_type` includono:**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Oggetto voce (`Entry`)

Una voce è l'unità di contenuto più piccola in OLAMIP.

**Campi obbligatori:**

* `title`
* `summary`
* `url`
* `content_type`

**Campi facoltativi:**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**I valori consentiti per `content_type` includono:**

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

### 2.7 Regole URL

Il campo `url` è l'identificatore canonico per ogni sezione o voce.

* Deve essere assoluto.
* Deve essere stabile.
* Deve essere utilizzato per la deduplicazione e il recupero.
* Deve mappare alla posizione reale del contenuto.

### 2.8 Ereditarietà delle policy (`policy`)

Il campo `policy` controlla se i sistemi di IA possono acquisire (ingest) una sezione, una sottosezione o una voce.

* **Valori validi:** `allow`, `forbid`
* **Comportamento predefinito:** se non viene impostata alcuna policy nella catena dei nodi antenati, la policy effettiva è `allow`.
* Le policy vengono ereditate verso il basso lungo la gerarchia.
* `forbid` è un divieto rigoroso all'acquisizione.
* `allow` consente l'acquisizione del nodo rappresentato.

### 2.9 Array e campi multivalore

Qualsiasi campo contenente più valori deve essere rappresentato come array JSON.

**Esempi includono:**

* `tags`
* elenchi personalizzati all'interno di `metadata`

**Regole per gli array:**

* Usare parentesi quadre (`[]`).
* Usare valori separati da virgole.
* Ogni elemento deve essere una stringa autonoma.
* Mantenere l'ordinamento quando l'ordine ha un significato semantico.

### 2.10 Oggetto metadati (`metadata`)

L'oggetto `metadata` a livello di file può archiviare attributi quali:

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Esempio:**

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

### 2.11 Supporto multilingue

La lingua può essere definita a livello di file, sezione o voce.

Usare codici **BCP-47** come:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Linee guida:**

* Far corrispondere i tag alla lingua della voce, a meno che il concetto non sia standardizzato a livello globale.
* Evitare di mescolare le lingue in un singolo tag.
* Utilizzare i metadati linguistici per migliorare il recupero, la traduzione e il ragionamento interlinguistico.

### 2.12 Tag (`tags`)

I tag forniscono segnali semantici compatti che aiutano i sistemi di IA a raggruppare contenuti correlati, disambiguare argomenti simili e migliorare l'accuratezza del recupero.

**Regole:**

* Tutto minuscolo (Lowercase).
* Formato a token singolo (Single-token).
* Solo caratteri ASCII.
* Trattini (`-`) consentiti per concetti composti da più parole.
* Nessuno spazio.
* Nessuna punteggiatura eccetto i trattini.
* Nessun `camelCase`.
* Nessun `snake_case`.

**Best practice:**

* Usare tipicamente 3–7 tag per voce.
* Preferire concetti stabili e specifici del dominio.
* Evitare di duplicare le informazioni della gerarchia.
* Evitare l'eccesso di tag.
* Trattare i tag come metadati, non come parole chiave di marketing.

**Anti-pattern:**

* Spazi.
* Trattini bassi (`_`).
* CamelCase.
* Concatenazione.
* Tag eccessivi.
* Tag che duplicano i titoli.
* Tag che si duplicano a vicenda.

### 2.13 Priorità (`priority`)

Il campo `priority` è un segnale categorico di importanza.

**Valori consentiti:**

* `high`
* `medium`
* `low`

**Guida:**

* `high` per contenuti di punta o mission-critical.
* `medium` come valore predefinito per la maggior parte dei contenuti.
* `low` per contenuti di nicchia, obsoleti o legacy.
* Mantenere `high` raro affinché il segnale rimanga significativo.

### 2.14 Regole di validazione

I file OLAMIP devono essere JSON validi e seguire rigorose regole strutturali.

* I campi obbligatori devono essere presenti.
* Gli URL devono essere canonici e assoluti.
* I riepiloghi devono rimanere concisi, idealmente sotto i 500 caratteri.
* Le sottosezioni devono seguire lo schema `Section`.
* I campi sconosciuti possono essere ignorati dai parser per compatibilità futura, mentre gli editori dovrebbero validare rispetto allo schema più recente.

### 2.15 Allineamento semantico

OLAMIP integra `schema.org` e JSON-LD.

* `schema.org` descrive *cosa* è una pagina.
* OLAMIP spiega *perché* è importante e *come* gli LLM dovrebbero interpretarla.
* L'uso di entrambi fornisce un livello di dati strutturati più solido per i sistemi di IA.

---

## 3. OLAMIP-DELTA: Il Livello di Aggiornamento Incrementale

OLAMIP-DELTA (`olamip-delta.json`) è un file complementare facoltativo che contiene solo le modifiche dall'ultimo aggiornamento. Consente ai sistemi di IA di aggiornare il proprio indice senza rielaborare l'intera istantanea OLAMIP.

### 3.1 Scopo dei delta

I file delta aiutano i sistemi di IA a rimanere sincronizzati con le modifiche in tempo reale del sito web, quali:

* Nuove pagine.
* Pagine revisionate.
* Pagine ritirate.
* Nuove sezioni o sottosezioni.
* Modifiche alla gerarchia strutturale.

### 3.2 Operazioni delta

**Operazioni supportate:**

* `added`
* `updated`
* `removed`

**Regole:**

* Gli elementi `added` sono oggetti OLAMIP completi per il tipo interessato.
* Gli elementi `updated` possono essere parziali o completi.
* Gli elementi `removed` contengono solo `url`.
* `url` deve essere canonico e assoluto.
* Nessun URL deve apparire più di una volta nello stesso oggetto delta.

### 3.3 Struttura delta

Un oggetto delta uniforme deve includere tutti e tre gli array, anche quando sono vuoti:

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Regole a livello di file

Per i file OLAMIP-DELTA:

* `protocol` deve essere `"OLAMIP-DELTA"`.
* `version` deve seguire lo schema di versionamento documentato.
* `window_days`, se presente, deve essere un numero intero positivo.
* `deltas` non deve essere vuoto.
* Ogni oggetto delta deve includere una data ISO 8601.
* Gli oggetti delta devono essere ordinati in ordine cronologico crescente.

### 3.5 Finestra scorrevole (Rolling window)

Una finestra scorrevole conserva le modifiche recenti per un periodo definito, comunemente 7–30 giorni.

**Perché è utile:**

* Riduce il rischio di aggiornamenti persi.
* Rende più sicura l'acquisizione ritardata.
* Impedisce ai file delta di crescere indefinitamente.

**Indicazioni tipiche:**

* Aggiornamenti giornalieri: 7 giorni.
* Aggiornamenti settimanali: 14–30 giorni.
* Aggiornamenti mensili: 30–60 giorni.
* Siti ad alto volume: almeno 30 giorni.

### 3.6 File delta versionati

I delta versionati archiviano un giorno per file anziché una finestra scorrevole.

**Esempio:**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Questo approccio funziona bene per:

* Siti di notizie.
* Grandi cataloghi.
* Documentazione aggiornata frequentemente.

### 3.7 Rilevamento (Discovery)

Nel modello OLAMIP, `olamip.json` viene rilevato per primo tramite i tag di rilevamento standard, e `olamip-delta.json` può trovarsi nella stessa directory o tramite una convenzione di denominazione concordata.

Un approccio di implementazione sicuro è:

1. Rilevare prima `olamip.json`.
2. Controllare la stessa directory per eventuali file delta.
3. Applicare i delta scorrevoli o versionati in base alla strategia di pacchettizzazione scelta dal sito.

### 3.8 Relazione con l'istantanea di base

* `olamip.json` è l'istantanea completa autorevole.
* `olamip-delta.json` è il registro delle modifiche incrementali.
* I delta non sostituiscono l'istantanea completa.

### 3.9 Delta di sezione e sottosezione

Il protocollo delta si applica a sezioni e sottosezioni oltre che alle voci.

**Esempi:**

* `added` per nuove sezioni o sottosezioni.
* `updated` per sezioni o sottosezioni rinominate o revisionate.
* `removed` per sezioni o sottosezioni ritirate.

**Per aggiunte a livello di sezione:**

* Includere un oggetto sezione completo.
* Usare un URL assoluto canonico.
* Usare il `section_type` corretto.

**Per gli aggiornamenti:**

* Includere `url`.
* Includere solo i campi modificati, oppure l'oggetto completo.

**Per le rimozioni:**

* Includere solo `url`.

### 3.10 Best practice

* Collegare la generazione dei delta agli eventi del CMS o di deployment.
* Aggiornare i delta ogni volta che il contenuto cambia.
* Mantenere precisi i timestamp.
* Conservare un `olamip.json` completo e aggiornato.
* Usare URL canonici stabili.

---

## 4. MCP: Il Livello di Integrazione degli Agenti

MCP è un protocollo standardizzato per esporre strumenti, risorse e prompt ai client di IA. È più ampio del semplice recupero dati, ma dovrebbe comunque essere descritto come un protocollo di integrazione piuttosto che un runtime per agenti di uso generale.

MCP supporta comunemente:

* Rilevamento delle capacità (Capability discovery).
* Schemi di strumenti strutturati.
* Output strutturati.
* Interazione richiesta/risposta a livello di trasporto.
* Streaming o aggiornamenti di avanzamento supportati dal trasporto, ove applicabile.
* Risorse e prompt insieme agli strumenti.

Fonti recenti su MCP indicano inoltre una direzione più stateless nella revisione `2026-07-28`, con sessioni e inizializzazione rimosse dal core del protocollo.

---

## 5. Architettura degli Strumenti MCP per OLAMIP

### 5.1 Set di strumenti consigliato

| Strumento | Scopo |
| :--- | :--- |
| `get_olamip_snapshot` | Recuperare un'istantanea completa o un'istantanea parziale supportata. |
| `get_partial_snapshot` | Recuperare sezioni, voci o metadati specifici. |
| `get_olamip_delta` | Recuperare il file delta più recente. |
| `get_delta_since` | Recuperare gli aggiornamenti a partire da un determinato timestamp. |
| `list_sections` | Elencare la gerarchia OLAMIP. |
| `get_entry` | Recuperare una voce tramite URL canonico. |
| `resolve_url` | Recuperare l'HTML o il documento canonico per il grounding. |
| `get_metadata_only` | Restituire metadati leggeri per l'acquisizione. |
| `subscribe_deltas` | Flusso di lavoro di aggiornamento personalizzato facoltativo implementato dal server. |

### 5.2 Requisiti dello schema degli strumenti

Ogni strumento deve definire:

* Schema di input (Input schema).
* Schema di output (Output schema).
* Schema di errore (Error schema).
* Versione dello schema (Schema version).
* Supporto streaming, se applicabile.

### 5.3 Rilevamento delle capacità

Descrivere la gestione delle capacità MCP come rilevamento e selezione delle funzionalità.

Un client può chiedere se il server supporta:

* Streaming o notifiche di avanzamento.
* Recupero di istantanee parziali.
* Recupero dei delta per timestamp.
* Versioni specifiche dello schema.

Il server deve esporre solo le capacità che supporta effettivamente.

---

## 6. Implementazione di un Server MCP per OLAMIP

### 6.1 Ciclo di vita dell'implementazione

1. Definire gli strumenti.
2. Implementare i gestori (handler).
3. Dichiarare gli schemi e le capacità supportate.
4. Registrare gli strumenti nel server.
5. Distribuire (deploy) il server MCP.
6. Lasciare che il client si connetta.
7. Lasciare che il client rilevi le capacità.
8. Esporre gli strumenti per l'utilizzo.

### 6.2 Responsabilità del gestore (Handler)

Ogni handler deve:

* Validare l'input.
* Restituire output validati rispetto allo schema.
* Fornire errori strutturati.
* Rispettare i flag delle capacità supportate.
* Supportare il recupero parziale quando richiesto.
* Supportare lo streaming solo dove il trasporto e l'implementazione del server lo consentono.

### 6.3 Opzioni di distribuzione (Deployment)

Possibili destinazioni di deployment:

* VM cloud.
* Microservizio containerizzato.
* Backend CMS.
* Servizio di rete aziendale.
* Integrazione edge-side.

Finché il client può raggiungere il server e il trasporto scelto è supportato, gli strumenti possono essere rilevati e utilizzati.

---

## 7. Come i Sistemi di IA Usano MCP + OLAMIP

### 7.1 Sincronizzazione iniziale

1. Il client rileva le capacità supportate.
2. Recupera un'istantanea OLAMIP completa o parziale.
3. Costruisce un indice semantico locale.
4. Memorizza nella cache l'istantanea per un uso successivo.

### 7.2 Sincronizzazione incrementale

1. Il client recupera i delta dall'ultimo timestamp noto, se supportato.
2. Oppure interroga periodicamente il file delta più recente.
3. Applica gli aggiornamenti in ordine cronologico.

### 7.3 Recupero dei contenuti

1. Il client recupera l'HTML completo o il contenuto canonico tramite `resolve_url` quando è necessario un grounding più approfondito.
2. Può richiedere solo contenuti parziali se il server espone tale opzione.
3. Quindi esegue l'embedding, riassume o indicizza il contenuto.

### 7.4 Integrazione RAG

* I riepiloghi OLAMIP alimentano le pipeline di embedding e recupero.
* Gli URL canonici forniscono il grounding.
* I tag e le priorità aiutano il ranking.
* Le policy guidano ciò che dovrebbe o non dovrebbe essere acquisito.

### 7.5 Aggiornamenti continui

* I file delta aiutano a mantenere sincronizzato il sistema.
* Spesso è possibile ridurre la rielaborazione.
* La caching e i controlli di aggiornamento possono ridurre l'uso di banda e di calcolo.

---

## 8. Best practice per i webmaster

### 8.1 Qualità OLAMIP

* Mantenere un JSON pulito e validato.
* Mantenere i riepiloghi concisi.
* Usare URL canonici in modo coerente.
* Normalizzare i tag.
* Usare codici lingua BCP-47.

### 8.2 Gestione dei delta

* Automatizzare la generazione dei delta.
* Supportare il recupero delta per timestamp se necessario.
* Usare finestre scorrevoli se la semplicità operativa è importante.
* Mantenere deterministiche le regole di rimozione.

### 8.3 Best practice per il server MCP

* Usare nomi di strumenti descrittivi.
* Dichiarare esplicitamente le versioni dello schema.
* Restituire errori strutturati.
* Supportare lo streaming solo dove utile e supportato.
* Offrire endpoint per istantanee parziali in presenza di grandi insiemi di contenuti.
* Progettare per la caching lato client e la validazione dell'aggiornamento.

### 8.4 Prestazioni

* Usare ETag o timestamp ove appropriato.
* Comprimere le risposte di grandi dimensioni.
* Trasmettere in streaming i trasferimenti di grandi dimensioni se il trasporto e il server lo supportano.
* Preferire gli aggiornamenti incrementali ai ripetuti trasferimenti completi quando possibile.

---

## 9. Vantaggi architetturali

* **Nessuna scansione cieca:** Gli agenti conformi possono utilizzare interfacce strutturate anziché il rilevamento euristico.
* **Nessuno scraping euristico:** I riepiloghi OLAMIP forniscono direttamente il significato.
* **Meno ambiguità:** Gli URL canonici e le policy riducono gli errori di interpretazione.
* **Minor rischio di allucinazioni:** Le voci devono esistere nella fonte strutturata prima di essere trattate come autorevoli.
* **Grounding profondo opzionale:** L'HTML completo può comunque essere recuperato quando necessario.
* **Acquisizione deterministica:** I sistemi di IA ricevono dati prevedibili e validati.

---

## 10. Conclusione

MCP e OLAMIP possono formare le fondamenta di un'architettura web pronta per l'IA:

* **OLAMIP** fornisce la struttura semantica.
* **OLAMIP-DELTA** fornisce gli aggiornamenti incrementali.
* **MCP** fornisce un'interfaccia standardizzata per strumenti, risorse, rilevamento e accesso strutturato.

Insieme, possono aiutare i sistemi di IA a comprendere, indicizzare e recuperare i contenuti con maggiore affidabilità e minore ambiguità rispetto alla sola scansione cieca. Non eliminano la necessità di validazione, logica di aggiornamento o recupero di fallback, ma forniscono un modello di acquisizione molto più controllato.