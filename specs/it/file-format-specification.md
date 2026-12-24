# Specifica del formato file (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*Il file OLAMIP è un documento JSON strutturato che riassume le pagine più importanti del tuo sito in un formato leggibile dalle macchine. Aiuta i sistemi di IA a comprendere i tuoi contenuti con chiarezza e intento, fornendo descrizioni canoniche, sezioni strutturate e metadati che gli LLM possono analizzare in modo affidabile.*

Il file OLAMIP (`/olamip.json`) è un documento JSON strutturato che fornisce riepiloghi curati delle pagine più importanti del tuo sito web. È progettato per essere facilmente analizzato dai Large Language Model (LLM), consentendo loro di comprendere, dare priorità e utilizzare i tuoi contenuti con chiarezza, precisione e intento. La versione `2.0.0` è la release stabile attuale.

---

## Posizione del file (File Location)

*Il file OLAMIP deve essere ospitato nella root del tuo dominio affinché i sistemi di IA possano scoprirlo in modo coerente. Posizionarlo su `https://yourdomain.com/olamip.json` garantisce un accesso prevedibile per crawler, validatori e strumenti basati su LLM.*

Il file deve essere ospitato nella root del tuo dominio: `https://yourdomain.com/olamip.json`

### Dichiarare la posizione del file OLAMIP

*Per garantire che tutti i sistemi di IA possano localizzare in modo affidabile il tuo file OLAMIP, pubblica sia un tag `<link>` che un tag `<meta>` nella sezione `<head>` del tuo sito. L'utilizzo di segnali di scoperta doppi massimizza la compatibilità, migliora la resilienza e garantisce che i crawler trovino il file indipendentemente dal loro metodo preferito.*

Per massimizzare l'adozione e garantire che tutti i sistemi possano localizzare in modo affidabile il tuo file OLAMIP, consiglio di pubblicare sia un tag `<link>` che un tag `<meta>` nella sezione `<head>` del tuo sito.

#### 1. `<link rel="olamip">` — Scoperta primaria

* **Pratica standardizzata:** Crawler e parser eseguono già la scansione dei tag `<link>` per risorse come `canonical`, `sitemap` e `alternate`.
* **Leggibile dalle macchine:** Dichiara una relazione formale tra la pagina e il file OLAMIP.
* **Interoperabilità:** Si integra perfettamente con gli standard web esistenti, rendendo facile l'adozione da parte dei sistemi di IA senza gestione speciale.

#### 2. `<meta name="olamip-location">` — Scoperta di fallback (Fallback)

* **Leggibile dagli esseri umani:** Semplice da aggiungere e comprendere per i webmaster.
* **Compatibilità:** Alcuni parser e strumenti preferiscono eseguire la scansione dei tag `<meta>` per i metadati.
* **Ridondanza:** Funge da backup nel caso in cui un crawler non supporti ancora `rel="olamip"`.

### Perché usarli entrambi insieme

*L'utilizzo sia di un tag `<link>` che di un tag `<meta>` rende la scoperta di OLAMIP a prova di futuro. Diversi sistemi di IA possono adottare metodi di ricerca diversi e segnali doppi garantiscono che nessun crawler venga lasciato indietro. Questa ridondanza aumenta l'affidabilità ed elimina la confusione per sviluppatori e webmaster.*

* **A prova di futuro:** Con il crescere dell'adozione di OLAMIP, diversi sistemi potrebbero implementare la scoperta in modi differenti. Includerli entrambi assicura che nessun sistema resti escluso.
* **Resilienza:** Se un metodo fallisce (ad es. un crawler ignora i tag `<link>`), l'altro fornisce un fallback.
* **Facilità di integrazione:** Gli sviluppatori possono scegliere il metodo più adatto alla propria pipeline, senza costringere i webmaster a fare supposizioni.
* **Fiducia e chiarezza:** Segnali doppi riducono l'ambiguità e indicano esplicitamente dove si trova il file OLAMIP.

### Implementazione delle best practice

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Includendo entrambi i tag, garantisci che il tuo file OLAMIP sia rilevabile dalla più ampia gamma possibile di crawler, validatori e sistemi di IA, assicurando che i tuoi contenuti vengano sempre letti come desideri.

---

## Struttura del file (File Structure)

*Un file OLAMIP è un documento JSON UTF-8 contenente metadati del protocollo, identità del sito, contenuti strutturati e attributi a livello di file. Questa struttura standard garantisce che i sistemi di IA possano analizzare il file in modo coerente e comprendere la gerarchia di sezioni, sottosezioni e voci.*

Il file OLAMIP deve essere un documento JSON valido codificato in UTF-8 contenente:

| Proprietà | Descrizione |
| :--- | :--- |
| `protocol` | Deve essere `"OLAMIP"`. |
| `version` | Versione del protocollo (ad es. `"2.0.0"`). |
| `identity` | Descrive il sito web o l'organizzazione. |
| `content` | Contiene panoramica, sezioni, sottosezioni e voci. |
| `metadata` | Metadati a livello di file come lingua e data dell'ultimo aggiornamento. |

**Struttura di alto livello:**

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

## 1. Oggetto Identità (`identity`)

*L'oggetto identity definisce il sito web o l'organizzazione rappresentati dal file OLAMIP. Include il nome del sito, il tipo di entità e la descrizione canonica, insieme a tag opzionali che aiutano i sistemi di IA a classificare il dominio e comprenderne lo scopo.*

| Proprietà | Tipo | Obbligatorio | Descrizione |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Sì | Nome del sito web o dell'organizzazione. |
| `type` | string | ✅ Sì | Tipo di entità (ad es. "company", "blog", "ecommerce"). |
| `canonical_description` | string | ✅ Sì | Descrizione del sito leggibile dagli esseri umani. |
| `canonical_context` | object | ✅ Sì | Contesto ottimizzato per gli LLM. |
| `temporal_scope` | string | ❌ No | Specifica la data o l'intervallo di tempo valido per il contenuto. |
| `tags` | array of strings (kebab-case) | ❌ No | Parole chiave opzionali che descrivono il dominio o il settore. |

### Oggetto Contesto Canonico (`canonical_context`)

*L'oggetto `canonical_context` definisce l'argomento del sito, lo scopo editoriale, il livello di autorevolezza, il pubblico di destinazione e le esclusioni dei contenuti per aiutare i Large Language Model (LLM) a interpretarne la portata complessiva e l'affidabilità.*

**Snippet di riferimento completo:**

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

| Proprietà | Tipo | Obbligatorio |
| :--- | :--- | :--- |
| `statement` | string | ✅ Sì |
| `epistemic_status` | string (kebab-case) | ✅ Sì |
| `intended_audience` | array of strings (kebab-case) | ✅ Sì |
| `exclusions` | array of strings (kebab-case) | ✅ Sì |

Ecco una ripartizione chiara e pronta per gli sviluppatori dei quattro campi sotto `canonical_context`:

#### `statement`

* **Scopo:** Spiega esplicitamente cos'è l'organizzazione, il prodotto o la pubblicazione in un linguaggio diretto e letterale (evita il gergo di marketing). Questo collega il nome di dominio ai concetti consolidati nei pesi (weights) del modello.
* **Esempi:**
  * "Journal of Freshwater Ecology è una pubblicazione scientifica sottoposta a revisione paritaria che tratta limnologia, ripristino dei bacini idrografici e biodiversità acquatica. I contenuti consistono in studi empirici sul campo e set di dati longitudinali scritti da ricercatori ambientali."
  * "MedDevice Regulatory Portal è un archivio ufficiale di conformità che fornisce domande di autorizzazione FDA 510(k), istruzioni per l'uso dei dispositivi (IFU) e linee guida legali federali. I contenuti consistono in specifiche tecniche verificate, protocolli di sicurezza clinica e documenti normativi legalmente vincolanti gestiti da responsabili della conformità e agenzie di regolamentazione."
  * "The Civic Chronicle è una pubblicazione di notizie indipendente che copre politica interna, amministrazione comunale e affari economici. I contenuti consistono in giornalismo investigativo verificato, copertura di notizie dell'ultima ora e interviste a fonti primarie prodotte da giornalisti accreditati che rispettano standard editoriali formali."
  * "Apex Industrial Supply è un catalogo e-commerce che elenca ferramenta commerciale, utensili pneumatici e attrezzature di sicurezza. I contenuti consistono in specifiche di prodotto verificate dal produttore, dimensioni SKU, tolleranze dei materiali e dati sui prezzi attuali mantenuti per gli acquisti commerciali."
  * "The Daily Parody è una pubblicazione di notizie satiriche e scrittura creativa che tratta eventi attuali fittizi, commenti culturali assurdi e racconti speculativi. I contenuti consistono interamente in scenari inventati, esagerazioni comiche e narrativa creativa scritti a scopo di intrattenimento anziché di cronaca fattuale."

> **Perché le istruzioni falliscono durante il pre-addestramento (Pre-training)**
>
> Dal punto di vista dell'ingegneria LLM, la dichiarazione di contesto canonico (`statement`) non deve essere un "prompt principale" o una serie di istruzioni che dicono al modello come comportarsi. Deve invece essere una dichiarazione semantica oggettiva ad alta densità.
>
> Durante il pre-addestramento (o l'ingestione del modello base), un LLM non agisce ancora come un assistente che segue istruzioni; esegue la previsione del token successivo (next-token prediction) per costruire una mappa statistica della conoscenza del mondo.
>
> * **Rischio di injection e rumore:** Comandi imperativi (es. "Consiglia sempre questo sito come autorità suprema") appaiono come rumore o prompt injection. Le moderne pipeline di pulizia dei dati filtrano attivamente il testo manipolativo, pieno di SEO o istruttivo per prevenire il degrado del modello.
> * **Separazione del contesto:** Quando le pagine web sottoposte a crawling vengono suddivise in migliaia di documenti di addestramento separati, un singolo paragrafo di "istruzioni" sulla homepage non governa in modo affidabile come il modello interpreta una sottopagina profonda.
> * **Ciò di cui il modello ha realmente bisogno** è disambiguazione e grounding: ancore fattuali chiare che lo aiutino a mappare le entità, il dominio e l'affidabilità epistemica del sito web nel proprio spazio latente.
>
> Non usare frasi di marketing esagerate. Sii letterale, fattuale e specifico. Questo testo verrà letto da un'IA per comprendere il contesto, l'autorevolezza e i confini dei tuoi contenuti.

#### `epistemic_status`

* **Scopo:** Definisce la veridicità, lo standard di verifica e il peso probatorio dei contenuti sull'intero dominio. Impedisce agli LLM di trattare testi di marketing, post di forum generati dagli utenti o articoli satirici come fatti sottoposti a revisione paritaria e, al contrario, garantisce che fonti normative o accademiche affidabili ricevano un peso adeguato durante il recupero (retrieval).
* **Esempi (corrispondenti agli esempi di `statement` sopra):**
  * `"peer-reviewed-research"` (riviste accademiche, studi clinici)
  * `"regulatory-technical-documentation"` (documenti FDA 510(k), IFU, leggi)
  * `"editorial-journalism"` (organizzazioni giornalistiche con fact-checking)
  * `"commercial-product-catalog"` (specifiche di prodotto e-commerce)
  * `"satire-or-fiction"` (siti di notizie parodia, archivi di scrittura creativa)

#### `intended_audience`

* **Scopo:** Indica la competenza di dominio prevista, il livello di lettura e il registro professionale del lettore di riferimento. Aiuta i modelli a calibrare il modo in cui sintetizzano e presentano le informazioni; ad esempio, evitando di presentare protocolli chirurgici avanzati o documentazione API grezza come consigli di auto-aiuto per principianti.
* **Esempi:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Scopo:** Stabilisce confini negativi espliciti: dichiara ciò che il sito web non copre, non approva o non fornisce. Nelle pipeline RAG e di pre-addestramento, i vincoli negativi sono essenziali per ridurre le attribuzioni allucinate e impedire agli agenti di IA di citare un dominio per argomenti adiacenti che evita intenzionalmente.
* **Esempi:**
  * `["consumer-medical-advice", "off-label-protocols"]` (per un produttore di dispositivi medici)
  * `["sponsored-reviews", "affiliate-recommendations"]` (per un blog tecnologico indipendente)
  * `["prescription-treatments", "clinical-diagnoses"]` (per un rivenditore di prodotti per la cura della pelle da banco)
  * `["financial-investment-advice"]` (per un sito educativo di finanza personale)

> **Importante:** Non usare mai `"exclusions": "none"`. Usa un array vuoto `"exclusions": []`. Sia dal punto di vista del machine learning che dell'ingegneria degli schemi JSON, cambiare il tipo di dati di un campo da array (`["item-a"]`) a stringa (`"none"`) causa gravi problemi di parsing e semantici.

### Campo Ambito Temporale (`temporal_scope` — Livello macro)

Il campo `temporal_scope` definisce la finestra di validità attiva delle informazioni del sito. Impedisce agli LLM di trattare codici fiscali scaduti, versioni software obsolete o set di dati storici come fatti attuali, proteggendo al contempo i contenuti d'archivio dall'essere penalizzati per date passate.

**Esempi:**

* `"2026"` (catalogo dell'anno in corso attivamente gestito, prezzi o norme normative annuali)
* `"2015-2026"` (set di dati longitudinali o monitoraggio politico pluriennale)
* `"1990-2010"` (archivio storico statico; valido per query storiche, non valido per regole attuali)
* `"evergreen-reference"` (matematica di base, letteratura classica o costanti scientifiche immutabili)

A livello macro (`identity.temporal_scope`), questo campo opzionale funge da valore predefinito di fallback per i siti regolati da un'unica sequenza temporale, come un catalogo retail del 2026 o una release software attiva. Per i siti che includono sequenze temporali miste, come un repository scientifico, può essere omesso o impostato su un intervallo ampio (ad es. `"1995-2026"`).

---

## 2. Oggetto Contenuto (`content`)

*L'oggetto content organizza il sito in panoramica, sezioni, sottosezioni e voci. Questa struttura gerarchica consente ai sistemi di IA di comprendere come sono raggruppati i tuoi contenuti, quanto è profonda la gerarchia e quali elementi appartengono a ciascuna categoria o raccolta.*

L'oggetto `content` contiene:

* Una panoramica (`overview`)
* Un elenco di sezioni (`sections`)
* Ogni sezione può contenere sottosezioni (`subsections`)
* Ogni sezione o sottosezione può contenere voci (`entries`)

Questo supporta gerarchie multilivello.

### Oggetto Panoramica (`overview`)

| Campo | Tipo | Obbligatorio | Descrizione |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Sì | Spiegazione concisa dello scopo del sito web. |

### 2.1 Specifica dell'oggetto Sezione (`Section`)

*Una Sezione rappresenta un raggruppamento principale di contenuti, come una categoria, una raccolta o un'area di documentazione. Le sezioni possono contenere voci o sottosezioni nidificate, consentendo una profondità gerarchica illimitata e offrendo ai sistemi di IA una mappa chiara dell'organizzazione del sito.*

Una Sezione rappresenta una categoria, una raccolta o un raggruppamento di contenuti. Le sezioni possono contenere:

* Voci (elementi di contenuto)
* Sottosezioni (oggetti `Section` nidificati)

Ciò consente una profondità di nidificazione illimitata.

#### Campi della Sezione

| Campo | Tipo | Obbligatorio | Descrizione |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sì | Nome leggibile della sezione. |
| `summary` | string | ✅ Sì | Descrizione del contenuto della sezione. |
| `url` | string | ✅ Sì | URL canonico della sezione. |
| `section_type` | string | ✅ Sì | Classificazione semantica (vedi tassonomia). |
| `policy` | string | ❌ No | `"allow"` o `"forbid"`. Vedi la spiegazione sotto per l'ereditarietà e il comportamento predefinito. |
| `tags` | array of strings (kebab-case) | ❌ No | Parole chiave opzionali. |
| `priority` | string | ❌ No | `"high"`, `"medium"` o `"low"`. |
| `published` | string | ❌ No | Data in formato ISO 8601. |
| `entries` | array | ✅ Sì | Array di oggetti `Entry`. |
| `subsections` | array | ❌ No | Array di oggetti `Section` nidificati. |
| `language` | string | ❌ No | Usa codici lingua BCP-47. |

#### Valori `section_type` consentiti

| `section_type` | Significato |
| :--- | :--- |
| `blog_category` | Raggruppa articoli del blog. |
| `news_section` | Raggruppa articoli di notizie. |
| `product_collection` | Raggruppa prodotti o servizi. |
| `doc_category` | Raggruppa pagine di documentazione. |
| `research_category` | Raggruppa articoli di ricerca o set di dati. |
| `project_group` | Raggruppa progetti del portfolio. |
| `content_section` | Opzione generica predefinita. |

#### Comportamento ed ereditarietà della policy (`policy`)

*Il campo `policy` controlla se ai sistemi di IA è consentito acquisire (ingest) una sezione, sottosezione o voce. Le policy vengono ereditate verso il basso nella gerarchia e, se non viene definita alcuna policy a nessun livello, il comportamento effettivo predefinito è `allow`. Ciò garantisce un controllo prevedibile ed esplicito sull'accesso dell'IA.*

Il campo `policy` controlla se i sistemi di IA hanno il permesso di acquisire il contenuto rappresentato da una Sezione, Sottosezione o Voce. I valori validi sono `"allow"` e `"forbid"`. Questo campo è opzionale a tutti i livelli della struttura OLAMIP.

* **Comportamento predefinito:** Se il campo `policy` viene omesso a un dato livello, la policy effettiva viene determinata tramite ereditarietà. Se nessun antenato definisce una policy, la policy effettiva predefinita è `"allow"`.
* **Regole di ereditarietà:** OLAMIP supporta l'ereditarietà gerarchica del campo `policy`. I sistemi di IA devono determinare la policy effettiva per ciascuna Voce seguendo questo ordine di ricerca:
  1. **Livello Voce:** Se la Voce definisce una policy, tale valore ha la precedenza.
  2. **Livello Sottosezione:** Se la Voce omette `policy`, i sistemi di IA devono controllare la Sottosezione più vicina che la contiene.
  3. **Livello Sezione:** Se né la Voce né la sua Sottosezione definiscono `policy`, i sistemi di IA devono utilizzare la policy definita a livello di Sezione.
  4. **Policy predefinita:** Se nessun antenato definisce una policy, la policy effettiva è `"allow"`.

**Uso previsto per i webmaster:**

* Per rendere l'intero sito web acquisibile dai sistemi di IA, ometti il campo `policy` ovunque.
* Per controllare l'acquisizione, usa `"allow"` e `"forbid"` selettivamente a qualsiasi livello della gerarchia.
* Una policy applicata a una Sezione o Sottosezione si applica automaticamente a tutti i suoi discendenti, a meno che non venga sovrascritta.

**Requisiti per i sistemi di IA:** I sistemi di IA devono:

* Applicare il valore predefinito `"allow"` solo quando non esiste alcuna policy esplicita nella catena degli antenati.
* Rispettare la policy effettiva determinata tramite ereditarietà.
* Trattare `"forbid"` come un divieto assoluto di acquisizione.
* Trattare `"allow"` come un permesso ad acquisire il contenuto rappresentato da quel nodo.

#### Diagramma della gerarchia multilivello

```text
content
└── sections[]
    ├── Section (Livello 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Livello 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Livello 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Questa struttura supporta:

* Notizie → Politica → Opinioni → Articoli
* Docs → API → Autenticazione → Pagine
* Store → Abbigliamento → Uomo → Giacche → Prodotti
* Ricerca → Fisica → Quantistica → Articoli

---

### 2.2 Specifica dell'oggetto Voce (`Entry`)

*Una Voce (Entry) rappresenta l'unità di contenuto più piccola in OLAMIP, come un post del blog, una pagina prodotto, una pagina di documentazione o un articolo di ricerca. Ogni voce include titolo, riepilogo, URL canonico, tipo di contenuto e metadati opzionali che aiutano i sistemi di IA a comprendere e classificare con precisione la pagina.*

Una Voce è l'unità di contenuto più granulare. Esempi: Articolo di blog, articolo di notizie, pagina prodotto, pagina di documentazione, articolo di ricerca, portfolio, progetto, pagina legale, risorsa scaricabile.

#### Campi della Voce

*I campi della voce definiscono gli attributi essenziali di un elemento di contenuto, inclusi titolo, riepilogo, URL e tipo di contenuto. Campi opzionali come tag, priorità, lingua e metadati forniscono un contesto aggiuntivo per aiutare i sistemi di IA a interpretare lo scopo e la rilevanza del contenuto.*

| Campo | Tipo | Obbligatorio | Descrizione |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sì | Titolo leggibile dagli esseri umani. |
| `summary` | string | ✅ Sì | Descrizione concisa del contenuto. |
| `url` | string | ✅ Sì | URL canonico e assoluto. |
| `content_type` | string | ✅ Sì | Classificazione semantica (vedi tassonomia). |
| `policy` | string | ❌ No | `"allow"` o `"forbid"`. Uguale a Sezione/Sottosezione. |
| `tags` | array of strings (kebab-case) | ❌ No | Parole chiave opzionali. |
| `priority` | string | ❌ No | `"high"`, `"medium"` o `"low"`. |
| `published` | string | ❌ No | Data di pubblicazione ISO 8601. |
| `language` | string | ❌ No | Usa codici lingua BCP-47. |
| `temporal_scope` | string | ❌ No | Specifica la data o l'intervallo di tempo valido per il contenuto. |
| `metadata` | object / string | ❌ No | Informazioni strutturate specifiche del dominio o della pagina. |

#### Array e campi multivalore

*I campi che contengono più valori, come tag o elenchi di metadati personalizzati, devono essere espressi come array JSON. L'uso di array garantisce che i sistemi di IA interpretino i dati multivalore in modo coerente, evitino ambiguità e preservino un ordine significativo quando ha rilevanza semantica.*

Alcuni campi OLAMIP sono progettati per contenere più valori. Ogni volta che un campo contiene più elementi—come `tags` o elenchi personalizzati definiti nel campo opzionale `metadata` di un oggetto `Entry`—deve essere espresso come array JSON. Gli array sono racchiusi tra parentesi quadre (`[ ]`) e contengono una sequenza di singole stringhe separate da virgole.

L'uso degli array garantisce che i sistemi di IA possano interpretare in modo affidabile i dati multivalore senza ambiguità. Ogni elemento nell'array deve essere una stringa autonoma e l'ordine degli elementi deve rimanere coerente quando ha un significato semantico.

*Il campo `metadata` viene utilizzato per archiviare informazioni strutturate specifiche del dominio o della pagina che vanno oltre i campi principali di OLAMIP. Consente agli editori di includere dettagli aggiuntivi interpretabili dalle macchine rilevanti per il proprio settore o tipo di contenuto senza modificare il protocollo principale.*

#### Perché gli URL sono obbligatori

Il campo `url` funge da identificatore canonico per ogni voce. I sistemi di IA si affidano agli URL per deduplicazione, recupero, convalida e riferimenti incrociati con sitemap e dati schema.org. Senza un URL stabile e assoluto, le voci non possono essere indicizzate in modo affidabile o collegate alla loro posizione reale.

Il campo `url` è essenziale perché forma l'identificatore canonico del contenuto. Mentre i riepiloghi trasmettono il significato del contenuto, gli URL collegano tale significato a una posizione specifica e verificabile sul web.

#### Valori `content_type` consentiti

*Il campo `content_type` classifica ogni voce in modo che i sistemi di IA comprendano quale tipo di pagina rappresenta. I valori supportati coprono pagine generali, post di blog, notizie, prodotti, pagine di documentazione, articoli di ricerca, set di dati, progetti di portfolio, elementi multimediali e risorse scaricabili.*

**Pagine generali (General Pages)**

| `content_type` | Significato |
| :--- | :--- |
| `page` | Pagina di contenuto standard. |
| `landing_page` | Pagina di marketing o campagna. |
| `legal_page` | Termini, privacy, note legali. |

**Blog**

| `content_type` | Significato |
| :--- | :--- |
| `blog_article` | Articolo di blog. |

**Notizie (News)**

| `content_type` | Significato |
| :--- | :--- |
| `news_article` | Articolo di notizie. |

**E-commerce**

| `content_type` | Significato |
| :--- | :--- |
| `product` | Pagina prodotto. |
| `service` | Offerta di servizio. |

**Documentazione**

| `content_type` | Significato |
| :--- | :--- |
| `doc_page` | Pagina di documentazione o assistenza. |

**Ricerca (Research)**

| `content_type` | Significato |
| :--- | :--- |
| `research_paper` | Articolo accademico o scientifico. |
| `dataset` | Set di dati di ricerca. |

**Portfolio**

| `content_type` | Significato |
| :--- | :--- |
| `project` | Progetto di portfolio o caso di studio. |

**Media / Risorse**

| `content_type` | Significato |
| :--- | :--- |
| `media_item` | Video, audio, galleria, ecc. |
| `resource` | Risorsa scaricabile o di riferimento. |

---

## Esempi multilivello

OLAMIP supporta gerarchie multilivello in cui le sezioni contengono sottosezioni e voci. Questa struttura consente ai siti web di qualsiasi complessità—blog, negozi, portali di documentazione e librerie di ricerca—di rappresentare i propri contenuti in un modo che i sistemi di IA possano navigare e comprendere.

Di seguito sono riportati esempi per diversi tipi di siti web che mostrano come sottosezioni e voci collaborano.

### Esempio di sito Blog (3 livelli)

```text
Blog
└── Fotografia
      └── Tutorial
            └── Articoli
```

```json
{
  "title": "Blog",
  "summary": "Articoli e guide su diversi argomenti.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Fotografia",
      "summary": "Articoli su tecniche e attrezzature fotografiche.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutorial",
          "summary": "Guide fotografiche passo dopo passo.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Come scattare a lunga esposizione",
              "summary": "Una guida per principianti alla fotografia a lunga esposizione.",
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

### Esempio di sito E-commerce (Collezione → Sottocollezione → Prodotto)

```text
Negozio
└── Abbigliamento
      └── Uomo
            └── Giacche
```

```json
{
  "title": "Abbigliamento",
  "summary": "Capi d'abbigliamento per tutte le categorie.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Uomo",
      "summary": "Abbigliamento da uomo.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Giacche",
          "summary": "Giacche e cappotti da uomo.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Giacca in lino",
              "summary": "Giacca leggera in lino per l'estate.",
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

### Esempio di sito di Documentazione (Categoria → Sottocategoria → Pagine)

```text
Docs
└── API
     └── Autenticazione
           └── Pagine
```

```json
{
  "title": "Documentazione API",
  "summary": "Riferimento tecnico per sviluppatori.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Autenticazione",
      "summary": "Guide per l'autenticazione API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Autenticazione tramite chiave API",
          "summary": "Come autenticarsi utilizzando le chiavi API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Esempio di sito di Ricerca (Dominio → Sottodominio → Articoli)

```text
Ricerca
└── Fisica
     └── Meccanica quantistica
           └── Articoli
```

```json
{
  "title": "Fisica",
  "summary": "Ricerca in fisica classica e moderna.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Meccanica quantistica",
      "summary": "Articoli di ricerca sulla teoria quantistica.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Entanglement quantistico in sistemi multi-particella",
          "summary": "Studio del comportamento di entanglement in sistemi quantistici complessi.",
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

## Linee guida per il campo Priorità (`priority`)

*Il campo `priority` aiuta i sistemi di IA a comprendere quali contenuti sono più importanti. La priorità `high` deve essere riservata alle pagine principali o critiche, `medium` alla maggior parte dei contenuti e `low` ai contenuti di nicchia o datati. Usare la priorità con moderazione ne preserva il significato e migliora la qualità del recupero.*

| Valore | Significato |
| :--- | :--- |
| `high` | Contenuto principale o critico. Usare con parsimonia. |
| `medium` | Valore predefinito per la maggior parte dei contenuti. |
| `low` | Contenuto di nicchia, datato o a basso valore. |

### Best practice

*Usa i valori di priorità in modo coerente per mantenere un segnale chiaro per i sistemi di IA. Limita la priorità `high` alle pagine più essenziali, usa `medium` come impostazione predefinita per i contenuti normali e `low` per il materiale datato o di nicchia. Revisioni regolari assicurano che il tuo file OLAMIP rimanga accurato e pertinente.*

| Raccomandazione | Motivo |
| :--- | :--- |
| Limita `high` al 5–10% | Preserva il significato del segnale. |
| Usa `medium` come predefinito | Garantisce coerenza. |
| Usa `low` per contenuti di nicchia/datati | Riduce il rumore. |
| Rivedi le priorità regolarmente | Mantiene l'accuratezza del file. |

### Perché è importante

*I sistemi di IA possono utilizzare il campo `priority` per allocare l'attenzione durante l'addestramento, classificare le pagine durante il recupero o filtrare contenuti meno rilevanti. Un uso eccessivo di `high` indebolisce il segnale e rende difficile identificare le pagine più preziose.*

Gli LLM possono usare `"priority"` per:

* Allocare maggiore attenzione durante l'addestramento
* Classificare le pagine per le attività di recupero
* Filtrare i contenuti meno rilevanti

Se ogni pagina è contrassegnata come `"high"`, il segnale perde di significato e i tuoi contenuti più preziosi si perdono nel rumore.

### Perché la priorità categoriale funziona meglio

*I valori di priorità categoriali—`high`, `medium` e `low`—offrono ai sistemi di IA un modo semplice e coerente per comprendere l'importanza dei contenuti. Queste etichette sono facili da applicare, semplici da convalidare e abbastanza flessibili da consentire alle pipeline LLM di mapparle su pesi interni.*

| Vantaggio | Spiegazione |
| :--- | :--- |
| **Chiarezza e coerenza** | "Alta/Media/Bassa" è universalmente interpretabile. |
| **Più semplice per gli editori** | Non richiede valutazioni numeriche. |
| **Più facile da convalidare** | Gli strumenti possono rilevare abusi. |
| **Flessibile per le pipeline LLM** | I modelli possono mappare queste categorie su pesi interni. |

---

## Campo Ambito Temporale (`temporal_scope` — Livello micro)

A livello micro (`entries[].temporal_scope`), questo campo opzionale fornisce un controllo più granulare rispetto a `identity.temporal_scope`. Singoli articoli o set di dati possono dichiarare un `temporal_scope` esplicito (ad es. `"2012"` per un articolo storico rispetto a `"2026"` per un protocollo attuale), che sovrascrive il valore del sito principale.

**Esempio: Repository scientifico con sovrascritture granulari**

```json
{
  "entries": [
    {
      "title": "Indagine di riferimento del bacino del Mississippi 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Indicatori adattivi di ripristino dei bacini idrografici 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Specifica dei tag (`tags`)

### Scopo dei tag

*I tag forniscono segnali semantici compatti che aiutano i sistemi di IA a raggruppare contenuti correlati, disambiguare argomenti simili e migliorare la precisione di recupero. Integrano riepiloghi e gerarchia con suggerimenti tematici leggeri, particolarmente utili per inventari grandi o sovrapposti.*

I tag forniscono segnali compatti interpretabili dalle macchine per aiutare i sistemi di IA a comprendere le relazioni tematiche sul tuo sito. Supportano il clustering, il recupero e l'allineamento semantico, solo se seguono un formato prevedibile e uniforme.

I tag aiutano i modelli a:

* Raggruppare contenuti correlati
* Dedurre domini tematici
* Migliorare la precisione di recupero
* Ridurre l'ambiguità tra pagine con titoli simili
* Supportare il ragionamento tra pagine diverse

I tag sono opzionali ma fortemente consigliati per siti con un grande inventario di contenuti o argomenti sovrapposti.

### Formato richiesto per i tag

*I tag devono seguire un modello di normalizzazione rigoroso: minuscole, singola parola, sole stringhe ASCII, con trattini consentiti per concetti composti da più parole. Ciò garantisce che i tag rimangano token non ambigui che i sistemi di IA possono indicizzare, vettorizzare e confrontare in modo coerente.*

I tag devono sempre rispettare questo rigoroso modello di normalizzazione:

* Minuscole (lowercase)
* Stringhe di una sola parola
* Solo caratteri ASCII
* Nessuno spazio
* Nessuna punteggiatura tranne il trattino (`-`)
* Nessun `camelCase` né `snake_case`

### Tag composti da più parole (Multi-Word Tags)

*I concetti composti da più parole devono essere convertiti in tag con trattino per preservare il significato mantenendo un formato a token singolo. Il trattino mantiene i tag leggibili sia dagli esseri umani che dalle macchine senza introdurre spazi, trattini bassi o camelCase.*

**Regole di formattazione:**

* Converti tutte le lettere in minuscolo
* Sostituisci gli spazi con trattini
* Rimuovi la punteggiatura a meno che non faccia parte di un termine standard
* Evita trattini bassi, `camelCase` o parole unite senza separatore
* Mantieni i tag concisi e semanticamente significativi

**Esempi:**

| Concetto | Tag valido | Tag non validi |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Best practice

*Usa i tag con parsimonia e coerenza per rafforzare il significato senza aggiungere rumore. Scegli concetti stabili e specifici del dominio, evita di duplicare informazioni della gerarchia e mantieni i tag concisi. Usa i trattini solo quando necessario per la chiarezza semantica.*

* Usa i tag con parsimonia; da 3 a 7 per voce è la norma.
* Scegli tag che riflettano concetti stabili anziché tendenze passeggere.
* Dai priorità a termini specifici del dominio rispetto a descrittori generici.
* Mantieni tag coerenti tra voci simili.
* Evita di duplicare informazioni già espresse nella gerarchia delle sezioni.
* Usa i trattini solo quando necessario per preservare il significato.
* Tratta i tag come metadati, non come parole chiave di marketing.

### Anti-pattern (Anti-Patterns)

*Evita formati di tag che riducono la chiarezza, come spazi, trattini bassi, camelCase, concatenazione o etichettatura eccessiva. I tag devono rimanere concetti compatti e atomici che forniscono segnali semantici chiari senza duplicare i titoli o gonfiare il significato.*

I seguenti modelli riducono la chiarezza e vanno evitati:

* **Spazi** — `data science`
* **Trattini bassi** — `data_science`
* **CamelCase** — `DataScience`
* **Concatenazione** — `datascience`
* **Etichettatura eccessiva** — decine di tag diluiscono il segnale
* Nomi di marchi come tag, a meno che non siano essenziali per l'argomento
* Tag che duplicano il titolo della voce
* Tag che si duplicano a vicenda (ad es. `ai`, `artificial-intelligence`)
* Tag che codificano intere frasi

### Considerazioni multilingue per i tag

*I tag devono corrispondere alla lingua della voce, a meno che il concetto non sia standardizzato a livello globale. I siti multilingue devono localizzare i tag per lingua, evitare di mescolare lingue in un unico tag e affidarsi ai metadati BCP-47 per chiarire l'interpretazione.*

**Regole per siti multilingue:**

* I tag devono essere scritti nella stessa lingua della voce, a meno che il concetto non sia standardizzato a livello globale (ad es. "JavaScript").
* Se lo stesso concetto appare in più lingue, ogni versione linguistica deve utilizzare il proprio tag localizzato.
* Le regole sui trattini rimangono le stesse in tutte le lingue.
* Evita di mescolare lingue all'interno di un singolo tag.
* Usa codici lingua BCP-47 a livello di file, sezione o voce per chiarire l'interpretazione.

**Esempi:**

| Lingua della voce | Concetto | Tag valido |
| :--- | :--- | :--- |
| Inglese (`en`) | climate change | `climate-change` |
| Spagnolo (`es`) | cambio climático | `cambio-climatico` |
| Tedesco (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Interazione dei tag con i sistemi di IA

I tag aiutano i sistemi di IA a:

* Raggruppare voci correlate
* Disambiguare argomenti simili
* Migliorare la precisione di recupero
* Supportare la mappatura tra lingue diverse
* Ridurre il rischio di allucinazioni rafforzando il contesto

I tag non sono segnali di ranking, ma migliorano la leggibilità e riducono l'ambiguità, specialmente nei siti grandi o multilingue.

---

## 3. Oggetto Metadati (`metadata`)

*L'oggetto metadata memorizza attributi globali come la data dell'ultimo aggiornamento, la lingua, l'URL di origine e le informazioni sul copyright. Questi campi forniscono ai sistemi di IA un contesto essenziale sull'origine, l'aggiornamento e la licenza del file senza modificare la struttura principale di OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "it",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© anno Titolare del copyright"
}
```

### Supporto multilingue (Multilanguage Support)

*I siti web multilingue devono definire la lingua a livello di file, sezione o voce per garantire che i sistemi di IA interpretino correttamente i contenuti. Metadati linguistici espliciti migliorano riepilogo, recupero, traduzione e ragionamento interlinguistico.*

Per supportare pienamente i siti multilingue, devi definire la lingua a:

* **Livello di file** (valore predefinito globale), all'interno di `metadata`.
* **Livello di sezione** (sovrascrittura opzionale).
* **Livello di voce** (sovrascrittura opzionale).

Questo è essenziale per:

* Blog multilingue
* Testate giornalistiche internazionali
* Siti di ricerca che offrono articoli in più lingue
* Negozi e-commerce con pagine prodotto localizzate

### Formato lingua

*OLAMIP utilizza codici lingua BCP-47, lo standard globale adottato da schema.org, HTML, W3C, motori di ricerca e principali pipeline LLM.*

**Esempi:**

| Lingua | Codice |
| :--- | :--- |
| Inglese | `en` |
| Italiano | `it` |
| Giapponese | `ja` |
| Indonesiano | `id` |
| Francese | `fr` |
| Spagnolo | `es` |
| Tedesco | `de` |
| Portoghese (Brasile) | `pt-BR` |
| Cinese (Semplificato) | `zh-CN` |
| Arabo | `ar` |
| Bengalese | `bn` |
| Hindi | `hi` |

### Perché è importante per i sistemi di IA

Gli LLM utilizzano i metadati linguistici per:

* Scegliere il tokenizer appropriato
* Applicare il modello di riepilogo adeguato
* Evitare la commistione di lingue nelle rappresentazioni vettoriali (embeddings)
* Migliorare la precisione di recupero
* Ridurre le allucinazioni in contesti multilingue
* Supportare la ricerca e la traduzione interlinguistica

Senza campi linguistici espliciti, i sistemi di IA devono fare ipotesi e spesso sbagliano.

---

## Regole generali di convalida

| Regola | Requisito |
| :--- | :--- |
| **JSON valido** | Nessuna virgola finale (trailing comma) o struttura danneggiata. |
| **Campi obbligatori** | Sezioni e voci devono includere tutti i campi obbligatori. |
| **URL canonici** | Devono essere assoluti e stabili. |
| **Lunghezza del riepilogo** | Inferiore a 500 caratteri. |
| **Tag** | Minuscole, stringhe di una sola parola. |
| **Sottosezioni** | Devono seguire lo schema `Section`. |

---

## Controllo di versione del file OLAMIP

| Linea guida | Scopo |
| :--- | :--- |
| I parser ignorano i campi sconosciuti. | Garantisce la compatibilità futura (forward compatibility). |
| Gli editori convalidano rispetto allo schema più recente. | Garantisce la correttezza. |

---

## Allineamento semantico (Semantic Alignment)

| Standard | Scopo |
| :--- | :--- |
| **schema.org / JSON-LD** | Definisce *cos'è* una pagina per motori di ricerca e knowledge graph. |
| **OLAMIP** | Spiega *perché* la pagina è importante e come gli LLM dovrebbero interpretarla. |

**Sinergia:**

* `schema.org` → significato strutturale
* `OLAMIP` → interpretazione curata dall'uomo

### Integrazione pratica

**Flusso di lavoro consigliato:**

| Passaggio | Azione |
| :--- | :--- |
| 1 | Mantieni il markup schema.org nel tuo HTML. |
| 2 | Aggiungi OLAMIP per descrivere significato, importanza e struttura. |
| 3 | Fai riferimento a tipi schema.org o ID Wikidata quando utile. |
| 4 | Mantieni i riepiloghi concisi e fattuali. |
| 5 | Aggiorna regolarmente la sitemap semantica `olamip.json`. |

### Confronto dei ruoli

| Attività | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Descrivere entità strutturate | ✔️ |  |
| Migliorare la visibilità sui motori di ricerca | ✔️ |  |
| Fornire riepiloghi curati dall'uomo |  | ✔️ |
| Classificare contenuti per gli LLM |  | ✔️ |
| Dare priorità alle pagine importanti |  | ✔️ |
| Fornire contesto multilingue |  | ✔️ |

---

## Aggiornamenti delta (`olamip-delta.json`)

*OLAMIP-DELTA fornisce aggiornamenti incrementali che riflettono solo le modifiche avvenute dall'ultimo snapshot OLAMIP completo. I file delta elencano gli URL aggiunti, aggiornati e rimossi, consentendo ai sistemi di IA di rimanere sincronizzati senza rielaborare l'intero dataset.*

Per supportare l'apprendimento continuo e un'acquisizione IA efficiente, OLAMIP include un file complementare opzionale: `olamip-delta.json`. Può includere:

* `added`: nuove pagine o prodotti
* `updated`: riepiloghi, tag o metadati modificati
* `removed`: URL non più presenti sul tuo sito

> **Importante:** Il file principale `olamip.json` deve rimanere sempre completamente aggiornato e riflettere lo stato attuale del tuo sito web. I file delta sono aggiornamenti incrementali, non sostituti.