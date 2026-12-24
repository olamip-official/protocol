# Muhtasari wa OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Open Language‑Aligned Machine‑Interpretable Protocol

OLAMIP ni kiwango huria kinachowezesha tovuti kuwasiliana kwa uwazi na dhamira na mifumo ya AI. Badala ya kulazimisha miundo mikubwa ya lugha (LLMs) kubahatisha maana kutoka kwenye HTML, CSS, na JavaScript zenye kelele, OLAMIP hutoa uwakilishi safi, uliopangwa, na unaoweza kufasiriwa na mashine wa maudhui muhimu zaidi ya tovuti yako.

Hati hii inatoa utangulizi wa kiwango cha juu kuhusu madhumuni, falsafa, muundo wa faili, na mfumo wa sasisho wa OLAMIP.

---

## 1. Kwa Nini OLAMIP Iliundwa

Tovuti za kisasa zinajengwa kwa ajili ya vivinjari, si kwa ajili ya AI. Matokeo yake, LLMs hupata changamoto na:

* HTML yenye mzigo mkubwa wa muundo (layout)
* Maudhui yanayotolewa na JavaScript
* Menyu za urambazaji, matangazo, na maandishi ya kawaida yanayojirudia (boilerplate)
* Kurasa nakala au zisizohusiana

LLMs *tayari* zinatambaa kwenye tovuti yako, lakini mara nyingi hutoa tafsiri potofu. OLAMIP inatatua hili kwa kuipa mifumo ya AI kile hasa inachohitaji:

* Faili jepesi la JSON (`/olamip.json`)
* Muhtasari safi ulioteuliwa na binadamu
* Metadata iliyopangwa
* URL za msingi (Canonical URLs)
* Mpangilio wazi (hierarchy) wa sehemu, sehemu ndogo, na maingizo

Kwa kutumia OLAMIP, unadhibiti jinsi AI inavyoelewa na kuwasilisha maudhui yako.

---

## 2. Falsafa ya Msingi: Rafiki kwa Binadamu + Rafiki kwa Mashine

OLAMIP imeundwa kama daraja la mawasiliano kati ya binadamu na AI. Kila sehemu ya itifaki lazima iwe:

| Kanuni | Rafiki kwa Binadamu | Rafiki kwa Mashine |
| --- | --- | --- |
| Muundo wa Faili | Rahisi kuandika na kuthibitisha | JSON kali na inayotabirika |
| Majina ya Sehemu | Ya moja kwa moja na yanayojieleza | Herufi ndogo, inayofuata schema |
| Muhtasari | Lugha wazi inayolingana na chapa | Fupi, ya ukweli, yenye maana ya kina |
| Mfumo wa Kipaumbele | Lebo rahisi (`"high"`, `"medium"`, `"low"`) | Inayoweza kuoanishwa na uzito wa upangaji |
| Nyaraka | Miongozo ya lugha rahisi | Schema za JSON, kanuni za uthibitishaji |
| Zana | Vizalishaji (generators), programu-jalizi za CMS | Zana za CLI, vichanganuzi, seti za majaribio |

* **Kwa binadamu:** OLAMIP lazima iwe rahisi kutumia bila utaalamu wa kina wa kiufundi.
* **Kwa mashine:** OLAMIP lazima iwe iliyopangwa, inayotabirika, na isiyo na utata.

---

## 3. Faili la OLAMIP (`/olamip.json`)

Faili la OLAMIP ni hati ya JSON iliyopangwa inayohifadhiwa kwenye:

`https://yourdomain.com/olamip.json`

Lina:

* `protocol` — lazima iwe `"OLAMIP"`
* `version` — toleo la itifaki
* `identity` — wewe ni nani
* `content` — mpangilio wa kimuundo wa tovuti yako
* `metadata` — lugha, tarehe ya sasisho la mwisho, na sehemu nyingine za kimataifa

### 3.1 Lebo za Ugunduzi (Discovery Tags)

Ili kuhakikisha mifumo ya AI inaweza kupata faili lako la OLAMIP kwa uaminifu, jumuisha lebo zote mbili:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Kutumia zote mbili kunatoa akiba (redundancy), utangamano, na maandalizi ya siku zijazo.

---

## 4. Muundo wa Faili

### 4.1 Kipengee cha Utambulisho (`identity`)

Inaelezea tovuti au shirika:

* `name` — inahitajika
* `type` — inahitajika
* `canonical_description` — inahitajika
* `canonical_context` — inahitajika
* `temporal_scope` — ya hiari
* `tags` — ya hiari

#### 4.1.1 Kipengee cha Muktadha wa Msingi (`canonical_context`)

Kinafafanua mada ya tovuti, lengo la uhariri, kiwango cha mamlaka, hadhira lengwa, na vizuizi vya maudhui.

* `statement` — inahitajika
* `epistemic_status` — inahitajika
* `intended_audience` — inahitajika
* `exclusions` — inahitajika

### 4.2 Kipengee cha Maudhui (`content`)

Kina:

* `overview` (muhtasari)
* `sections` (sehemu)
* `subsections` za hiari (sehemu ndogo)
* `entries` (vipimo vidogo zaidi vya maudhui)

Hii inasaidia kina kisicho na kikomo cha kupachika vipengee (nesting).

### 4.3 Sehemu (`sections`)

Sehemu hukusanya maudhui yanayohusiana. Sehemu zinazohitajika ni pamoja na:

* `title`
* `summary`
* `url`
* `section_type`

Sehemu za hiari ni pamoja na:

* `policy` (`"allow"` au `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Urithi wa sera (Policy inheritance):**\
Ikiachwa, sera hurithiwa kutoka kwa wazazi. Thamani chaguomsingi ni `"allow"`.

### 4.4 Maingizo (`entries`)

Maingizo yanawakilisha vipengee binafsi vya maudhui kama vile:

* Makala za blogu
* Habari
* Bidhaa
* Kurasa za nyaraka
* Makala za utafiti
* Vipengee vya vyombo vya habari

Sehemu zinazohitajika:

* `title`
* `summary`
* `url`
* `content_type`

Sehemu za hiari:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

URL zinahitajika kwa sababu zinatambua maudhui kipekee na kuruhusu mifumo ya AI kuthibitisha, kuondoa nakala, na kufanya marejeleo mtambuka ya kurasa.

---

## 5. Metadata na Usaidizi wa Lugha

Kipengee cha metadata (`metadata`) kinaweza kujumuisha:

```json
{
  "last_updated": "2026-01-21",
  "language": "sw",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Usaidizi wa Lugha Nyingi

Lugha inaweza kubainishwa katika:

* Ngazi ya faili
* Ngazi ya sehemu
* Ngazi ya ingizo

Tumia misimbo ya lugha ya BCP‑47 (k.m., `en`, `sw`, `es`, `pt-BR`, `zh-CN`).

Hii husaidia mifumo ya AI:

* Kuchagua vikata maneno (tokenizers) sahihi
* Kuepuka kuchanganya lugha
* Kuboresha usahihi wa utafutaji (retrieval)
* Kupunguza taarifa za kubuni (hallucinations)

---

## 6. Lebo na Kipaumbele

### 6.1 Lebo (`tags`)

Lebo hutoa ishara nyepesi za kisemantiki. Lazima ziwe:

* Herufi ndogo (lowercase)
* Neno moja
* Herufi za ASCII
* Zenye kistari kwa dhana za maneno mengi
* Thabiti katika maingizo yote

Mifano:

| Dhana | Lebo Halali |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

Lebo husaidia mifumo ya AI kukusanya, kuondoa utata, na kutafuta maudhui kwa usahihi zaidi.

### 6.2 Kipaumbele (`priority`)

Thamani:

* `high` — maudhui makuu (flagship)
* `medium` — thamani chaguomsingi
* `low` — maudhui maalum au ya zamani

Tumia `high` kwa wastani (5–10% ya maingizo).

---

## 7. Masasisho ya Delta (`olamip-delta.json`)

Tovuti zinabadilika kila wakati. OLAMIP inasaidia masasisho ya nyongeza kupitia faili la hiari linaloambatana nalo:

`/olamip-delta.json`

Faili hili lina:

* Maingizo yaliyoongezwa
* Maingizo yaliyosasishwa
* URL zilizofutwa

### 7.1 Kwa Nini Masasisho ya Delta ni Muhimu

* Mifumo ya AI inabaki ya sasa bila kuchakata upya faili zima.
* Katalogi kubwa zinabaki rahisi kusimamia.
* Masasisho yanaenea haraka.
* Hakuna mabadiliko yanayokosekana.

### 7.2 Dirisha la Delta Linalozunguka (Inapendekezwa)

Hifadhi delta zote za siku 7–30 zilizopita katika faili moja.\
Mifumo ya AI huzitumia kwa mpangilio wa muda ili kubaki katika usawazishaji.

### 7.3 Faili za Delta Zenye Matoleo (Mbadala)

Chapisha faili tofauti:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Bora kwa tovuti zenye maudhui mengi (habari, biashara ya mtandaoni, nyaraka).

### 7.4 Ugunduzi

Ni faili kuu la OLAMIP pekee linalohitaji lebo za `<link>` na `<meta>`.\
Mifumo ya AI hutafuta faili za delta kiotomatiki katika saraka (directory) ileile.

---

## 8. OLAMIP dhidi ya Ramani za Tovuti za Kawaida (Sitemaps)

* XML Sitemap: “Hizi ni kurasa zangu.”
* OLAMIP: “Hii ndiyo maana ya tovuti yangu.”

Ramani za tovuti huorodhesha URL.\
OLAMIP hutoa:

* Muhtasari
* Aina za maudhui
* Mpangilio wa sehemu
* Lebo
* Metadata
* Vipaumbele
* Sera za upakiaji (Ingestion policies)

Pamoja na schema.org, OLAMIP huipa mifumo ya AI uelewa kamili na ulioteuliwa na binadamu wa tovuti yako.

---

## 9. Maswali Yanayoulizwa Mara kwa Mara (Muhtasari)

### Je, OLAMIP inafichua taarifa binafsi?

Hapana. Inafanya muhtasari wa maudhui yanayopatikana kwa umma pekee.

### Je, washindani wanaweza kutumia faili langu la OLAMIP?

Si zaidi ya jinsi wanavyotumia kurasa zako za umma tayari.

### Faili la OLAMIP linaweza kuwa na ukubwa gani?

1–10 MB ni kawaida.\
Hata maingizo zaidi ya 3,000 ni jambo la kawaida na salama.

### Ni mara ngapi ninapaswa kulisasisha?

Kila wakati maudhui yanapobadilika — lichukulie kama sitemap kwa ajili ya AI.

### Je, ninahitaji kusasisha faili kuu ikiwa ninatumia delta?

Ndiyo. `olamip.json` daima ni nakala kuu yenye mamlaka.

### Je, LLMs zitasoma hii kweli?

Ndiyo — hilo ndilo lengo la itifaki.\
Unaweza kujaribu kwa:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Muhtasari

OLAMIP inabadilisha tovuti yako kuwa ramani ya maarifa inayoweza kufasiriwa na mashine:

* `olamip.json` — nakala yako kamili na iliyopangwa
* `olamip-delta.json` — kumbukumbu yako ya mabadiliko ya nyongeza
* Sehemu, sehemu ndogo, maingizo — mpangilio wazi
* Muhtasari, lebo, vipaumbele — maana iliyoteuliwa na binadamu
* Lebo za ugunduzi — upakiaji wa kuaminika
* Usaidizi wa lugha nyingi — utayari wa kimataifa

Kwa kutumia OLAMIP, unahakikisha kuwa mifumo ya AI inaelewa maudhui yako jinsi unavyokusudia — kwa usahihi, kwa uthabiti, na kwa kiwango kikubwa.