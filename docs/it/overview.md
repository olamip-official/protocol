# Panoramica di OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Open Language‑Aligned Machine‑Interpretable Protocol

OLAMIP è uno standard aperto che consente ai siti web di comunicare in modo chiaro e intenzionale con i sistemi di IA. Invece di costringere i modelli linguistici di grandi dimensioni (LLM) a indovinare il significato da codice HTML, CSS e JavaScript confuso, OLAMIP fornisce una rappresentazione pulita, strutturata e interpretabile dalle macchine dei contenuti più importanti del tuo sito.

Questo documento offre un'introduzione di alto livello allo scopo, alla filosofia, al formato dei file e al modello di aggiornamento di OLAMIP.

---

## 1. Perché è stato creato OLAMIP

I siti web moderni sono costruiti per i browser, non per l'IA. Di conseguenza, gli LLM faticano con:

* HTML appesantito dal layout
* Contenuti renderizzati tramite JavaScript
* Menu di navigazione, pubblicità e testo ripetitivo (boilerplate)
* Pagine duplicate o irrilevanti

Gli LLM scansionano *già* il tuo sito, ma spesso lo interpretano male. OLAMIP risolve questo problema fornendo ai sistemi di IA esattamente ciò di cui hanno bisogno:

* Un file JSON leggero (`/olamip.json`)
* Riepiloghi puliti e curati da esseri umani
* Metadati strutturati
* URL canonici
* Una chiara gerarchia di sezioni, sottosezioni e voci

Adottando OLAMIP, assumi il controllo sul modo in cui l'IA comprende e rappresenta i tuoi contenuti.

---

## 2. Filosofia fondamentale: A misura d'uomo + A misura di macchina

OLAMIP è progettato come un ponte di comunicazione tra gli esseri umani e l'IA. Ogni parte del protocollo deve essere:

| Principio | A misura d'uomo | A misura di macchina |
| --- | --- | --- |
| Formato file | Facile da scrivere e convalidare | JSON rigoroso e prevedibile |
| Nomi dei campi | Intuitivi e autoesplicativi | Minuscoli, conformi allo schema |
| Riepiloghi | Linguaggio chiaro e coerente con il brand | Concisi, fattuali, semanticamente ricchi |
| Sistema di priorità | Etichette semplici (`"high"`, `"medium"`, `"low"`) | Mappabili ai pesi di ranking |
| Documentazione | Guide in linguaggio semplice | Schemi JSON, regole di validazione |
| Strumenti | Generatori, plugin CMS | Strumenti CLI, parser, suite di test |

* **Per gli esseri umani:** OLAMIP deve essere facile da adottare senza competenze tecniche approfondite.
* **Per le macchine:** OLAMIP deve essere strutturato, prevedibile e privo di ambiguità.

---

## 3. Il file OLAMIP (`/olamip.json`)

Un file OLAMIP è un documento JSON strutturato ospitato all'indirizzo:

`https://yourdomain.com/olamip.json`

Contiene:

* `protocol` — deve essere `"OLAMIP"`
* `version` — versione del protocollo
* `identity` — chi sei
* `content` — la gerarchia strutturata del tuo sito
* `metadata` — lingua, ultimo aggiornamento e altri campi globali

### 3.1 Tag di scoperta (Discovery Tags)

Per garantire che i sistemi di IA possano individuare in modo affidabile il tuo file OLAMIP, includi entrambi i tag:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

L'uso di entrambi garantisce ridondanza, compatibilità e protezione per il futuro.

---

## 4. Struttura del file

### 4.1 Oggetto Identità (`identity`)

Descrive il sito web o l'organizzazione:

* `name` — obbligatorio
* `type` — obbligatorio
* `canonical_description` — obbligatorio
* `canonical_context` — obbligatorio
* `temporal_scope` — facoltativo
* `tags` — facoltativo

#### 4.1.1 Oggetto Contesto canonico (`canonical_context`)

Definisce l'argomento del sito, lo scopo editoriale, il livello di autorevolezza, il pubblico di destinazione e le esclusioni di contenuto.

* `statement` — obbligatorio
* `epistemic_status` — obbligatorio
* `intended_audience` — obbligatorio
* `exclusions` — obbligatorio

### 4.2 Oggetto Contenuto (`content`)

Contiene:

* Una `overview` (panoramica)
* `sections` (sezioni)
* `subsections` facoltative (sottosezioni)
* `entries` (le unità di contenuto più granulari)

Questo supporta una profondità di annidamento illimitata.

### 4.3 Sezioni (`sections`)

Una sezione raggruppa contenuti correlati. I campi obbligatori includono:

* `title`
* `summary`
* `url`
* `section_type`

I campi facoltativi includono:

* `policy` (`"allow"` o `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Ereditarietà dei criteri (Policy inheritance):**\
Se omesso, il criterio viene ereditato dagli antenati. Il valore predefinito è `"allow"`.

### 4.4 Voci (`entries`)

Le voci rappresentano singoli elementi di contenuto come:

* Articoli di blog
* Notizie
* Prodotti
* Pagine di documentazione
* Documenti di ricerca
* Elementi multimediali

Campi obbligatori:

* `title`
* `summary`
* `url`
* `content_type`

Campi facoltativi:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

Gli URL sono obbligatori perché identificano univocamente il contenuto e consentono ai sistemi di IA di verificare, deduplicare e creare riferimenti incrociati tra le pagine.

---

## 5. Metadati e supporto linguistico

L'oggetto dei metadati (`metadata`) può includere:

```json
{
  "last_updated": "2026-01-21",
  "language": "it",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Supporto multilingue

La lingua può essere definita a:

* Livello di file
* Livello di sezione
* Livello di voce

Utilizza codici linguistici BCP‑47 (ad esempio `en`, `it`, `es`, `pt-BR`, `zh-CN`).

Questo aiuta i sistemi di IA a:

* Scegliere i tokenizzatori corretti
* Evitare di mescolare le lingue
* Migliorare la precisione del recupero (retrieval)
* Ridurre le allucinazioni

---

## 6. Tag e priorità

### 6.1 Tag (`tags`)

I tag forniscono indizi semantici leggeri. Devono essere:

* Minuscoli
* Una sola parola
* Caratteri ASCII
* Con trattino per concetti composti da più parole
* Coerenti in tutte le voci

Esempi:

| Concetto | Tag valido |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

I tag aiutano i sistemi di IA a raggruppare, disambiguare e recuperare i contenuti in modo più accurato.

### 6.2 Priorità (`priority`)

Valori:

* `high` — contenuti principali o di punta
* `medium` — valore predefinito
* `low` — contenuti di nicchia o obsoleti

Usa `high` con parsimonia (5–10% delle voci).

---

## 7. Aggiornamenti delta (`olamip-delta.json`)

I siti web evolvono costantemente. OLAMIP supporta gli aggiornamenti incrementali tramite un file complementare facoltativo:

`/olamip-delta.json`

Questo file contiene solo:

* Voci aggiunte
* Voci aggiornate
* URL rimossi

### 7.1 Perché gli aggiornamenti delta sono importanti

* I sistemi di IA rimangono aggiornati senza rielaborare l'intero file.
* I cataloghi di grandi dimensioni rimangono gestibili.
* Gli aggiornamenti si propagano rapidamente.
* Nessuna modifica persa.

### 7.2 Finestra delta mobile (Consigliato)

Mantieni tutti i delta degli ultimi 7–30 giorni in un unico file.\
I sistemi di IA li applicano cronologicamente per rimanere sincronizzati.

### 7.3 File delta versionati (Alternativa)

Pubblica file separati:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Ideale per siti ad alto volume (notizie, e-commerce, documentazione).

### 7.4 Scoperta

Solo il file OLAMIP principale necessita dei tag `<link>` e `<meta>`.\
I sistemi di IA cercano automaticamente i file delta nella stessa directory.

---

## 8. OLAMIP rispetto alle sitemap tradizionali

* Sitemap XML: "Ecco le mie pagine."
* OLAMIP: "Ecco cosa significa il mio sito."

Le sitemap elencano gli URL.\
OLAMIP fornisce:

* Riepiloghi
* Tipi di contenuto
* Gerarchia delle sezioni
* Tag
* Metadati
* Priorità
* Criteri di acquisizione (Ingestion policies)

Insieme a schema.org, OLAMIP offre ai sistemi di IA una comprensione completa e curata da esseri umani del tuo sito.

---

## 9. Domande frequenti (Riepilogo)

### OLAMIP espone informazioni private?

No. Riepiloga solo i contenuti disponibili pubblicamente.

### I concorrenti possono utilizzare il mio file OLAMIP?

Non più di quanto già facciano con le tue pagine pubbliche.

### Quanto può essere grande un file OLAMIP?

1–10 MB è una dimensione tipica.\
Anche oltre 3.000 voci è normale e sicuro.

### Con quale frequenza dovrei aggiornarlo?

Ogni volta che i contenuti cambiano: trattalo come una sitemap per l'IA.

### Devo aggiornare il file principale se utilizzo i delta?

Sì. `olamip.json` è sempre lo snapshot autorevole.

### Gli LLM lo leggeranno davvero?

Sì, questo è lo scopo del protocollo.\
Puoi testarlo con:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Riepilogo

OLAMIP trasforma il tuo sito web in una mappa della conoscenza interpretabile dalle macchine:

* `olamip.json` — il tuo snapshot completo e strutturato
* `olamip-delta.json` — il tuo registro delle modifiche incrementali
* Sezioni, sottosezioni, voci — una gerarchia chiara
* Riepiloghi, tag, priorità — significato curato da esseri umani
* Tag di scoperta — acquisizione affidabile
* Supporto multilingue — pronto per il mercato globale

Adottando OLAMIP, ti assicuri che i sistemi di IA comprendano i tuoi contenuti nel modo che desideri: in modo accurato, coerente e su larga scala.