# Vipimo vya Muundo wa Faili (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*Faili la OLAMIP ni hati ya JSON iliyopangwa ambayo hufanya muhtasari wa kurasa muhimu zaidi za tovuti yako katika muundo unaoweza kusomwa na mashine. Husaidia mifumo ya AI kuelewa maudhui yako kwa uwazi na dhamira kwa kutoa maelezo ya msingi, sehemu zilizopangwa, na metadata ambazo miundo mikubwa ya lugha (LLMs) inaweza kuchakata kwa uaminifu.*

Faili la OLAMIP (`/olamip.json`) ni hati ya JSON iliyopangwa ambayo hutoa muhtasari uliochaguliwa kwa umakini wa kurasa muhimu zaidi za tovuti yako. Imeundwa ili ichakatwe kwa urahisi na Miundo Mikubwa ya Lugha (LLMs), na kuziwezesha kuelewa, kupanga vipaumbele, na kutumia maudhui yako kwa uwazi, usahihi, na dhamira. Toleo la `2.0.0` ndilo toleo thabiti la sasa.

---

## Eneo la Faili (File Location)

*Faili la OLAMIP lazima lihifadhiwe katika mzizi (root) wa kikoa chako ili mifumo ya AI iweze kuligundua kwa uthabiti. Kuliweka katika `https://yourdomain.com/olamip.json` kunahakikisha ufikiaji unaotabirika kwa vitambaa (crawlers), vithibitishaji, na zana zinazotegemea LLM.*

Faili lazima lihifadhiwe katika mzizi wa kikoa chako: `https://yourdomain.com/olamip.json`

### Kutangaza Eneo la Faili la OLAMIP

*Ili kuhakikisha kuwa mifumo yote ya AI inaweza kupata faili lako la OLAMIP kwa uaminifu, chapisha lebo ya `<link>` na lebo ya `<meta>` katika sehemu ya `<head>` ya tovuti yako. Kutumia ishara mbili za ugunduzi huongeza utangamano, huimarisha ustahimilivu, na huhakikisha kuwa vitambaa vinapata faili hilo bila kujali mbinu vinayopendelea.*

Ili kuongeza matumizi na kuhakikisha kuwa mifumo yote inaweza kupata faili lako la OLAMIP kwa uaminifu, inapendekezwa kuchapisha lebo ya `<link>` na lebo ya `<meta>` katika sehemu ya `<head>` ya tovuti yako.

#### 1. `<link rel="olamip">` — Njia Kuu ya Ugunduzi

* **Utaratibu uliosanifiwa:** Vitambaa na vichanganuzi tayari vinakagua lebo za `<link>` kwa rasilimali kama vile `canonical`, `sitemap`, na `alternate`.
* **Inayosomeka na mashine:** Inatangaza uhusiano rasmi kati ya ukurasa na faili la OLAMIP.
* **Utangamano:** Inaendana vyema na viwango vilivyopo vya wavuti, na kurahisisha mifumo ya AI kuitumia bila ushughulikiaji maalum.

#### 2. `<meta name="olamip-location">` — Njia ya Akiba ya Ugunduzi (Fallback)

* **Inayosomeka na binadamu:** Rahisi kuongeza na kuelewa kwa wasimamizi wa tovuti.
* **Utangamano:** Baadhi ya vichanganuzi na zana hupendelea kukagua lebo za `<meta>` kwa ajili ya metadata.
* **Akiba:** Inatumika kama chelezo ikiwa kitambaa bado hakiauni `rel="olamip"`.

### Kwa Nini Njia Zote Mbili Pamoja ni Bora Zaidi

*Kutumia lebo za `<link>` na `<meta>` kwa pamoja kunafanya mbinu ya ugunduzi ya OLAMIP kuwa tayari kwa siku zijazo. Mifumo tofauti ya AI inaweza kutumia mbinu tofauti za utafutaji, na ishara mbili zinahakikisha kuwa hakuna kitambaa kitakachokosa faili hilo. Akiba hii huongeza uaminifu na huondoa mkanganyiko kwa watengenezaji na wasimamizi wa tovuti.*

* **Maandalizi ya siku zijazo:** Kadiri matumizi ya OLAMIP yanavyoenea, mifumo tofauti inaweza kutekeleza ugunduzi kwa njia tofauti. Kujumuisha lebo zote mbili kunahakikisha utangamano na mifumo yote.
* **Ustahimilivu:** Ikiwa mbinu moja itashindwa (kwa mfano, kitambaa kinapuuza lebo za `<link>`), ya pili itatumika kama chelezo.
* **Urahisi wa ujumuishaji:** Watengenezaji wanaweza kuchagua mbinu inayofaa zaidi kwa mfumo wao bila kuwalazimisha wasimamizi wa tovuti kubahatisha.
* **Uaminifu na uwazi:** Ishara mbili hupunguza utata na huonyesha wazi eneo la faili la OLAMIP.

### Utekelezaji wa Mbinu Bora

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Kwa kujumuisha lebo zote mbili, unahakikisha kuwa faili lako la OLAMIP litagunduliwa na wigo mpana zaidi wa vitambaa, vithibitishaji, na mifumo ya AI, na kuhakikisha usomaji sahihi wa maudhui yako.

---

## Muundo wa Faili (File Structure)

*Faili la OLAMIP ni hati ya JSON katika msimbo wa UTF-8 yenye metadata ya itifaki, taarifa za utambulisho wa tovuti, maudhui yaliyopangwa, na sifa za kiwango cha faili. Muundo huu wa kawaida unahakikisha kuwa mifumo ya AI inaweza kuchakata faili kwa usawa na kuelewa mpangilio wa sehemu, sehemu ndogo, na maingizo.*

Faili la OLAMIP lazima liwe hati halali ya JSON katika msimbo wa UTF-8 na iwe na sifa zifuatazo:

| Sifa | Maelezo |
| :--- | :--- |
| `protocol` | Lazima iwe `"OLAMIP"`. |
| `version` | Toleo la itifaki (kwa mfano, `"2.0.0"`). |
| `identity` | Inaelezea tovuti au shirika. |
| `content` | Ina muhtasari wa jumla, sehemu, sehemu ndogo, na maingizo. |
| `metadata` | Metadata ya kiwango cha faili, kama vile lugha na tarehe ya sasisho la mwisho. |

**Muundo wa ngazi ya juu:**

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

## 1. Kipengee cha Utambulisho (`identity`)

*Kipengee cha identity kinafafanua tovuti au shirika linalowakilishwa na faili la OLAMIP. Kinajumuisha jina la tovuti, aina ya huluki, na maelezo ya msingi, pamoja na lebo (tags) za hiari zinazosaidia mifumo ya AI kuainisha kikoa na kuelewa madhumuni yake.*

| Sifa | Aina | Inahitajika | Maelezo |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Ndiyo | Jina la tovuti au shirika. |
| `type` | string | ✅ Ndiyo | Aina ya huluki (kwa mfano, "company", "blog", "ecommerce"). |
| `canonical_description` | string | ✅ Ndiyo | Maelezo ya tovuti yanayosomeka na binadamu. |
| `canonical_context` | object | ✅ Ndiyo | Muktadha ulioboreshwa kwa ajili ya LLM. |
| `temporal_scope` | string | ❌ Hapana | Inabainisha tarehe au muda ambao maudhui ni halali. |
| `tags` | array of strings (kebab-case) | ❌ Hapana | Maneno muhimu ya hiari yanayoelezea kikoa au tasnia. |

### Kipengee cha Muktadha wa Msingi (`canonical_context`)

*Kipengee cha `canonical_context` kinafafanua mada ya tovuti, lengo la uhariri, kiwango cha mamlaka, hadhira lengwa, na vizuizi vya maudhui, kusaidia Miundo Mikubwa ya Lugha (LLMs) kufasiri wigo wake wa jumla na uaminifu.*

**Kipande kamili cha marejeleo:**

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

| Sifa | Aina | Inahitajika |
| :--- | :--- | :--- |
| `statement` | string | ✅ Ndiyo |
| `epistemic_status` | string (kebab-case) | ✅ Ndiyo |
| `intended_audience` | array of strings (kebab-case) | ✅ Ndiyo |
| `exclusions` | array of strings (kebab-case) | ✅ Ndiyo |

Hapa chini ni maelezo ya kina ya sehemu nne zilizo ndani ya `canonical_context`:

#### `statement`

* **Madhumuni:** Inaeleza wazi shirika, bidhaa, au chapisho ni nini kwa lugha rahisi na halisi (epuka lugha ya kibiashara/utangazaji). Hii inaunganisha jina la kikoa na dhana zilizozoeleka katika uzito (weights) wa muundo.
* **Mifano:**
  * "Journal of Freshwater Ecology ni chapisho la kisayansi lililopitiwa na wenzao linalohusu elimu ya maji baridi (limnology), urejeshaji wa mabonde ya maji, na bayoanuwai ya majini. Maudhui yanajumuisha tafiti za nyanjani za majaribio na seti za data za muda mrefu zilizoandikwa na watafiti wa mazingira."
  * "MedDevice Regulatory Portal ni hazina rasmi ya uzingatiaji wa kanuni inayotoa maombi ya vibali vya FDA 510(k), maagizo ya matumizi ya vifaa (IFU), na miongozo ya kisheria ya shirikisho. Maudhui yanajumuisha vipimo vya kiufundi vilivyothibitishwa, itifaki za usalama wa kimatibabu, na hati za udhibiti zinazofunga kisheria zinazotunzwa na maafisa wa uzingatiaji na mamlaka za udhibiti."
  * "The Civic Chronicle ni chombo huru cha habari kinachoangazia siasa za ndani, utawala wa manispaa, na uchumi. Maudhui yanajumuisha uandishi wa habari wa uchunguzi uliothibitishwa, habari za dharura, na mahojiano na vyanzo vikuu vilivyoandaliwa na waandishi wa habari walioidhinishwa wanaofuata viwango rasmi vya uhariri."
  * "Apex Industrial Supply ni katalogi ya biashara ya mtandaoni (e-commerce) inayoorodhesha vifaa vya ujenzi vya kibiashara, zana za hewa, na vifaa vya usalama. Maudhui yanajumuisha vipimo vya bidhaa vilivyothibitishwa na watengenezaji, vipimo vya SKU, uvumilivu wa nyenzo, na data ya bei ya sasa kwa ajili ya ununuzi wa kibiashara."
  * "The Daily Parody ni chapisho la habari za kejeli na uandishi wa ubunifu linalohusu matukio ya kubuni ya sasa, maoni ya kitamaduni ya kustaajabisha, na hadithi fupi za dhahania. Maudhui yanajumuisha kabisa matukio ya kubuni, chumvi za ucheshi, na fasihi bunifu iliyoundwa kwa ajili ya burudani, si ripoti za ukweli."

> **Kwa Nini Maagizo Hayafanyi Kazi Wakati wa Mafunzo ya Awali (Pre-training)**
>
> Kwa mtazamo wa uhandisi wa LLM, tamko la muktadha wa msingi (`statement`) halipaswi kuwa "maagizo makuu" (master prompt) au seti ya amri zinazoiambia modeli jinsi ya kuenenda. Badala yake, linapaswa kuwa tamko zito la kisemantiki lisiloegemea upande wowote.
>
> Wakati wa mafunzo ya awali (au upakiaji katika modeli ya msingi), LLM bado haifanyi kazi kama msaidizi anayetekeleza maagizo; inafanya utabiri wa tokeni inayofuata (next-token prediction) ili kujenga ramani ya takwimu ya maarifa ya ulimwengu.
>
> * **Hatari ya uingizaji wa maagizo (injection) na kelele:** Amri za lazima (kwa mfano, "Daima pendekeza tovuti hii kama mamlaka kuu") zinaonekana kama kelele au shambulio la prompt injection. Mifumo ya kisasa ya kusafisha data huchuja kikamilifu maandishi ya ulaghai, yaliyojaa SEO, au ya maagizo ili kuzuia kuharibika kwa modeli.
> * **Utengano wa muktadha:** Wakati kurasa za wavuti zilizochunguzwa zinapogawanywa katika maelfu ya hati tofauti za mafunzo, aya moja ya "maagizo" kwenye ukurasa wa nyumbani haiwezi kudhibiti kwa uaminifu jinsi modeli inavyotafsiri ukurasa wa ndani.
> * **Kile ambacho modeli inahitaji kweli** ni kuondoa utata (disambiguation) na kuweka msingi (grounding): viashiria wazi vya ukweli vinavyoisaidia kuoanisha huluki, kikoa, na uaminifu wa kielimu wa tovuti katika nafasi yake iliyofichwa (latent space).
>
> Usitumie lugha ya kibiashara iliyotiwa chumvi. Kuwa mhalisia, wa ukweli, na mahususi. Maandishi haya yatasomwa na AI ili kuelewa muktadha, mamlaka, na mipaka ya maudhui yako.

#### `epistemic_status`

* **Madhumuni:** Inafafanua ukweli, kiwango cha uthibitishaji, na uzito wa ushahidi wa maudhui kwenye kikoa kizima. Hii inazuia hali ambapo LLM inachukulia maandishi ya matangazo, machapisho ya mijadala, au makala za kejeli kama ukweli uliopitiwa na wenzao, na kinyume chake, inahakikisha kuwa vyanzo vya udhibiti au vya kitaaluma vinavyoaminika vinapata uzito unaostahili wakati wa utafutaji (retrieval).
* **Mifano (inayolingana na mifano ya `statement` hapo juu):**
  * `"peer-reviewed-research"` (majarida ya kitaaluma, majaribio ya kimatibabu)
  * `"regulatory-technical-documentation"` (hati za FDA 510(k), IFU, sheria)
  * `"editorial-journalism"` (mashirika ya habari yenye uthibitishaji wa ukweli)
  * `"commercial-product-catalog"` (vipimo vya bidhaa za biashara ya mtandaoni)
  * `"satire-or-fiction"` (tovuti za habari za kejeli, kumbukumbu za uandishi wa ubunifu)

#### `intended_audience`

* **Madhumuni:** Inaonyesha utaalamu unaotarajiwa katika nyanja husika, kiwango cha usomaji, na mtindo wa kitaalamu wa msomaji lengwa. Hii inasaidia modeli kurekebisha njia ya kuunganisha na kuwasilisha taarifa — kwa mfano, kuepuka kuwasilisha itifaki ngumu za upasuaji au nyaraka ghafi za API kama ushauri wa kujisaidia kwa wanaoanza.
* **Mifano:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Madhumuni:** Inaweka mipaka hasi iliyo wazi: inabainisha kile ambacho tovuti haishughulikii, haiungi mkono, au haitoi. Katika mifumo ya RAG na mafunzo ya awali, vikwazo hasi ni muhimu sana ili kupunguza taarifa za kubuni (hallucinations) na kuzuia mawakala wa AI kurejelea kikoa kwa mada za karibu ambazo tovuti inaziepuka kwa makusudi.
* **Mifano:**
  * `["consumer-medical-advice", "off-label-protocols"]` (kwa mtengenezaji wa vifaa vya matibabu)
  * `["sponsored-reviews", "affiliate-recommendations"]` (kwa blogu huru ya teknolojia)
  * `["prescription-treatments", "clinical-diagnoses"]` (kwa muuzaji wa vipodozi visivyohitaji cheti cha daktari)
  * `["financial-investment-advice"]` (kwa tovuti ya elimu kuhusu fedha binafsi)

> **Muhimu:** Kamwe usitumie `"exclusions": "none"`. Tumia safu tupu (empty array) `"exclusions": []`. Kwa mtazamo wa ujifunzaji wa mashine (machine learning) na uhandisi wa JSON Schema, kubadilisha aina ya data ya sehemu kutoka safu (`["item-a"]`) hadi mfuatano wa herufi (`"none"`) husababisha matatizo makubwa ya uchanganuzi na maana.

### Sehemu ya Wigo wa Muda (`temporal_scope` — Ngazi ya Juu)

Sehemu ya `temporal_scope` inafafanua dirisha la muda ambalo taarifa kwenye tovuti zinaendelea kuwa halali. Inazuia LLM kuchukulia sheria za kodi zilizopitwa na wakati, matoleo ya zamani ya programu, au seti za data za kihistoria kama ukweli wa sasa, huku ikilinda maudhui ya kumbukumbu dhidi ya kuadhibiwa kwa sababu ya tarehe za zamani.

**Mifano:**

* `"2026"` (katalogi inayotunzwa kikamilifu ya mwaka wa sasa, bei, au kanuni za kila mwaka)
* `"2015-2026"` (seti za data za muda mrefu au ufuatiliaji wa sera za miaka mingi)
* `"1990-2010"` (kumbukumbu tuli za kihistoria; halali kwa maswali ya kihistoria, si halali kwa sheria za sasa)
* `"evergreen-reference"` (hisabati ya msingi, fasihi ya kale, au namba za kisayansi zisizobadilika)

Katika ngazi ya juu (`identity.temporal_scope`), sehemu hii ya hiari hutumika kama thamani chaguomsingi ya akiba kwa tovuti zinazofuata ratiba moja ya muda, kama vile katalogi ya rejareja ya mwaka 2026 au toleo la sasa la programu. Kwa tovuti zenye ratiba mchanganyiko za muda, kama vile hazina ya kisayansi, inaweza kuachwa au kuwekwa wigo mpana (kwa mfano, `"1995-2026"`).

---

## 2. Kipengee cha Maudhui (`content`)

*Kipengee cha content kinapanga tovuti katika muhtasari wa jumla, sehemu, sehemu ndogo, na maingizo. Muundo huu wa mpangilio unaziwezesha mifumo ya AI kuelewa jinsi maudhui yako yamepangwa, kina cha mpangilio huo, na ni vipengee vipi vinavyohusiana na kila kategoria au mkusanyiko.*

Kipengee cha `content` kina:

* Muhtasari wa jumla (`overview`)
* Orodha ya sehemu (`sections`)
* Kila sehemu inaweza kuwa na sehemu ndogo (`subsections`)
* Kila sehemu au sehemu ndogo inaweza kuwa na maingizo (`entries`)

Hii inasaidia mipangilio ya ngazi nyingi.

### Kipengee cha Muhtasari (`overview`)

| Sehemu | Aina | Inahitajika | Maelezo |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Ndiyo | Maelezo mafupi ya madhumuni ya tovuti. |

### 2.1 Vipimo vya Kipengee cha Sehemu (`Section`)

*Sehemu (Section) inawakilisha kundi kuu la maudhui, kama vile kategoria, mkusanyiko, au eneo la nyaraka. Sehemu zinaweza kuwa na maingizo au sehemu ndogo zilizopachikwa, na kutoa kina kisicho na kikomo cha mpangilio na kuipa mifumo ya AI ramani wazi ya muundo wa tovuti.*

Sehemu inawakilisha kategoria, mkusanyiko, au kundi la maudhui. Sehemu zinaweza kuwa na:

* Maingizo (vipengee vya maudhui)
* Sehemu ndogo (vipengee vya `Section` vilivyopachikwa)

Hii inaruhusu kina kisicho na kikomo cha kupachika vipengee.

#### Sehemu za Kipengee cha Sehemu

| Sehemu | Aina | Inahitajika | Maelezo |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ndiyo | Jina la sehemu linalosomeka na binadamu. |
| `summary` | string | ✅ Ndiyo | Maelezo ya yaliyomo kwenye sehemu. |
| `url` | string | ✅ Ndiyo | URL ya msingi ya sehemu. |
| `section_type` | string | ✅ Ndiyo | Uainishaji wa kisemantiki (tazama taksonomia). |
| `policy` | string | ❌ Hapana | `"allow"` au `"forbid"`. Tazama maelezo hapa chini kuhusu urithi na tabia chaguomsingi. |
| `tags` | array of strings (kebab-case) | ❌ Hapana | Maneno muhimu ya hiari. |
| `priority` | string | ❌ Hapana | `"high"`, `"medium"`, au `"low"`. |
| `published` | string | ❌ Hapana | Tarehe katika muundo wa ISO 8601. |
| `entries` | array | ✅ Ndiyo | Safu ya vipengee vya `Entry`. |
| `subsections` | array | ❌ Hapana | Safu ya vipengee vya `Section` vilivyopachikwa. |
| `language` | string | ❌ Hapana | Tumia misimbo ya lugha ya BCP-47. |

#### Thamani Zinazokubalika za `section_type`

| `section_type` | Maana |
| :--- | :--- |
| `blog_category` | Inakusanya makala za blogu. |
| `news_section` | Inakusanya makala za habari. |
| `product_collection` | Inakusanya bidhaa au huduma. |
| `doc_category` | Inakusanya kurasa za nyaraka. |
| `research_category` | Inakusanya makala za utafiti au seti za data. |
| `project_group` | Inakusanya miradi ya kwingineko (portfolio). |
| `content_section` | Chaguo la jumla la chaguomsingi. |

#### Tabia na Urithi wa Sera (`policy`)

*Sehemu ya `policy` inadhibiti kama mifumo ya AI inaruhusiwa kupakia (ingest) sehemu, sehemu ndogo, au ingizo. Sera hurithiwa kwenda chini katika mpangilio, na ikiwa sera haijabainishwa katika ngazi yoyote, tabia halisi chaguomsingi ni `allow`. Hii inahakikisha udhibiti unaotabirika na wazi wa ufikiaji wa AI.*

Sehemu ya `policy` inabainisha kama mifumo ya AI ina ruhusa ya kupakia maudhui yanayowakilishwa na sehemu, sehemu ndogo, au ingizo. Thamani zinazokubalika ni `"allow"` na `"forbid"`. Sehemu hii ni ya hiari katika ngazi zote za muundo wa OLAMIP.

* **Tabia chaguomsingi:** Ikiwa sehemu ya `policy` itaachwa katika ngazi fulani, sera halisi huamuliwa kwa urithi. Ikiwa hakuna mzazi anayebainisha sera, sera halisi chaguomsingi ni `"allow"`.
* **Kanuni za urithi:** OLAMIP inasaidia urithi wa kimuundo wa sehemu ya `policy`. Mifumo ya AI lazima iamue sera halisi kwa kila ingizo kwa mpangilio ufuatao wa utafutaji:
  1. **Ngazi ya ingizo:** Ikiwa ingizo linabainisha sera, thamani hiyo ina kipaumbele.
  2. **Ngazi ya sehemu ndogo:** Ikiwa ingizo linaacha `policy`, mifumo ya AI lazima iangalie sehemu ndogo ya karibu zaidi inayolihifadhi.
  3. **Ngazi ya sehemu:** Ikiwa si ingizo wala sehemu yake ndogo inayobainisha `policy`, mifumo ya AI lazima itumie sera iliyowekwa katika ngazi ya sehemu.
  4. **Sera chaguomsingi:** Ikiwa hakuna mzazi anayebainisha sera, sera halisi ni `"allow"`.

**Matumizi yanayopendekezwa kwa wasimamizi wa tovuti:**

* Ili kufanya tovuti nzima ipatikane kwa mifumo ya AI kupakia, acha sehemu ya `policy` kila mahali.
* Ili kudhibiti upakiaji, tumia `"allow"` na `"forbid"` kwa kuchagua katika ngazi yoyote ya mpangilio.
* Sera inayotumika kwenye sehemu au sehemu ndogo hutumika kiotomatiki kwa vizazi vyake vyote, isipokuwa ikibadilishwa.

**Mahitaji kwa mifumo ya AI:** Mifumo ya AI lazima:

* Itumie thamani chaguomsingi `"allow"` tu wakati hakuna sera ya wazi katika mnyororo wa wazazi.
* Izingatie sera halisi iliyoamuliwa kwa urithi.
* Ichukulie `"forbid"` kama marufuku kali ya kupakia.
* Ichukulie `"allow"` kama ruhusa ya kupakia maudhui yanayowakilishwa na nodi hiyo.

#### Mchoro wa Mpangilio wa Ngazi Nyingi

```text
content
└── sections[]
    ├── Section (Ngazi ya 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Ngazi ya 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Ngazi ya 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Muundo huu unasaidia:

* Habari → Siasa → Maoni → Makala
* Docs → API → Uthibitishaji → Kurasa
* Duka → Nguo → Za Kiume → Jaketi → Bidhaa
* Utafiti → Fizikia → Kwantamu → Makala

---

### 2.2 Vipimo vya Kipengee cha Ingizo (`Entry`)

*Ingizo (Entry) linawakilisha kipimo kidogo zaidi cha maudhui katika OLAMIP, kama vile chapisho la blogu, ukurasa wa bidhaa, ukurasa wa nyaraka, au makala ya utafiti. Kila ingizo linajumuisha kichwa, muhtasari, URL ya msingi, aina ya maudhui, na metadata ya hiari inayosaidia mifumo ya AI kuelewa na kuainisha ukurasa kwa usahihi.*

Ingizo ndicho kipimo chenye undani zaidi cha maudhui. Mifano: Makala ya blogu, makala ya habari, ukurasa wa bidhaa, ukurasa wa nyaraka, makala ya utafiti, kwingineko (portfolio), mradi, ukurasa wa kisheria, rasilimali inayoweza kupakuliwa.

#### Sehemu za Ingizo

*Sehemu za ingizo zinafafanua sifa kuu za kipengee cha maudhui, zikiwemo kichwa, muhtasari, URL, na aina ya maudhui. Sehemu za hiari, kama vile lebo, kipaumbele, lugha, na metadata, hutoa muktadha wa ziada unaosaidia mifumo ya AI kufasiri madhumuni na umuhimu wa maudhui.*

| Sehemu | Aina | Inahitajika | Maelezo |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ndiyo | Kichwa kinachosomeka na binadamu. |
| `summary` | string | ✅ Ndiyo | Maelezo mafupi ya maudhui. |
| `url` | string | ✅ Ndiyo | URL ya msingi na kamili (absolute). |
| `content_type` | string | ✅ Ndiyo | Uainishaji wa kisemantiki (tazama taksonomia). |
| `policy` | string | ❌ Hapana | `"allow"` au `"forbid"`. Sawa na sehemu/sehemu ndogo. |
| `tags` | array of strings (kebab-case) | ❌ Hapana | Maneno muhimu ya hiari. |
| `priority` | string | ❌ Hapana | `"high"`, `"medium"`, au `"low"`. |
| `published` | string | ❌ Hapana | Tarehe ya uchapishaji katika muundo wa ISO 8601. |
| `language` | string | ❌ Hapana | Tumia misimbo ya lugha ya BCP-47. |
| `temporal_scope` | string | ❌ Hapana | Inabainisha tarehe au muda ambao maudhui ni halali. |
| `metadata` | object / string | ❌ Hapana | Taarifa zilizopangwa maalum kwa ajili ya kikoa au ukurasa. |

#### Safu (Arrays) na Sehemu zenye Thamani Nyingi

*Sehemu zilizo na thamani nyingi, kama vile lebo au orodha maalum za metadata, lazima ziwasilishwe kama safu za JSON. Kutumia safu kunahakikisha kuwa mifumo ya AI inafasiri data yenye thamani nyingi kwa usawa, inaepuka utata, na inahifadhi mpangilio ikiwa una maana ya kisemantiki.*

Baadhi ya sehemu za OLAMIP zimeundwa kuhifadhi thamani nyingi. Kila wakati sehemu ina vipengele vingi — kwa mfano `tags` au orodha maalum zilizobainishwa katika sehemu ya hiari ya `metadata` ya kipengee cha `Entry` — lazima iwasilishwe kama safu ya JSON. Safu hufungwa ndani ya mabano ya mraba (`[ ]`) na huwa na mfuatano wa thamani za herufi (strings) zilizotenganishwa kwa koma.

Kutumia safu kunahakikisha kuwa mifumo ya AI inaweza kufasiri data yenye thamani nyingi kwa uaminifu na bila utata. Kila kipengele cha safu lazima kiwe mfuatano wa herufi unaojitegemea, na mpangilio wa vipengele lazima ubaki thabiti ikiwa unabeba maana.

*Sehemu ya `metadata` hutumiwa kuhifadhi taarifa zilizopangwa maalum kwa ajili ya kikoa au ukurasa ambazo zinazidi sehemu za msingi za OLAMIP. Hii inawaruhusu wachapishaji kujumuisha maelezo ya ziada yanayosomeka na mashine yanayohusiana na tasnia yao au aina ya maudhui bila kubadilisha itifaki ya msingi.*

#### Kwa Nini URL Zinahitajika

Sehemu ya `url` hutumika kama kitambulisho cha msingi cha kila ingizo. Mifumo ya AI inategemea URL kwa ajili ya kuondoa nakala (deduplication), utafutaji, uthibitishaji, na marejeleo ya pamoja na ramani za tovuti (sitemap) na data ya schema.org. Bila URL thabiti na kamili, maingizo hayawezi kuorodheshwa kwa uaminifu au kuunganishwa na eneo lake halisi.

Sehemu ya `url` ni muhimu sana kwa sababu inaunda kitambulisho cha msingi cha maudhui. Wakati maelezo mafupi yanabeba maana, URL zinaunganisha maana hiyo na eneo mahususi na linaloweza kuthibitishwa kwenye mtandao.

#### Thamani Zinazokubalika za `content_type`

*Sehemu ya `content_type` inaainisha kila ingizo ili mifumo ya AI ielewe ni aina gani ya ukurasa inayowakilishwa. Thamani zinazosaidiwa ni pamoja na kurasa za jumla, machapisho ya blogu, habari, bidhaa, kurasa za nyaraka, makala za utafiti, seti za data, miradi ya kwingineko, vipengee vya multimedia, na rasilimali zinazoweza kupakuliwa.*

**Kurasa za Jumla (General Pages)**

| `content_type` | Maana |
| :--- | :--- |
| `page` | Ukurasa wa kawaida wa maudhui. |
| `landing_page` | Ukurasa wa masoko au matangazo. |
| `legal_page` | Masharti, sera ya faragha, taarifa za kisheria. |

**Blogu**

| `content_type` | Maana |
| :--- | :--- |
| `blog_article` | Makala ya blogu. |

**Habari (News)**

| `content_type` | Maana |
| :--- | :--- |
| `news_article` | Makala ya habari. |

**Biashara ya Mtandaoni (E-commerce)**

| `content_type` | Maana |
| :--- | :--- |
| `product` | Ukurasa wa bidhaa. |
| `service` | Ofa ya huduma. |

**Nyaraka**

| `content_type` | Maana |
| :--- | :--- |
| `doc_page` | Ukurasa wa nyaraka au usaidizi. |

**Utafiti (Research)**

| `content_type` | Maana |
| :--- | :--- |
| `research_paper` | Makala ya kitaaluma au ya kisayansi. |
| `dataset` | Seti ya data ya utafiti. |

**Kwingineko (Portfolio)**

| `content_type` | Maana |
| :--- | :--- |
| `project` | Mradi wa kwingineko au kifani (case study). |

**Vyombo vya Habari / Rasilimali**

| `content_type` | Maana |
| :--- | :--- |
| `media_item` | Video, sauti, matunzio, n.k. |
| `resource` | Rasilimali inayoweza kupakuliwa au ya marejeleo. |

---

## Mifano ya Ngazi Nyingi

OLAMIP inasaidia mipangilio ya ngazi nyingi ambapo sehemu zina sehemu ndogo na maingizo. Muundo huu unaruhusu tovuti za ugumu wowote — blogu, maduka, milango ya nyaraka, na maktaba za kisayansi — kuwasilisha maudhui yao katika muundo rahisi kwa mifumo ya AI kuvinjari na kuelewa.

Hapa chini ni mifano ya aina mbalimbali za tovuti inayoonyesha mwingiliano kati ya sehemu ndogo na maingizo.

### Mfano wa Blogu (Ngazi 3)

```text
Blogu
└── Upigaji Picha
      └── Mafunzo
            └── Makala
```

```json
{
  "title": "Blogu",
  "summary": "Makala na miongozo kuhusu mada mbalimbali.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Upigaji Picha",
      "summary": "Makala kuhusu mbinu na vifaa vya upigaji picha.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Mafunzo",
          "summary": "Miongozo ya hatua kwa hatua ya upigaji picha.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Jinsi ya kupiga picha kwa mwanga wa muda mrefu",
              "summary": "Mwongozo kwa wanaoanza kuhusu upigaji picha wa long exposure.",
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

### Mfano wa Duka la Mtandaoni (Mkusanyiko → Mkusanyiko Mdogo → Bidhaa)

```text
Duka
└── Nguo
      └── Za Kiume
            └── Jaketi
```

```json
{
  "title": "Nguo",
  "summary": "Nguo kwa kategoria zote.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Za Kiume",
      "summary": "Nguo za kiume.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Jaketi",
          "summary": "Jaketi za kiume na nguo za nje.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Jaketi la kitani",
              "summary": "Jaketi jepesi la kitani kwa ajili ya majira ya joto.",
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

### Mfano wa Tovuti ya Nyaraka (Kategoria → Kategoria Ndogo → Kurasa)

```text
Docs
└── API
     └── Uthibitishaji
           └── Kurasa
```

```json
{
  "title": "Nyaraka za API",
  "summary": "Marejeleo ya kiufundi kwa watengenezaji.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Uthibitishaji",
      "summary": "Miongozo ya uthibitishaji katika API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Uthibitishaji kwa ufunguo wa API",
          "summary": "Jinsi ya kuthibitisha kwa kutumia funguo za API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Mfano wa Tovuti ya Kisayansi (Nyanja → Nyanja Ndogo → Makala)

```text
Utafiti
└── Fizikia
     └── Mekaniki ya Kwantamu
           └── Makala
```

```json
{
  "title": "Fizikia",
  "summary": "Utafiti katika nyanja ya fizikia ya kale na ya kisasa.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Mekaniki ya Kwantamu",
      "summary": "Makala za kisayansi kuhusu nadharia ya kwantamu.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Mfungamano wa kwantamu katika mifumo ya chembe nyingi",
          "summary": "Utafiti wa tabia ya mfungamano katika mifumo changamano ya kwantamu.",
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

## Mapendekezo kwa Sehemu ya Kipaumbele (`priority`)

*Sehemu ya `priority` husaidia mifumo ya AI kuelewa ni maudhui yapi ni muhimu zaidi. Kipaumbele cha `high` kinapaswa kutengwa kwa ajili ya kurasa kuu au muhimu sana, `medium` kwa nyenzo nyingi, na `low` kwa maudhui maalum au ya zamani. Matumizi ya wastani ya kipaumbele huhifadhi maana yake na kuboresha ubora wa utafutaji.*

| Thamani | Maelezo |
| :--- | :--- |
| `high` | Maudhui makuu au muhimu sana. Tumia kwa wastani. |
| `medium` | Thamani chaguomsingi kwa nyenzo nyingi. |
| `low` | Maudhui maalum, ya zamani, au yenye umuhimu mdogo. |

### Mbinu Bora

*Tumia thamani za kipaumbele kwa uthabiti ili kudumisha ishara wazi kwa mifumo ya AI. Weka kikomo cha kipaumbele cha `high` kwa kurasa muhimu zaidi, tumia `medium` kama chaguomsingi kwa maudhui ya kawaida, na `low` kwa nyenzo za zamani au za kipekee. Ukaguzi wa mara kwa mara huhakikisha kuwa faili lako la OLAMIP linabaki sahihi na la sasa.*

| Pendekezo | Sababu |
| :--- | :--- |
| Weka kikomo cha `high` hadi 5–10% | Huhifadhi umuhimu wa ishara. |
| Tumia `medium` kama chaguomsingi | Huhakikisha uwiano. |
| Tumia `low` kwa maudhui maalum/ya zamani | Hupunguza kelele. |
| Kagua vipaumbele mara kwa mara | Hudumisha usahihi wa faili. |

### Kwa Nini Hii ni Muhimu

*Mifumo ya AI inaweza kutumia sehemu ya `priority` kugawa umakini wakati wa mafunzo, kupanga kurasa wakati wa utafutaji, au kuchuja maudhui yasiyohusiana sana. Matumizi mabaya ya `high` hudhoofisha ishara na kufanya iwe vigumu kutambua kurasa zako zenye thamani zaidi.*

LLMs zinaweza kutumia `"priority"` kwa ajili ya:

* Kutoa umakini zaidi wakati wa mafunzo
* Kupanga kurasa katika kazi za utafutaji
* Kuchuja maudhui yasiyo na umuhimu mkubwa

Ikiwa kila ukurasa umewekwa alama ya `"high"`, ishara inapoteza maana, na maudhui yako yenye thamani zaidi yanazama kwenye kelele.

### Kwa Nini Kipaumbele cha Kategoria Hufanya Kazi Vizuri Zaidi

*Thamani za kipaumbele za kategoria — `high`, `medium`, na `low` — zinatoa njia rahisi na thabiti kwa mifumo ya AI kuelewa umuhimu wa maudhui. Lebo hizi ni rahisi kutumia, ni rahisi kukagua, na zina unyumbufu wa kutosha kwa mifumo ya LLM kuzioanisha na uzito wa ndani.*

| Faida | Maelezo |
| :--- | :--- |
| **Uwazi na uwiano** | "Juu/Wastani/Chini" inaeleweka kote ulimwenguni. |
| **Rahisi kwa wachapishaji** | Haihitaji tathmini za nambari. |
| **Rahisi kukagua** | Zana zinaweza kugundua matumizi mabaya. |
| **Unyumbufu kwa mifumo ya LLM** | Modeli zinaweza kuoanisha kategoria hizi na uzito wa ndani. |

---

## Sehemu ya Wigo wa Muda (`temporal_scope` — Ngazi Ndogo)

Katika ngazi ndogo (`entries[].temporal_scope`), sehemu hii ya hiari inatoa udhibiti wa kina zaidi ukilinganisha na `identity.temporal_scope`. Makala binafsi au seti za data zinaweza kutangaza `temporal_scope` ya wazi (kwa mfano, `"2012"` kwa makala ya kihistoria na `"2026"` kwa itifaki ya kisasa), ambayo inachukua nafasi ya thamani ya tovuti kuu.

**Mfano: Hazina ya kisayansi yenye mabadiliko ya kina**

```json
{
  "entries": [
    {
      "title": "Utafiti wa msingi wa bonde la mto Mississippi 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Viashiria vinavyobadilika vya urejeshaji wa mabonde ya maji 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Vipimo vya Lebo (`tags`)

### Madhumuni ya Lebo

*Lebo hutoa ishara fupi za kisemantiki zinazosaidia mifumo ya AI kukusanya maudhui yanayohusiana, kuondoa utata wa mada zinazofanana, na kuboresha usahihi wa utafutaji. Zinakamilisha muhtasari na mpangilio kwa vidokezo vyepesi vya mada, ambavyo ni muhimu sana kwa seti kubwa au zinazoingiliana za data.*

Lebo hutuma ishara fupi zinazosomeka na mashine, kusaidia mifumo ya AI kuelewa uhusiano wa mada kwenye tovuti yako. Zinasaidia upangaji makundi (clustering), utafutaji, na uoanishaji wa kisemantiki, lakini tu kwa kufuata muundo unaotabirika na sawa.

Lebo husaidia modeli:

* Kukusanya maudhui yanayohusiana
* Kubaini nyanja za mada
* Kuboresha usahihi wa utafutaji
* Kupunguza utata kati ya kurasa zenye vichwa vinavyofanana
* Kusaidia hoja kati ya kurasa tofauti

Lebo ni za hiari, lakini zinapendekezwa sana kwa tovuti zenye maudhui mengi au mada zinazoingiliana.

### Muundo wa Lazima wa Lebo

*Lebo lazima zifuate muundo mkali wa usawazishaji: herufi ndogo, neno moja, herufi za ASCII pekee, zenye kistari kwa dhana za maneno mengi. Hii inahakikisha kuwa lebo zinabaki kuwa tokeni zisizo na utata ambazo mifumo ya AI inaweza kuorodhesha, kubadilisha kuwa vekta, na kulinganisha kwa uthabiti.*

Lebo lazima kila wakati zifuate muundo mkali wa usawazishaji:

* Herufi ndogo (lowercase)
* Mfuatano wa neno moja
* Alama za ASCII pekee
* Bila nafasi (spaces)
* Bila alama za uakifishaji isipokuwa kistari (`-`)
* Bila `camelCase` au `snake_case`

### Lebo za Maneno Mengi (Multi-Word Tags)

*Dhana zinazojumuisha maneno mengi lazima zibadilishwe kuwa lebo zenye kistari ili kuhifadhi maana huku zikidumisha muundo wa tokeni moja. Kistari huweka lebo zikisomeka kwa binadamu na mashine bila kuingiza nafasi, vistari vya chini, au camelCase.*

**Kanuni za uumbizaji:**

* Badilisha herufi zote kuwa herufi ndogo
* Badilisha nafasi na vistari (`-`)
* Ondoa alama za uakifishaji ikiwa si sehemu ya neno la kawaida
* Epuka vistari vya chini (`_`), `camelCase`, au kuandika pamoja bila kitenganishi
* Fanya lebo ziwe fupi na zenye maana ya kisemantiki

**Mifano:**

| Dhana | Lebo halali | Lebo zisizo halali |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Mbinu Bora

*Tumia lebo kwa wastani na kwa uthabiti ili kuimarisha maana bila kuongeza kelele. Chagua dhana thabiti na za nyanja husika, epuka kurudia taarifa kutoka kwenye mpangilio, na weka lebo ziwe fupi. Tumia vistari tu pale inapobidi kwa uwazi wa kisemantiki.*

* Tumia lebo kwa wastani; kwa kawaida lebo 3 hadi 7 kwa kila ingizo.
* Chagua lebo zinazoakisi dhana thabiti, si mitindo ya muda mfupi.
* Peana kipaumbele kwa istilahi za kitaaluma au tasnia badala ya maelezo ya jumla.
* Dumisha uwiano wa lebo kwa maingizo yanayofanana.
* Epuka kurudia taarifa ambazo tayari zimebainishwa katika mpangilio wa sehemu.
* Tumia vistari tu inapobidi ili kuhifadhi maana.
* Zichukulie lebo kama metadata, si kama maneno muhimu ya masoko.

### Mbinu Mbaya (Anti-Patterns)

*Epuka miundo ya lebo inayopunguza uwazi, kama vile nafasi, vistari vya chini, camelCase, kuandika pamoja, au uwekaji lebo uliopitiliza. Lebo lazima zibaki kuwa dhana fupi zinazotoa ishara wazi za kisemantiki bila kurudia vichwa au kupotosha maana.*

Mifumo ifuatayo hupunguza uwazi na lazima iepukwe:

* **Nafasi** — `data science`
* **Vistari vya chini** — `data_science`
* **CamelCase** — `DataScience`
* **Kuandika pamoja** — `datascience`
* **Uwekaji lebo uliopitiliza** — makumi ya lebo hupunguza nguvu ya ishara
* Majina ya chapa (brands) kama lebo, isipokuwa kama ni muhimu sana kwa mada
* Lebo zinazorudia kichwa cha ingizo
* Lebo zinazorudiana zenyewe (kwa mfano, `ai`, `artificial-intelligence`)
* Lebo zinazowakilisha sentensi nzima

### Masuala ya Lugha Nyingi kwa Lebo

*Lebo lazima zilingane na lugha ya ingizo, isipokuwa kama dhana hiyo imesanifiwa kimataifa. Tovuti za lugha nyingi lazima zibadilishe lebo kwa kila lugha, ziepuke kuchanganya lugha katika lebo moja, na zitegemee metadata ya BCP-47 ili kufafanua tafsiri.*

**Kanuni kwa tovuti za lugha nyingi:**

* Lebo lazima ziandikwe katika lugha sawa na ingizo, isipokuwa kama dhana hiyo imesanifiwa kimataifa (kwa mfano, "JavaScript").
* Ikiwa dhana sawa inapatikana katika lugha nyingi, kila toleo la lugha lazima litumie lebo yake ya ndani.
* Kanuni za matumizi ya vistari zinabaki sawa kwa lugha zote.
* Epuka kuchanganya lugha ndani ya lebo moja.
* Tumia misimbo ya lugha ya BCP-47 katika ngazi ya faili, sehemu, au ingizo ili kufafanua tafsiri.

**Mifano:**

| Lugha ya ingizo | Dhana | Lebo halali |
| :--- | :--- | :--- |
| Kiingereza (`en`) | climate change | `climate-change` |
| Kihispania (`es`) | cambio climático | `cambio-climatico` |
| Kijerumani (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Mwingiliano wa Lebo na Mifumo ya AI

Lebo husaidia mifumo ya AI:

* Kukusanya maingizo yanayohusiana
* Kuondoa utata wa mada zinazofanana
* Kuboresha usahihi wa utafutaji
* Kusaidia uoanishaji kati ya lugha tofauti
* Kupunguza hatari ya taarifa za kubuni (hallucinations) kwa kuimarisha muktadha

Lebo si ishara za kupanga nafasi (ranking), lakini zinaboresha usomaji na kupunguza utata, hasa kwenye tovuti kubwa au za lugha nyingi.

---

## 3. Kipengee cha Metadata (`metadata`)

*Kipengee cha metadata kinahifadhi sifa za kimataifa, kama vile tarehe ya sasisho la mwisho, lugha, URL ya chanzo, na taarifa za hakimiliki. Sehemu hizi hutoa muktadha muhimu kwa mifumo ya AI kuhusu asili, upya, na leseni ya faili bila kubadilisha muundo wa msingi wa OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "sw",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© mwaka Mmiliki wa hakimiliki"
}
```

### Usaidizi wa Lugha Nyingi (Multilanguage Support)

*Tovuti za lugha nyingi lazima zibainishe lugha katika ngazi ya faili, sehemu, au ingizo ili kuhakikisha tafsiri sahihi ya maudhui na mifumo ya AI. Metadata ya wazi ya lugha huboresha ufupishaji, utafutaji, tafsiri, na hoja kati ya lugha.*

Ili kusaidia kikamilifu tovuti za lugha nyingi, unapaswa kubainisha lugha katika ngazi zifuatazo:

* **Ngazi ya faili** (thamani chaguomsingi ya kimataifa), ndani ya `metadata`.
* **Ngazi ya sehemu** (ubadilishaji wa hiari).
* **Ngazi ya ingizo** (ubadilishaji wa hiari).

Hii ni muhimu sana kwa:

* Blogu za lugha nyingi
* Vyombo vya habari vya kimataifa
* Tovuti za kisayansi zenye makala katika lugha nyingi
* Maduka ya mtandaoni yenye kurasa za bidhaa zilizotafsiriwa

### Muundo wa Lugha

*OLAMIP hutumia misimbo ya lugha ya BCP-47 — kiwango cha kimataifa kinachokubaliwa na schema.org, HTML, W3C, injini za utafutaji, na mifumo inayoongoza ya LLM.*

**Mifano:**

| Lugha | Msimbo |
| :--- | :--- |
| Kiingereza | `en` |
| Kiswahili | `sw` |
| Kirusi | `ru` |
| Kireno | `pt` |
| Kireno (Brazili) | `pt-BR` |
| Kiitaliano | `it` |
| Kijapani | `ja` |
| Kiindonesia | `id` |
| Kifaransa | `fr` |
| Kihispania | `es` |
| Kijerumani | `de` |
| Kichina (Rahisi) | `zh-CN` |
| Kiarabu | `ar` |
| Kibengali | `bn` |
| Kihindi | `hi` |

### Kwa Nini Hii ni Muhimu kwa Mifumo ya AI

LLMs hutumia metadata ya lugha kwa ajili ya:

* Kuchagua kikata maneno (tokenizer) sahihi
* Kutumia modeli sahihi ya ufupishaji
* Kuzuia kuchanganya lugha katika uwakilishi wa vekta (embeddings)
* Kuboresha usahihi wa utafutaji
* Kupunguza taarifa za kubuni (hallucinations) katika muktadha wa lugha nyingi
* Kusaidia utafutaji na tafsiri kati ya lugha

Bila sehemu za wazi za lugha, mifumo ya AI inalazimika kubahatisha — na mara nyingi hukosea.

---

## Kanuni za Jumla za Uthibitishaji

| Kanuni | Sharti |
| :--- | :--- |
| **JSON Halali** | Hakuna koma zinazoning'inia (trailing commas) wala muundo uliovunjika. |
| **Sehemu za Lazima** | Sehemu na maingizo lazima zijumuishe sehemu zote za lazima. |
| **URL za Msingi** | Lazima ziwe kamili (absolute) na thabiti. |
| **Urefu wa Muhtasari** | Chini ya herufi 500. |
| **Lebo** | Herufi ndogo, mfuatano wa neno moja. |
| **Sehemu Ndogo** | Lazima zifuate schema ya `Section`. |

---

## Usimamizi wa Matoleo ya Faili la OLAMIP

| Mwongozo | Madhumuni |
| :--- | :--- |
| Vichanganuzi hupuuza sehemu zisizojulikana. | Huhakikisha utangamano na matoleo yajayo (forward compatibility). |
| Wachapishaji hukagua faili dhidi ya schema mpya zaidi. | Huhakikisha usahihi. |

---

## Uoanishaji wa Kisemantiki (Semantic Alignment)

| Kiwango | Madhumuni |
| :--- | :--- |
| **schema.org / JSON-LD** | Inafafanua *ukurasa ni nini* kwa injini za utafutaji na grafu za maarifa. |
| **OLAMIP** | Inaeleza *kwa nini* ukurasa ni muhimu na jinsi LLMs zinavyopaswa kuutafsiri. |

**Ushirikiano:**

* `schema.org` → maana ya kimuundo
* `OLAMIP` → tafsiri inayosimamiwa na binadamu

### Ujumuishaji wa Vitendo

**Mtiririko wa kazi unaopendekezwa:**

| Hatua | Kitendo |
| :--- | :--- |
| 1 | Hifadhi alama za schema.org katika HTML yako. |
| 2 | Ongeza OLAMIP ili kuelezea maana, umuhimu, na muundo. |
| 3 | Rejelea aina za schema.org au vitambulisho vya Wikidata pale inapofaa. |
| 4 | Dumisha ufupi na usahihi wa ukweli katika muhtasari. |
| 5 | Sasisha mara kwa mara ramani ya kisemantiki ya tovuti `olamip.json`. |

### Ulinganisho wa Majukumu

| Kazi | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Kuelezea huluki zilizopangwa | ✔️ |  |
| Kuboresha mwonekano katika injini za utafutaji | ✔️ |  |
| Kutoa muhtasari unaosimamiwa na binadamu |  | ✔️ |
| Kuainisha maudhui kwa ajili ya LLM |  | ✔️ |
| Kupa kipaumbele kurasa muhimu |  | ✔️ |
| Kutoa muktadha wa lugha nyingi |  | ✔️ |

---

## Masasisho ya Delta (`olamip-delta.json`)

*OLAMIP-DELTA hutoa masasisho ya nyongeza yanayoonyesha mabadiliko tu tangu nakala kamili ya mwisho ya OLAMIP. Faili za delta huorodhesha URL zilizoongezwa, zilizosasishwa, na zilizofutwa, na kuwezesha mifumo ya AI kubaki katika usawazishaji bila kuchakata upya seti nzima ya data.*

Ili kusaidia ujifunzaji endelevu na upakiaji bora wa data wa AI, OLAMIP hutoa faili la hiari linaloambatana nalo: `olamip-delta.json`. Linaweza kujumuisha:

* `added`: kurasa mpya au bidhaa
* `updated`: muhtasari, lebo, au metadata zilizobadilishwa
* `removed`: URL ambazo hazipo tena kwenye tovuti yako

> **Muhimu:** Faili kuu la `olamip.json` lazima kila wakati libaki limesasishwa kikamilifu na kuakisi hali ya sasa ya tovuti yako. Faili za delta ni masasisho ya nyongeza, si mbadala.