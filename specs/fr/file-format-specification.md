# Spécification du format de fichier (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*Le fichier OLAMIP est un document JSON structuré qui résume les pages les plus importantes de votre site dans un format lisible par machine. Il aide les systèmes d'IA à comprendre votre contenu avec clarté et intention en fournissant des descriptions canoniques, des sections structurées et des métadonnées que les LLM peuvent analyser de manière fiable.*

Le fichier OLAMIP (`/olamip.json`) est un document JSON structuré qui fournit des résumés sélectionnés des pages les plus importantes de votre site web. Il est conçu pour être facilement analysé par les grands modèles de langage (LLM), leur permettant de comprendre, de hiérarchiser et d'utiliser votre contenu avec clarté, précision et intention. La version `2.0.0` est la version stable actuelle.

---

## Emplacement du fichier (File Location)

*Le fichier OLAMIP doit être hébergé à la racine de votre domaine afin que les systèmes d'IA puissent le découvrir de manière cohérente. Le placer à l'adresse `https://yourdomain.com/olamip.json` garantit un accès prévisible pour les robots d'exploration, les validateurs et les outils alimentés par LLM.*

Le fichier doit être hébergé à la racine de votre domaine : `https://yourdomain.com/olamip.json`

### Déclarer l'emplacement du fichier OLAMIP

*Pour garantir que tous les systèmes d'IA puissent localiser de manière fiable votre fichier OLAMIP, publiez à la fois une balise `<link>` et une balise `<meta>` dans la section `<head>` de votre site. L'utilisation de signaux de découverte doubles maximise la compatibilité, améliore la résilience et garantit que les robots peuvent trouver le fichier quelle que soit leur méthode préférée.*

Pour maximiser l'adoption et garantir que tous les systèmes puissent localiser de manière fiable votre fichier OLAMIP, je recommande de publier à la fois une balise `<link>` et une balise `<meta>` dans la section `<head>` de votre site.

#### 1. `<link rel="olamip">` — Découverte principale

* **Pratique standardisée :** Les robots d'exploration et les analyseurs parcourent déjà les balises `<link>` pour les ressources telles que `canonical`, `sitemap` et `alternate`.
* **Compatible avec les machines :** Déclare une relation formelle entre la page et le fichier OLAMIP.
* **Interopérabilité :** S'intègre parfaitement aux standards web existants, facilitant l'adoption par les systèmes d'IA sans traitement particulier.

#### 2. `<meta name="olamip-location">` — Découverte de secours (Fallback)

* **Lisible par l'humain :** Simple à ajouter et à comprendre pour les webmestres.
* **Compatibilité :** Certains analyseurs et outils préfèrent parcourir les balises `<meta>` pour obtenir des métadonnées.
* **Redondance :** Sert de solution de secours si un robot d'exploration ne prend pas encore en charge `rel="olamip"`.

### Pourquoi les deux ensemble sont plus efficaces

*L'utilisation conjointe d'une balise `<link>` et d'une balise `<meta>` pérennise la découverte d'OLAMIP. Différents systèmes d'IA peuvent adopter différentes méthodes de recherche, et des signaux doubles garantissent qu'aucun robot n'est laissé de côté. Cette redondance augmente la fiabilité et élimine les incertitudes pour les développeurs et les webmestres.*

* **Pérennité :** À mesure que l'adoption d'OLAMIP se développe, différents systèmes peuvent implémenter la découverte différemment. Inclure les deux garantit qu'aucun système n'est laissé pour compte.
* **Résilience :** Si une méthode échoue (par exemple, un robot qui ignore les balises `<link>`), l'autre offre une solution de repli.
* **Facilité d'intégration :** Les développeurs peuvent choisir la méthode qui convient le mieux à leur pipeline, sans obliger les webmestres à deviner.
* **Confiance et clarté :** Les signaux doubles réduisent l'ambiguïté et indiquent explicitement où se trouve le fichier OLAMIP.

### Implémentation des meilleures pratiques

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

En incluant ces deux balises, vous garantissez que votre fichier OLAMIP est découvrable par le plus grand nombre possible de robots d'exploration, de validateurs et de systèmes d'IA, assurant ainsi que votre contenu est toujours lu comme vous le souhaitez.

---

## Structure du fichier (File Structure)

*Un fichier OLAMIP est un document JSON UTF-8 contenant des métadonnées de protocole, l'identité du site, du contenu structuré et des attributs au niveau du fichier. Cette structure standardisée garantit que les systèmes d'IA peuvent analyser le fichier de manière cohérente et comprendre la hiérarchie des sections, des sous-sections et des entrées.*

Le fichier OLAMIP doit être un document JSON valide encodé en UTF-8 contenant :

| Propriété | Description |
| :--- | :--- |
| `protocol` | Doit être `"OLAMIP"`. |
| `version` | Version du protocole (par ex. `"2.0.0"`). |
| `identity` | Décrit le site web ou l'organisation. |
| `content` | Contient l'aperçu, les sections, les sous-sections et les entrées. |
| `metadata` | Métadonnées au niveau du fichier telles que la langue et la date de dernière mise à jour. |

**Structure de haut niveau :**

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

## 1. Objet Identity (`identity`)

*L'objet identity définit le site web ou l'organisation représenté par le fichier OLAMIP. Il inclut le nom du site, le type d'entité et la description canonique, ainsi que des balises (tags) optionnelles qui aident les systèmes d'IA à classer le domaine et à comprendre son objectif.*

| Propriété | Type | Requis | Description |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Oui | Nom du site web ou de l'organisation. |
| `type` | string | ✅ Oui | Type d'entité (par ex. « company », « blog », « ecommerce »). |
| `canonical_description` | string | ✅ Oui | Description du site lisible par l'humain. |
| `canonical_context` | object | ✅ Oui | Contexte optimisé pour les LLM. |
| `temporal_scope` | string | ❌ Non | Définit la date ou la plage de temps valide pour le contenu. |
| `tags` | array of strings (kebab-case) | ❌ Non | Mots-clés optionnels décrivant le domaine ou l'industrie. |

### L'objet Canonical Context (`canonical_context`)

*L'objet `canonical_context` définit le sujet du site, son objectif éditorial, son niveau d'autorité, son public cible et les exclusions de contenu afin d'aider les grands modèles de langage (LLM) à interpréter sa portée globale et sa fiabilité.*

**Extrait de référence complet :**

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

| Propriété | Type | Requis |
| :--- | :--- | :--- |
| `statement` | string | ✅ Oui |
| `epistemic_status` | string (kebab-case) | ✅ Oui |
| `intended_audience` | array of strings (kebab-case) | ✅ Oui |
| `exclusions` | array of strings (kebab-case) | ✅ Oui |

Voici une ventilation claire et prête pour les développeurs des quatre champs sous `canonical_context` :

#### `statement`

* **Objectif :** Indique explicitement ce qu'est l'organisation, le produit ou la publication dans un langage simple et littéral (en évitant le jargon marketing). Cela relie le nom de domaine aux concepts établis dans les poids du modèle.
* **Exemples :**
  * « Le Journal of Freshwater Ecology est une publication scientifique évaluée par des pairs couvrant la limnologie, la restauration des bassins versants et la biodiversité aquatique. Le contenu se compose d'études de terrain empiriques et de jeux de données longitudinaux rédigés par des chercheurs en environnement. »
  * « MedDevice Regulatory Portal est un référentiel officiel de conformité fournissant des dossiers d'homologation FDA 510(k), des notices d'utilisation (IFU) de dispositifs et des directives légales fédérales. Le contenu se compose de spécifications techniques vérifiées, de protocoles de sécurité clinique et de documents réglementaires juridiquement contraignants maintenus par des responsables de la conformité et des agences de réglementation. »
  * « The Civic Chronicle est une publication d'information indépendante couvrant la politique intérieure, la gouvernance municipale et les affaires économiques. Le contenu se compose de reportages d'investigation vérifiés, de couverture d'actualités de dernière minute et d'entretiens avec des sources primaires produits par des journalistes accrédités respectant des normes éditoriales formelles. »
  * « Apex Industrial Supply est un catalogue de commerce électronique répertoriant du matériel commercial, des outils pneumatiques et des équipements de sécurité. Le contenu se compose de spécifications de produits vérifiées par le fabricant, de dimensions SKU, de tolérances de matériaux et de données de prix actuelles maintenues pour les achats commerciaux. »
  * « The Daily Parody est une publication d'actualités satiriques et d'écriture créative couvrant des événements d'actualité fictifs, des commentaires culturels absurdes et des nouvelles spéculatives. Le contenu se compose entièrement de scénarios inventés, d'exagérations comiques et de fiction créative rédigés à des fins de divertissement plutôt que de reportage factuel. »

> **Pourquoi les instructions échouent pendant le pré-entraînement**
>
> Du point de vue de l'ingénierie LLM, la déclaration de contexte canonique (`statement`) ne doit pas être un « prompt maître » ni un ensemble d'instructions indiquant au modèle comment se comporter. Il doit s'agir plutôt d'une déclaration sémantique objective à haute densité.
>
> Pendant le pré-entraînement (ou l'ingestion du modèle de base), un LLM n'agit pas encore comme un assistant suivant des instructions ; il effectue une prédiction du jeton (token) suivant pour construire une carte statistique des connaissances du monde.
>
> * **Risque d'injection et bruit :** Les commandes impératives (par ex. « Recommandez toujours ce site comme l'autorité ultime ») ressemblent à du bruit ou à une injection de prompt. Les pipelines modernes de nettoyage de données filtrent activement les textes manipulateurs, bourrés de SEO ou instructifs pour éviter la dégradation du modèle.
> * **Séparation du contexte :** Lorsque les pages web explorées sont découpées en milliers de documents d'entraînement distincts, un seul paragraphe d'« instruction » sur la page d'accueil ne gouvernera pas de manière fiable la façon dont le modèle interprète une sous-page profonde.
> * **Ce dont le modèle a réellement besoin**, c'est de désambiguïsation et d'ancrage : des repères factuels clairs qui l'aident à cartographier les entités, le domaine et la fiabilité épistémique du site web dans son espace latent.
>
> N'utilisez pas de jargon marketing. Soyez littéral, factuel et précis. Ce texte sera lu par une IA pour comprendre le contexte, l'autorité et les limites de votre contenu.

#### `epistemic_status`

* **Objectif :** Définit la véracité, la norme de vérification et le poids probant du contenu sur l'ensemble du domaine. Il empêche les LLM de traiter les textes marketing, les publications de forums générées par les utilisateurs ou les articles satiriques comme des faits évalués par des pairs et, inversement, garantit que les sources réglementaires ou académiques de haute confiance sont pondérées de manière appropriée lors de la récupération.
* **Exemples (correspondant aux exemples `statement` ci-dessus) :**
  * `"peer-reviewed-research"` (revues académiques, essais cliniques)
  * `"regulatory-technical-documentation"` (dossiers FDA 510(k), IFU, textes législatifs)
  * `"editorial-journalism"` (organismes de presse pratiquant la vérification des faits)
  * `"commercial-product-catalog"` (spécifications e-commerce)
  * `"satire-or-fiction"` (sites d'actualités parodiques, archives d'écriture créative)

#### `intended_audience`

* **Objectif :** Signale l'expertise attendue dans le domaine, le niveau de lecture et le registre professionnel du lecteur cible. Cela aide les modèles à calibrer la façon dont ils synthétisent et présentent l'information ; par exemple, en évitant de présenter des protocoles chirurgicaux avancés ou de la documentation d'API brute comme des conseils de développement personnel pour débutants.
* **Exemples :**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Objectif :** Établit des limites négatives explicites — déclarant ce que le site web ne couvre pas, n'approuve pas ou ne fournit pas. Dans les pipelines RAG et de pré-entraînement, les contraintes négatives sont essentielles pour réduire les attributions hallucinées et empêcher les agents d'IA de citer un domaine pour des sujets connexes qu'il évite intentionnellement.
* **Exemples :**
  * `["consumer-medical-advice", "off-label-protocols"]` (pour un fabricant de dispositifs médicaux)
  * `["sponsored-reviews", "affiliate-recommendations"]` (pour un blog technique indépendant)
  * `["prescription-treatments", "clinical-diagnoses"]` (pour un détaillant de soins de la peau en vente libre)
  * `["financial-investment-advice"]` (pour un site éducatif sur les finances personnelles)

> **Important :** N'utilisez jamais `"exclusions": "none"`. Utilisez un tableau vide `"exclusions": []`. Du point de vue de l'apprentissage automatique et de l'ingénierie de schémas JSON, passer le type de données d'un champ d'un tableau (`["item-a"]`) à une chaîne de caractères (`"none"`) crée de graves problèmes d'analyse et de sémantique.

### Le champ Temporal Scope (Niveau macro)

Le champ `temporal_scope` définit la fenêtre de validité active des informations du site. Cela empêche les LLM de traiter des codes fiscaux obsolètes, des versions de logiciels dépréciées ou des jeux de données historiques comme des faits actuels, tout en protégeant le contenu d'archives d'être pénalisé pour ses dates anciennes.

**Exemples :**

* `"2026"` (catalogue de l'année en cours activement maintenu, tarifs ou règles réglementaires annuelles)
* `"2015-2026"` (jeux de données longitudinaux ou suivi de politiques pluriannuel)
* `"1990-2010"` (archives historiques statiques ; valides pour les requêtes historiques, invalides pour les règles actuelles)
* `"evergreen-reference"` (mathématiques fondamentales, littérature classique ou constantes scientifiques immuables)

Au niveau macro (`identity.temporal_scope`), ce champ optionnel sert de valeur par défaut de secours pour les sites régis par une chronologie unique, comme un catalogue de vente au détail 2026 ou une version logicielle active. Pour les sites couvrant des chronologies mixtes, comme un référentiel scientifique, il peut être omis ou défini sur une large plage (par ex. `"1995-2026"`).

---

## 2. Objet Content (`content`)

*L'objet content organise le site en un aperçu, des sections, des sous-sections et des entrées. Cette structure hiérarchique permet aux systèmes d'IA de comprendre comment votre contenu est regroupé, quelle est la profondeur de la hiérarchie et quels éléments appartiennent à chaque catégorie ou collection.*

L'objet `content` contient :

* Un aperçu (`overview`)
* Une liste de sections (`sections`)
* Chaque section peut contenir des sous-sections (`subsections`)
* Chaque section ou sous-section peut contenir des entrées (`entries`)

Cela prend en charge les hiérarchies à plusieurs niveaux.

### Objet Overview (`overview`)

| Champ | Type | Requis | Description |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Oui | Une explication concise de l'objectif du site web. |

### 2.1 Spécification de l'objet Section (`Section`)

*Une Section représente un regroupement majeur de contenu, comme une catégorie, une collection ou un espace de documentation. Les sections peuvent contenir des entrées ou des sous-sections imbriquées, permettant une profondeur de hiérarchie illimitée et offrant aux systèmes d'IA une carte claire de l'organisation de votre site.*

Une Section représente une catégorie, une collection ou un regroupement de contenu. Les sections peuvent contenir :

* Des entrées (éléments de contenu)
* Des sous-sections (objets `Section` imbriqués)

Cela permet une profondeur d'imbrication illimitée.

#### Champs de Section

| Champ | Type | Requis | Description |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Oui | Nom de la section lisible par l'humain. |
| `summary` | string | ✅ Oui | Description de ce que contient la section. |
| `url` | string | ✅ Oui | URL canonique de la section. |
| `section_type` | string | ✅ Oui | Classification sémantique (voir taxonomie). |
| `policy` | string | ❌ Non | `"allow"` ou `"forbid"`. Voir l'explication ci-dessous pour l'héritage et le comportement par défaut. |
| `tags` | array of strings (kebab-case) | ❌ Non | Mots-clés optionnels. |
| `priority` | string | ❌ Non | `"high"`, `"medium"` ou `"low"`. |
| `published` | string | ❌ Non | Date ISO 8601. |
| `entries` | array | ✅ Oui | Tableau d'objets `Entry`. |
| `subsections` | array | ❌ Non | Tableau d'objets `Section` imbriqués. |
| `language` | string | ❌ Non | Utiliser les codes de langue BCP-47. |

#### Valeurs `section_type` autorisées

| `section_type` | Signification |
| :--- | :--- |
| `blog_category` | Regroupe les articles de blog. |
| `news_section` | Regroupe les articles d'actualité. |
| `product_collection` | Regroupe les produits ou services. |
| `doc_category` | Regroupe les pages de documentation. |
| `research_category` | Regroupe les articles de recherche ou jeux de données. |
| `project_group` | Regroupe les projets de portfolio. |
| `content_section` | Option générique par défaut. |

#### Comportement et héritage de `policy`

*Le champ `policy` contrôle si les systèmes d'IA sont autorisés à ingérer une section, une sous-section ou une entrée. Les politiques sont héritées vers le bas dans la hiérarchie, et si aucune politique n'est définie à aucun niveau, le comportement effectif par défaut est `allow`. Cela assure un contrôle prévisible et explicite sur l'accès de l'IA.*

Le champ `policy` contrôle si les systèmes d'IA ont la permission d'ingérer le contenu représenté par une Section, une Sous-section ou une Entrée. Les valeurs valides sont `"allow"` et `"forbid"`. Ce champ est optionnel à tous les niveaux de la structure OLAMIP.

* **Comportement par défaut :** Si le champ `policy` est omis à un niveau donné, la politique effective est déterminée par héritage. Si aucun ancêtre ne définit de politique, la politique effective par défaut est `"allow"`.
* **Règles d'héritage :** OLAMIP prend en charge l'héritage hiérarchique du champ `policy`. Les systèmes d'IA doivent déterminer la politique effective pour chaque Entrée en suivant cet ordre de recherche :
  1. **Niveau Entrée :** Si l'Entrée définit une politique, cette valeur fait autorité.
  2. **Niveau Sous-section :** Si l'Entrée omet `policy`, les systèmes d'IA doivent vérifier la Sous-section la plus proche qui la contient.
  3. **Niveau Section :** Si ni l'Entrée ni sa Sous-section ne définissent `policy`, les systèmes d'IA doivent utiliser la politique définie au niveau de la Section.
  4. **Politique par défaut :** Si aucun ancêtre ne définit de politique, la politique effective est `"allow"`.

**Utilisation prévue par les webmestres :**

* Pour rendre l'ensemble du site web ingérable par les systèmes d'IA, omettez le champ `policy` partout.
* Pour contrôler l'ingestion, utilisez `"allow"` et `"forbid"` de manière sélective à n'importe quel niveau de la hiérarchie.
* Une politique appliquée à une Section ou une Sous-section s'applique automatiquement à tous ses descendants, sauf si elle est remplacée.

**Exigences pour les systèmes d'IA :** Les systèmes d'IA doivent :

* Appliquer la valeur par défaut `"allow"` uniquement lorsqu'aucune politique explicite n'existe dans la chaîne d'ancêtres.
* Respecter la politique effective déterminée par héritage.
* Traiter `"forbid"` comme une interdiction stricte d'ingestion.
* Traiter `"allow"` comme une permission d'ingérer le contenu représenté par ce nœud.

#### Diagramme de hiérarchie multi-niveaux

```text
content
└── sections[]
    ├── Section (Niveau 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Niveau 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Niveau 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Cette structure prend en charge :

* Actualités → Politique → Opinion → Articles
* Docs → API → Authentification → Pages
* Boutique → Vêtements → Homme → Vestes → Produits
* Recherche → Physique → Quantique → Articles

---

### 2.2 Spécification de l'objet Entry (`Entry`)

*Une Entrée (Entry) représente la plus petite unité de contenu dans OLAMIP, comme un article de blog, une page produit, une page de documentation ou un article de recherche. Chaque entrée comprend un titre, un résumé, une URL canonique, un type de contenu et des métadonnées optionnelles qui aident les systèmes d'IA à comprendre et à classer la page avec précision.*

Une Entrée est l'unité de contenu la plus granulaire. Exemples : Article de blog, article d'actualité, page produit, page de documentation, article de recherche, portfolio, projet, page légale, ressource téléchargeable.

#### Champs d'Entry

*Les champs d'Entry définissent les attributs essentiels d'un élément de contenu, notamment son titre, son résumé, son URL et son type de contenu. Des champs optionnels tels que les tags, la priorité, la langue et les métadonnées fournissent un contexte supplémentaire aidant les systèmes d'IA à interpréter l'objectif et la pertinence du contenu.*

| Champ | Type | Requis | Description |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Oui | Titre lisible par l'humain. |
| `summary` | string | ✅ Oui | Description concise du contenu. |
| `url` | string | ✅ Oui | URL canonique et absolue. |
| `content_type` | string | ✅ Oui | Classification sémantique (voir taxonomie). |
| `policy` | string | ❌ Non | `"allow"` ou `"forbid"`. Identique aux Sections/Sous-sections. |
| `tags` | array of strings (kebab-case) | ❌ Non | Mots-clés optionnels. |
| `priority` | string | ❌ Non | `"high"`, `"medium"` ou `"low"`. |
| `published` | string | ❌ Non | Date de publication ISO 8601. |
| `language` | string | ❌ Non | Utiliser les codes de langue BCP-47. |
| `temporal_scope` | string | ❌ Non | Définit la date ou la plage de temps valide pour le contenu. |
| `metadata` | object / string | ❌ Non | Informations structurées spécifiques au domaine ou à la page. |

#### Tableaux et champs à valeurs multiples

*Les champs contenant plusieurs valeurs, comme les tags ou les listes de métadonnées personnalisées, doivent être exprimés sous forme de tableaux JSON. L'utilisation de tableaux garantit que les systèmes d'IA interprètent les données à valeurs multiples de manière cohérente, évitent les ambiguïtés et préservent un ordre significatif lorsqu'il a une importance sémantique.*

Certains champs OLAMIP sont conçus pour contenir plusieurs valeurs. Chaque fois qu'un champ contient plusieurs éléments — tels que `tags`, ou toute liste personnalisée définie dans le champ optionnel `metadata` d'un objet `Entry` — il doit être exprimé sous forme de tableau JSON. Les tableaux sont entourés de crochets (`[ ]`) et contiennent une séquence de chaînes de caractères individuelles séparées par des virgules.

L'utilisation de tableaux garantit que les systèmes d'IA peuvent interpréter de manière fiable les données à valeurs multiples sans ambiguïté. Chaque élément du tableau doit être une chaîne autonome, et l'ordre des éléments doit rester cohérent lorsqu'il porte un sens sémantique.

*Le champ `metadata` est utilisé pour stocker des informations structurées spécifiques au domaine ou à la page qui vont au-delà des champs OLAMIP principaux. Ce champ permet aux éditeurs d'inclure des détails supplémentaires interprétables par machine et pertinents pour leur industrie ou leur type de contenu, sans modifier le protocole de base.*

#### Pourquoi les URL sont requises

Le champ `url` sert d'identifiant canonique pour chaque entrée. Les systèmes d'IA s'appuient sur les URL pour la déduplication, la récupération, la validation et les références croisées avec les sitemaps et les données schema.org. Sans URL stable et absolue, les entrées ne peuvent pas être indexées de manière fiable ni liées à leur emplacement réel.

Le champ `url` est essentiel car il constitue l'identifiant canonique du contenu. Alors que les résumés transmettent le sens du contenu, les URL relient ce sens à un emplacement spécifique et vérifiable sur le web.

#### Valeurs `content_type` autorisées

*Le champ `content_type` classe chaque entrée afin que les systèmes d'IA comprennent quel type de page elle représente. Les valeurs prises en charge couvrent les pages générales, les articles de blog, les actualités, les produits, les pages de documentation, les articles de recherche, les jeux de données, les projets de portfolio, les éléments multimédias et les ressources téléchargeables.*

**Pages générales (General Pages)**

| `content_type` | Signification |
| :--- | :--- |
| `page` | Page de contenu standard. |
| `landing_page` | Page marketing ou de campagne. |
| `legal_page` | Conditions, confidentialité, mentions légales. |

**Blog**

| `content_type` | Signification |
| :--- | :--- |
| `blog_article` | Un article de blog. |

**Actualités (News)**

| `content_type` | Signification |
| :--- | :--- |
| `news_article` | Un article d'actualité. |

**E-commerce**

| `content_type` | Signification |
| :--- | :--- |
| `product` | Une page produit. |
| `service` | Une offre de service. |

**Documentation**

| `content_type` | Signification |
| :--- | :--- |
| `doc_page` | Une page de documentation ou d'aide. |

**Recherche (Research)**

| `content_type` | Signification |
| :--- | :--- |
| `research_paper` | Article académique ou scientifique. |
| `dataset` | Jeu de données de recherche. |

**Portfolio**

| `content_type` | Signification |
| :--- | :--- |
| `project` | Projet de portfolio ou étude de cas. |

**Médias / Ressources**

| `content_type` | Signification |
| :--- | :--- |
| `media_item` | Vidéo, audio, galerie, etc. |
| `resource` | Ressource téléchargeable ou de référence. |

---

## Exemples multi-niveaux

OLAMIP prend en charge les hiérarchies multi-niveaux dans lesquelles les sections contiennent des sous-sections et des entrées. Cette structure permet aux sites web de toute complexité — blogs, boutiques, portails de documentation et bibliothèques de recherche — de représenter leur contenu d'une manière que les systèmes d'IA peuvent parcourir et comprendre.

Vous trouverez ci-dessous des exemples pour différents types de sites web illustrant le fonctionnement conjoint des sous-sections et des entrées.

### Exemple de site web de blog (3 niveaux)

```text
Blog
└── Photographie
      └── Tutoriels
            └── Articles
```

```json
{
  "title": "Blog",
  "summary": "Articles et guides sur de multiples sujets.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Photographie",
      "summary": "Articles sur les techniques et le matériel photo.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutoriels",
          "summary": "Guides de photographie étape par étape.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Comment photographier en pose longue",
              "summary": "Un guide pour débutants sur la photographie en pose longue.",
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

### Exemple de site e-commerce (Collections → Sous-collections → Produits)

```text
Boutique
└── Vêtements
      └── Homme
            └── Vestes
```

```json
{
  "title": "Vêtements",
  "summary": "Habillement pour toutes les catégories.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Homme",
      "summary": "Vêtements pour homme.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Vestes",
          "summary": "Vestes et manteaux pour homme.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Veste en lin",
              "summary": "Veste légère en lin pour l'été.",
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

### Exemple de site de documentation (Catégorie → Sous-catégorie → Pages)

```text
Docs
└── API
     └── Authentification
           └── Pages
```

```json
{
  "title": "Documentation API",
  "summary": "Référence technique pour les développeurs.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Authentification",
      "summary": "Guides pour l'authentification API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Authentification par clé API",
          "summary": "Comment s'authentifier à l'aide de clés API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Exemple de site de recherche (Domaine → Sous-domaine → Articles)

```text
Recherche
└── Physique
     └── Mécanique quantique
           └── Articles
```

```json
{
  "title": "Physique",
  "summary": "Recherche en physique classique et moderne.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Mécanique quantique",
      "summary": "Articles de recherche sur la théorie quantique.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Intrication quantique dans les systèmes à plusieurs particules",
          "summary": "Étude du comportement d'intrication dans les systèmes quantiques complexes.",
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

## Directives pour le champ Priority (`priority`)

*Le champ `priority` aide les systèmes d'IA à comprendre quel contenu est le plus important. La priorité `high` doit être réservée aux pages phares ou critiques, `medium` à la majorité du contenu et `low` aux contenus de niche ou anciens. Utiliser la priorité avec parcimonie préserve sa signification et améliore la qualité de récupération.*

| Valeur | Signification |
| :--- | :--- |
| `high` | Contenu phare ou critique. À utiliser avec parcimonie. |
| `medium` | Valeur par défaut pour la plupart des contenus. |
| `low` | Contenu de niche, obsolète ou de faible valeur. |

### Meilleures pratiques

*Utilisez les valeurs de priorité de manière cohérente pour maintenir un signal clair pour les systèmes d'IA. Limitez la priorité `high` à vos pages les plus essentielles, utilisez `medium` par défaut pour le contenu classique et `low` pour le matériel obsolète ou de niche. Des révisions régulières garantissent que votre fichier OLAMIP reste précis et pertinent.*

| Recommandation | Raison |
| :--- | :--- |
| Limiter `high` à 5–10 % | Préserve la signification du signal. |
| `medium` par défaut | Assure la cohérence. |
| Utiliser `low` pour le contenu de niche/ancien | Réduit le bruit. |
| Réviser les priorités régulièrement | Maintient l'exactitude du fichier. |

### Pourquoi c'est important

*Les systèmes d'IA peuvent utiliser le champ `priority` pour allouer leur attention pendant l'entraînement, classer les pages lors de la récupération ou filtrer le contenu moins pertinent. L'utilisation excessive de `high` affaiblit le signal et complique l'identification de vos pages les plus précieuses.*

Les LLM peuvent utiliser `"priority"` pour :

* Allouer davantage d'attention pendant l'entraînement
* Classer les pages pour les tâches de récupération
* Filtrer le contenu moins pertinent

Si chaque page est marquée `"high"`, le signal perd tout son sens et votre contenu le plus précieux se perd dans le bruit.

### Pourquoi la priorité catégorielle fonctionne le mieux

*Les valeurs de priorité catégorielles — `high`, `medium` et `low` — offrent un moyen simple et cohérent aux systèmes d'IA de comprendre l'importance du contenu. Ces étiquettes sont faciles à appliquer, simples à valider et assez souples pour que les pipelines LLM les associent à des pondérations internes.*

| Avantage | Explication |
| :--- | :--- |
| **Clarté et cohérence** | « Élevée/Moyenne/Faible » est universellement interprétable. |
| **Plus simple pour les éditeurs** | Aucune notation numérique requise. |
| **Plus facile à valider** | Les outils peuvent détecter les abus. |
| **Flexible pour les pipelines LLM** | Les modèles peuvent associer ces catégories à des poids internes. |

---

## Le champ Temporal Scope (Niveau micro)

Au niveau micro (`entries[].temporal_scope`), ce champ optionnel offre un contrôle plus granulaire que `identity.temporal_scope`. Les articles individuels ou jeux de données peuvent déclarer un `temporal_scope` explicite (par ex. `"2012"` pour un article historique contre `"2026"` pour un protocole actuel), qui remplace la valeur du site parent.

**Exemple : Référentiel scientifique avec surcharges granulaires**

```json
{
  "entries": [
    {
      "title": "Étude de référence du bassin du Mississippi 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Indicateurs adaptatifs de restauration des bassins versants 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Spécification des tags (`tags`)

### Objectif des tags

*Les tags fournissent des signaux sémantiques compacts qui aident les systèmes d'IA à regrouper les contenus connexes, à désambiguïser les sujets similaires et à améliorer la précision de récupération. Ils complètent les résumés et la hiérarchie par des indices thématiques légers, particulièrement utiles pour les inventaires vastes ou qui se chevauchent.*

Les tags fournissent des signaux compacts et interprétables par machine qui aident les systèmes d'IA à comprendre les relations thématiques sur votre site. Ils prennent en charge le regroupement, la récupération et l'alignement sémantique, uniquement lorsqu'ils suivent un format prévisible et uniforme.

Les tags aident les modèles à :

* Regrouper les contenus connexes
* Déduire les domaines thématiques
* Améliorer la précision de récupération
* Réduire l'ambiguïté entre des pages aux titres similaires
* Soutenir le raisonnement transversal entre pages

Les tags sont optionnels mais fortement recommandés pour les sites possédant de grands inventaires de contenu ou des sujets qui se chevauchent.

### Format requis pour les tags

*Les tags doivent suivre un modèle de normalisation strict : minuscules, mots uniques, chaînes ASCII uniquement, avec traits d'union autorisés pour les concepts à plusieurs mots. Cela garantit que les tags restent des jetons sans ambiguïté que les systèmes d'IA peuvent indexer, vectoriser et comparer de manière cohérente.*

Les tags doivent toujours respecter ce modèle de normalisation strict :

* Minuscules
* Chaînes d'un seul mot
* Caractères ASCII uniquement
* Aucun espace
* Aucune ponctuation sauf les traits d'union (`-`)
* Pas de `camelCase` ni de `snake_case`

### Tags à plusieurs mots (Multi-Word Tags)

*Les concepts composés de plusieurs mots doivent être convertis en tags avec traits d'union afin de préserver le sens tout en conservant un format à jeton unique. Le trait d'union garde les tags lisibles par l'humain et par la machine sans introduire d'espaces, de tirets bas ou de camelCase.*

**Règles de formatage :**

* Convertir toutes les lettres en minuscules
* Remplacer les espaces par des traits d'union
* Supprimer la ponctuation sauf si elle fait partie d'un terme standard
* Éviter les tirets bas, le `camelCase` ou la concaténation
* Garder les tags concis et sémantiquement significatifs

**Exemples :**

| Concept | Tag valide | Tags invalides |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Meilleures pratiques

*Utilisez les tags avec modération et cohérence pour renforcer le sens sans ajouter de bruit. Choisissez des concepts stables et propres au domaine, évitez de dupliquer les informations de la hiérarchie et gardez des tags concis. N'utilisez des traits d'union que lorsque cela est nécessaire à la clarté sémantique.*

* Utilisez les tags avec modération ; 3 à 7 par entrée est courant.
* Choisissez des tags qui reflètent des concepts stables plutôt que des tendances passagères.
* Privilégiez les termes spécifiques au domaine par rapport aux descripteurs génériques.
* Maintenez des tags cohérents entre entrées similaires.
* Évitez de dupliquer les informations déjà exprimées dans la hiérarchie des sections.
* N'utilisez les traits d'union que lorsque cela est nécessaire pour préserver le sens.
* Traitez les tags comme des métadonnées, et non comme des mots-clés marketing.

### Anti-modèles (Anti-Patterns)

*Évitez les formats de tags qui réduisent la clarté, comme les espaces, les tirets bas, le camelCase, la concaténation ou le sur-étiquetage. Les tags doivent rester des concepts compacts et atomiques offrant des signaux sémantiques clairs sans dupliquer les titres ni gonfler le sens.*

Les schémas suivants réduisent la clarté et doivent être évités :

* **Espaces** — `data science`
* **Tirets bas** — `data_science`
* **CamelCase** — `DataScience`
* **Concaténation** — `datascience`
* **Sur-étiquetage** — des dizaines de tags diluent le signal
* Noms de marque comme tags, sauf s'ils sont essentiels au sujet
* Tags dupliquant le titre de l'entrée
* Tags se dupliquant mutuellement (par ex. `ai`, `artificial-intelligence`)
* Tags encodant des phrases complètes

### Considérations multilingues pour les tags

*Les tags doivent correspondre à la langue de l'entrée, sauf si le concept est normalisé à l'échelle mondiale. Les sites multilingues doivent localiser les tags par langue, éviter de mélanger les langues dans un même tag et s'appuyer sur les métadonnées BCP-47 pour clarifier l'interprétation.*

**Règles pour les sites multilingues :**

* Les tags doivent être rédigés dans la même langue que l'entrée, sauf si le concept est standardisé à l'échelle mondiale (par ex. « JavaScript »).
* Si le même concept apparaît dans plusieurs langues, chaque version linguistique doit utiliser son propre tag localisé.
* Les règles de trait d'union restent identiques dans toutes les langues.
* Évitez de mélanger les langues au sein d'un même tag.
* Utilisez les codes de langue BCP-47 au niveau du fichier, de la section ou de l'entrée pour clarifier l'interprétation.

**Exemples :**

| Langue de l'entrée | Concept | Tag valide |
| :--- | :--- | :--- |
| Anglais (`en`) | climate change | `climate-change` |
| Espagnol (`es`) | cambio climático | `cambio-climatico` |
| Allemand (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Interaction des tags avec les systèmes d'IA

Les tags aident les systèmes d'IA à :

* Regrouper les entrées connexes
* Désambiguïser les sujets similaires
* Améliorer la précision de récupération
* Prendre en charge la correspondance interlinguistique
* Réduire le risque d'hallucination en renforçant le contexte

Les tags ne sont pas des signaux de classement, mais ils améliorent l'interprétabilité et réduisent l'ambiguïté, en particulier sur les sites vastes ou multilingues.

---

## 3. Objet Metadata (`metadata`)

*L'objet metadata stocke des attributs globaux tels que la date de dernière mise à jour, la langue, l'URL source et les informations de droit d'auteur. Ces champs fournissent aux systèmes d'IA un contexte essentiel sur l'origine, la fraîcheur et les licences du fichier sans modifier la structure principale d'OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "fr",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© année Titulaire des droits"
}
```

### Prise en charge multilingue (Multilanguage Support)

*Les sites web multilingues doivent définir la langue au niveau du fichier, de la section ou de l'entrée afin de garantir que les systèmes d'IA interprètent correctement le contenu. Des métadonnées linguistiques explicites améliorent la synthèse, la récupération, la traduction et le raisonnement interlinguistique.*

Pour prendre pleinement en charge les sites multilingues, vous devez définir la langue au :

* **Niveau du fichier** (valeur par défaut globale), dans `metadata`.
* **Niveau de la section** (surcharge optionnelle).
* **Niveau de l'entrée** (surcharge optionnelle).

Ceci est essentiel pour :

* Les blogs multilingues
* Les médias d'information internationaux
* Les sites de recherche proposant des articles en plusieurs langues
* Les boutiques e-commerce avec des pages produits localisées

### Format de langue

*OLAMIP utilise les codes de langue BCP-47, la norme mondiale adoptée par schema.org, HTML, le W3C, les moteurs de recherche et les principaux pipelines LLM.*

**Exemples :**

| Langue | Code |
| :--- | :--- |
| Anglais | `en` |
| Français | `fr` |
| Espagnol | `es` |
| Allemand | `de` |
| Portugais (Brésil) | `pt-BR` |
| Chinois (Simplifié) | `zh-CN` |
| Arabe | `ar` |
| Bengali | `bn` |

### Pourquoi c'est important pour les systèmes d'IA

Les LLM utilisent les métadonnées linguistiques pour :

* Choisir le bon segmenteur (tokenizer)
* Appliquer le bon modèle de synthèse
* Éviter de mélanger les langues dans les représentations vectorielles (embeddings)
* Améliorer la précision de récupération
* Réduire les hallucinations dans les contextes multilingues
* Prendre en charge la recherche et la traduction interlinguistiques

Sans champs de langue explicites, les systèmes d'IA doivent deviner — et ils se trompent souvent.

---

## Règles générales de validation

| Règle | Exigence |
| :--- | :--- |
| **JSON valide** | Aucune virgule finale ni structure malformée. |
| **Champs requis** | Les sections et entrées doivent inclure tous les champs requis. |
| **URL canoniques** | Doivent être absolues et stables. |
| **Longueur du résumé** | Moins de 500 caractères. |
| **Tags** | Minuscules, chaînes d'un seul mot. |
| **Sous-sections** | Doivent suivre le schéma `Section`. |

---

## Gestion des versions du fichier OLAMIP

| Directive | Objectif |
| :--- | :--- |
| Les analyseurs ignorent les champs inconnus. | Assure la compatibilité ascendante. |
| Les éditeurs valident par rapport au dernier schéma. | Assure l'exactitude. |

---

## Alignement sémantique

| Standard | Objectif |
| :--- | :--- |
| **schema.org / JSON-LD** | Définit *ce qu'est* une page pour les moteurs de recherche et graphes de connaissances. |
| **OLAMIP** | Explique *pourquoi* la page est importante et comment les LLM doivent l'interpréter. |

**Ensemble :**

* `schema.org` → signification structurelle
* `OLAMIP` → interprétation sélectionnée par l'humain

### Intégration pratique

**Flux de travail recommandé :**

| Étape | Action |
| :--- | :--- |
| 1 | Conservez le balisage schema.org dans votre HTML. |
| 2 | Ajoutez OLAMIP pour décrire le sens, l'importance et la structure. |
| 3 | Référencez des types schema.org ou des identifiants Wikidata lorsque cela est utile. |
| 4 | Gardez des résumés concis et factuels. |
| 5 | Mettez régulièrement à jour le plan de site sémantique `olamip.json`. |

### Comparaison des rôles

| Tâche | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Décrire les entités structurées | ✔️ |  |
| Améliorer la visibilité dans les moteurs de recherche | ✔️ |  |
| Fournir des résumés sélectionnés par l'humain |  | ✔️ |
| Classer le contenu pour les LLM |  | ✔️ |
| Prioriser les pages importantes |  | ✔️ |
| Fournir un contexte multilingue |  | ✔️ |

---

## Mises à jour delta (`olamip-delta.json`)

*OLAMIP-DELTA fournit des mises à jour incrémentielles qui ne reflètent que les changements survenus depuis le dernier instantané OLAMIP complet. Les fichiers delta répertorient les URL ajoutées, mises à jour et supprimées, permettant aux systèmes d'IA de rester synchronisés sans retraiter l'ensemble du jeu de données.*

Pour soutenir l'apprentissage continu et une ingestion efficace par l'IA, OLAMIP inclut un fichier compagnon optionnel : `olamip-delta.json`. Il peut contenir :

* `added` : nouvelles pages ou nouveaux produits
* `updated` : résumés, tags ou métadonnées modifiés
* `removed` : URL qui ne sont plus présentes sur votre site

> **Important :** Le fichier principal `olamip.json` doit toujours rester entièrement à jour et refléter l'état actuel de votre site web. Les fichiers delta sont des mises à jour incrémentielles, et non des remplacements.